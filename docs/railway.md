# Railway: escutar TCP e migrar

Este guia faz o serviço que usa esta imagem aceitar conexão TCP na rede privada do Railway e diz onde rodar a migração do Knex. A imagem publicada `1.26.0` foi usada para conferir os logs abaixo em 28 de novembro de 2026.

Antes do primeiro passo, o serviço no Railway tem que ser esta imagem (`ghcr.io/lucaswilliameufrasio/pgbouncer-docker`), no mesmo projeto e no mesmo environment que o Postgres e que a aplicação. Rede privada não atravessa projeto nem environment.

## O que a imagem lê

A variável de bind é `PGBOUNCER_BIND_ADDRESS`. O padrão é `0.0.0.0`.

Estas variáveis não existem nesta imagem. Defini-las não muda o `pgbouncer.ini`:

- `PGBOUNCER_LISTEN_ADDRESS`
- `PGBOUNCER_LISTEN_PORT`
- `PGBOUNCER_INI`
- `PGBOUNCER_UNIX_SOCKET_DIR` vazio, nas imagens já publicadas até `1.26.0`

Não há fallback para “só socket Unix” quando uma variável desconhecida é definida. O socket Unix aparece porque, até `1.26.0`, o entrypoint omitia `unix_socket_dir` e o PgBouncer usa `/tmp` nesse caso. O TCP continua ligado.

## 1. Confira o log que já existe

Abra o deploy do serviço PgBouncer e leia as linhas `listening on`.

Nesta imagem, o padrão imprime as duas linhas:

```text
listening on 0.0.0.0:6432
listening on unix:/tmp/.s.PGSQL.6432
```

`0.0.0.0:6432` é IPv4. Um cliente que conecta no endereço IPv6 `fd12:...:6432` recebe `ECONNREFUSED`. A linha do socket Unix não é a causa. Ela só aparece junto.

Se a única linha for `listening on unix:/tmp/.s.PGSQL.6432`, o processo não é esta imagem. Pare aqui e confira a imagem do serviço. Não use `PGBOUNCER_INI`.

## 2. Faça o processo escutar em IPv4 e IPv6

No serviço PgBouncer, em Variables, defina:

```text
PGBOUNCER_BIND_ADDRESS=*
```

Apague `PGBOUNCER_LISTEN_ADDRESS` se ela existir. Ela não é lida e confunde o próximo debug.

Redeploy o serviço. O log novo tem que conter as duas linhas:

```text
listening on 0.0.0.0:6432
listening on [::]:6432
```

`*` foi conferido na imagem `1.26.0`: `127.0.0.1:6432` e `::1:6432` aceitam conexão. Environment antigo do Railway (antes de 16 de outubro de 2025) só roteia IPv6; a linha `[::]:6432` cobre esse caso. Environment novo também tem IPv4; a linha `0.0.0.0:6432` cobre esse caso.

O texto `:::6432` não é o que o PgBouncer 1.26 imprime.

Se faltar uma das duas linhas, pare. Não siga para a migração.

`PGBOUNCER_BIND_ADDRESS=::` escuta só IPv6. Dentro do container, `127.0.0.1:6432` recusa conexão. Imagens já publicadas sondam `127.0.0.1` no healthcheck e ficam unhealthy com esse valor. Não use `::` sozinho.

Na imagem `1.26.0` o socket Unix continua no log. Pode ignorar `listening on unix:/tmp/.s.PGSQL.6432` quando as duas linhas TCP estiverem lá. A alteração que grava `unix_socket_dir` vazio tira essa linha do padrão.

## 3. Aponte a aplicação para o hostname interno

As duas variáveis abaixo são referências do Railway. Cole cada uma no serviço da aplicação. Não copie usuário nem senha para um arquivo.

`DATABASE_URL` da aplicação, para o tráfego normal, usa o hostname interno do serviço PgBouncer e a porta `6432`. O nome é o do serviço, em minúsculas, com hífens no lugar de espaços:

```text
postgresql://<usuário>:<senha>@<nome-do-pgbouncer>.railway.internal:6432/<banco>
```

`MIGRATE_DATABASE_URL` aponta direto para o Postgres, porta `5432`, sem PgBouncer:

```text
postgresql://<usuário>:<senha>@<nome-do-postgres>.railway.internal:5432/<banco>
```

O pool desta imagem é `transaction`. Migração do Knex usa lock de sessão e mais de um comando na mesma conexão. Isso não é seguro através do PgBouncer em modo transaction. A migração usa `MIGRATE_DATABASE_URL`. O tráfego da aplicação usa `DATABASE_URL`.

Redeploy a aplicação depois de gravar as variáveis.

## 4. Rode a migração dentro do Railway

`railway run` e `railway shell` no seu computador injetam as variáveis, mas não entram na rede privada. `*.railway.internal` não resolve aí. O comando local falha mesmo com o PgBouncer escutando em `[::]:6432`.

A rede privada também não existe durante o build. Não rode `knex migrate` no build.

Rode a migração num comando do serviço já implantado, no mesmo environment. No comando de start ou num one-off do serviço da aplicação:

```bash
DATABASE_URL="$MIGRATE_DATABASE_URL" npx --node-options='-r tsconfig-paths/register -r dotenv/config' knex --knexfile knexfile.ts migrate:latest
```

O sucesso é o Knex terminar sem `ECONNREFUSED` e sem erro de lock. A saída lista as migrações aplicadas, ou diz que já está em dia. “Já está em dia” é sucesso.

Se o log do passo 2 não tem `listening on [::]:6432`, não repita este comando.

## 5. Tamanho do pool

Os números do tipo `max_client_conn = 1000` e `max_db_connections = 80` não foram medidos. CPU e RAM não escolhem o tamanho do pool. `max_connections` do Postgres escolhe.

Com `max_connections = 100`:

1. Conte o que não passa pelo PgBouncer: superusuário reservado, workers de replicação lógica (`wal_level=logical`), consoles e a migração do passo 4.
2. Defina `PGBOUNCER_MAX_DB_CONNECTIONS` menor que `100` menos essa conta. O padrão da imagem é `0`, que significa sem limite do lado do PgBouncer, e aí o Postgres é quem recusa.
3. Com um usuário e um banco, `PGBOUNCER_DEFAULT_POOL_SIZE` é o número de conexões de servidor em regime. O padrão da imagem é `20`. Suba só se `SHOW POOLS` mostrar clientes esperando e o Postgres ainda tiver folga.
4. `PGBOUNCER_MAX_CLIENT_CONN` limita clientes. A soma dos pools da aplicação (réplicas × `pool.max` do Knex) tem que caber nele. O padrão da imagem é `100`.

Confira no console admin, com o usuário `pgbouncer` e a senha de `PGBOUNCER_ADMIN_PASSWORD`:

```text
SHOW POOLS;
SHOW DATABASES;
```

`cl_waiting` crescendo com `sv_active` no teto de `PGBOUNCER_MAX_DB_CONNECTIONS` é fila no pool. Erro `too many connections` no Postgres é teto do servidor. Não aumente os dois ao mesmo tempo.

## O que este guia não faz

Não publica a URL pública do Postgres para o tráfego normal. A URL pública é o contorno para uma migração rodada no seu computador, e o tráfego sai da rede privada.

Não descreve o PgBouncer embutido do plugin de Postgres do Railway. Esse plugin não lê as variáveis desta imagem.
