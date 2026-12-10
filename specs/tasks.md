# Tarefas

Cada marco fecha com uma nota em `notes/NN-nome.md`: o que fiz, o que aprendi, um número do OpenObserve e um print.

## Marco 0: infraestrutura (pronto)

- [x] `compose.yaml` com Postgres, Redis (profile `cache`) e OpenObserve
- [x] `.env` local com senhas aleatórias; `.env.example` versionado
- [ ] `git init` e primeiro commit
- [ ] Abrir http://localhost:5080 e entrar com `O2_USER`/`O2_PASSWORD` do `.env`

## Marco 1: API mínima

- [ ] Gerar o projeto no Spring Initializr (Java 21, Maven, deps do `plan.md`) dentro desta pasta
- [ ] Migration Flyway da tabela `short_url`
- [ ] Codificador base62 com teste unitário (ida e volta, 0, `Long.MAX_VALUE`)
- [ ] `POST /api/urls` com validação (RF1, RF3)
- [ ] `GET /{code}` → 302 / 404 (RF2)
- [ ] Teste de integração com Testcontainers (Postgres)
- [ ] Nota: decisão do gerador de código e a conta do tamanho (plan, decisões 1 e 2)

## Marco 2: observabilidade

- [ ] Rodar com o agente OTel (`plan.md`, "Como ligar o OpenTelemetry")
- [ ] Ver no OpenObserve o trace de um redirect com span HTTP + span JDBC
- [ ] Logs em JSON com `trace_id` e navegar do log para o trace
- [ ] Contadores `shortener.urls.created` e `shortener.redirects{result}` pela API do OpenTelemetry
- [ ] Contagem de hits (RF5) e `GET /api/urls/{code}/stats`
- [ ] Dashboard: latência p50/p95/p99 do redirect, req/s, taxa de erro, conexões ativas do Hikari, heap
- [ ] Nota: p95 de linha de base do redirect

## Marco 3: cache

- [ ] `docker compose --profile cache up -d`
- [ ] Cache-aside no Redis no `service` do redirect
- [ ] Ver o span do Redis no trace; atributo `result=hit|miss` na métrica
- [ ] Painel de hit ratio no dashboard
- [ ] Nota: p95 antes vs. depois, com print dos dois

## Marco 4: carga e gargalo

- [ ] Script k6 em `load/redirect.js`: cria 1.000 URLs e faz 200 req/s de redirect por 2 min
      (`docker run --rm -i --network host grafana/k6 run - < load/redirect.js`)
- [ ] Achar no OpenObserve o primeiro gargalo (palpite: UPDATE de hits ou pool do Hikari)
- [ ] Corrigir um gargalo e medir de novo
- [ ] Nota: o gargalo, como achei usando só os traces/métricas, e o número antes/depois

## Marco 5: alertas e SLO

- [ ] Alerta: p99 do redirect > 50 ms por 5 min
- [ ] Alerta: taxa de erro > 1%
- [ ] Provocar os dois de propósito (ex.: `docker compose stop postgres`) e ver disparar
- [ ] Nota final: o roteiro de 10 minutos do critério de pronto da `spec.md`
