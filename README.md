# Reservatório

> Todo o seu espaço, no tempo certo.

[![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green.svg)](LICENSE)

Reservatório é uma aplicação web para gestão de reservas de ambientes: salas, laboratórios e auditórios em uma agenda única, sem conflitos de horário. Backend em PHP 8.5 com PostgreSQL, frontend em JavaScript com Vite 8, containerizado em Docker sobre Ubuntu 26.04 LTS.

---

## Sumário

- [Sobre](#sobre)
- [Stack](#stack)
- [Requisitos](#requisitos)
- [Começando](#começando)
- [Variáveis de ambiente](#variáveis-de-ambiente)
- [Banco de dados](#banco-de-dados)
- [Comandos úteis](#comandos-úteis)
- [Qualidade de código](#qualidade-de-código)
- [Deploy](#deploy)
- [Padrões de código](#padrões-de-código)
- [Roadmap](#roadmap)
- [Licença](#licença)

---

## Sobre

Em muitas instituições a agenda dos ambientes físicos vive espalhada: uma planilha na coordenação, um grupo de mensagens, um caderno na recepção. O resultado é conhecido — duas turmas na mesma sala, o auditório reservado por quem chegou primeiro à secretaria, nenhum histórico de uso.

O Reservatório concentra essas reservas em um só lugar, com disponibilidade em tempo real e uma garantia central: **dois agendamentos não ocupam o mesmo ambiente no mesmo período**. Essa regra não depende de validação em código — ela é imposta pelo próprio PostgreSQL, na camada mais confiável do sistema.

### Principais recursos

- Visão de disponibilidade por dia, semana ou por ambiente
- Reserva com verificação de conflito em tempo real
- Reservas recorrentes para aulas e reuniões fixas
- Fluxo opcional de aprovação para ambientes críticos
- Cadastro de recursos do ambiente (capacidade, projetor, nº de máquinas)
- Histórico e relatórios de ocupação
- Instalável como PWA em desktop e dispositivos móveis

---

## Stack

| Camada             | Tecnologia               |
| ------------------ | ------------------------ |
| Backend            | PHP 8.5                  |
| Banco de dados     | PostgreSQL               |
| Migrações          | Phinx                    |
| Cache e sessões    | Redis                    |
| Frontend           | JavaScript + Vite 8      |
| Servidor web       | Nginx                    |
| Proxy reverso      | Traefik                  |
| Testes             | PHPUnit                  |
| Análise estática   | PHPStan                  |
| CI/CD              | GitHub Actions           |
| Containerização    | Docker / Docker Compose  |
| Sistema base       | Ubuntu 26.04 LTS         |

---

## Requisitos

Para desenvolvimento, você precisa apenas de:

- Docker Engine 24+
- Docker Compose v2

Tudo o mais — PHP, PostgreSQL, Redis, Node — roda dentro dos containers. Não é necessário instalar nada disso na máquina hospedeira.

---

## Começando

```bash
# 1. Clone o repositório
git clone <url-do-repositorio> reservatorio
cd reservatorio

# 2. Crie o arquivo de ambiente
cp .env.example .env

# 3. Suba os containers
docker compose up -d --build

# 4. Instale as dependências
docker compose exec app composer install
docker compose exec node npm install

# 5. Execute as migrações
docker compose exec app ./vendor/bin/phinx migrate

# 6. (Opcional) Popule com dados de exemplo
docker compose exec app ./vendor/bin/phinx seed:run
```

Com os containers em pé:

| Serviço              | Endereço                        |
| -------------------- | ------------------------------- |
| Aplicação            | http://reservatorio.localhost   |
| Painel do Traefik    | http://traefik.localhost        |
| Dev server (Vite)    | http://localhost:5173           |
| PostgreSQL           | localhost:5432                  |
| Redis                | localhost:6379                  |

Com o Traefik no caminho, o acesso é por hostname e não por porta — o roteamento é resolvido pelas labels dos containers no `docker-compose.yml` e pelos arquivos em `docker/traefik/certs/`.

---

## Variáveis de ambiente

Copie `.env.example` para `.env` e ajuste conforme necessário.

| Variável       | Descrição                                    | Padrão (dev)                    |
| -------------- | -------------------------------------------- | ------------------------------- |
| `APP_ENV`      | Ambiente de execução (`dev` ou `prod`)       | `dev`                           |
| `APP_URL`      | URL base da aplicação                        | `http://reservatorio.localhost` |
| `APP_KEY`      | Chave de assinatura de sessão e tokens       | —                               |
| `DB_HOST`      | Host do PostgreSQL                           | `postgres`                      |
| `DB_PORT`      | Porta do PostgreSQL                          | `5432`                          |
| `DB_NAME`      | Nome do banco                                | `reservatorio`                  |
| `DB_USER`      | Usuário do banco                             | `reservatorio`                  |
| `DB_PASSWORD`  | Senha do banco                               | —                               |
| `REDIS_HOST`   | Host do Redis                                | `redis`                         |
| `REDIS_PORT`   | Porta do Redis                               | `6379`                          |
| `TZ`           | Fuso horário da aplicação                    | `America/Cuiaba`                |

> **Nunca versione o `.env`.** Ele está no `.gitignore` — mantenha assim.

## Banco de dados

O modelo gira em torno de três entidades: **ambiente**, **reserva** e **usuário**.

A garantia de não sobreposição é feita com uma *exclusion constraint* do PostgreSQL sobre um `tsrange`, usando a extensão `btree_gist` (habilitada em `docker/postgres/init.sql`):


Duas consequências práticas dessa escolha:

1. Uma condição de corrida entre duas requisições simultâneas **não** produz reserva duplicada — a segunda falha no banco, não na aplicação.
2. Qualquer cliente que venha a escrever nesse banco no futuro herda a mesma garantia, sem reimplementar a regra.

A aplicação continua validando o conflito antes de gravar, mas isso é experiência do usuário — a integridade em si está no banco.

---

## Comandos úteis

```bash
# Logs de todos os serviços
docker compose logs -f

# Shell no container da aplicação
docker compose exec app bash

# Console psql
docker compose exec postgres psql -U reservatorio -d reservatorio

# Migrações
docker compose exec app ./vendor/bin/phinx migrate
docker compose exec app ./vendor/bin/phinx rollback
docker compose exec app ./vendor/bin/phinx create NomeDaMigracao

# CLI do Redis
docker compose exec redis redis-cli

# Build de produção do frontend
docker compose exec node npm run build

# Derrubar tudo, incluindo volumes (apaga o banco local)
docker compose down -v
```

---

## Qualidade de código

```bash
# Testes automatizados
docker compose exec app ./vendor/bin/phpunit -c tests/phpunit.xml

# Análise estática
docker compose exec app ./vendor/bin/phpstan analyse -c tests/phpstan.neon
```

Ambos rodam automaticamente no pipeline a cada push. Um PR só é mesclado com as duas verificações em verde.

---

## Deploy

O deploy é automatizado por GitHub Actions, definido em `.github/workflows/deploy.yml`. O fluxo padrão:

1. Push na `main` dispara o workflow
2. Análise estática e testes
3. Build das imagens Docker e do bundle do Vite
4. Publicação e restart dos serviços no servidor

Em produção o Traefik assume o TLS via Let's Encrypt, com os certificados persistidos em `docker/traefik/acme/`.

---

## Padrões de código

- **PHP:** PSR-12, com `declare(strict_types=1);` em todo arquivo
- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/pt-br/)
- **Branches:** `main` estável; trabalho em `feat/...`, `fix/...`, `chore/...`
- **Testes:** todo caso de uso novo entra com teste; regras de conflito de horário têm cobertura obrigatória

---

## Roadmap

- [ ] Autenticação e perfis de acesso
- [ ] CRUD de ambientes e recursos
- [ ] Motor de reservas com verificação de conflito
- [ ] Calendário semanal interativo
- [ ] Reservas recorrentes
- [ ] Fluxo de aprovação
- [ ] Notificações por e-mail
- [ ] Relatórios de ocupação
- [ ] Exportação para iCalendar
- [ ] API pública documentada

---

## Licença

Distribuído sob a **Licença MIT**. Você pode usar, copiar, modificar, mesclar, publicar, distribuir, sublicenciar e vender cópias deste software, inclusive comercialmente, sem pagar nada e sem pedir autorização. A única exigência é manter o aviso de copyright e o texto da licença nas cópias. O software é fornecido "como está", sem garantias.
