# Plano técnico

## Stack

- Java 21, Spring Boot 3.x, Maven Wrapper (gerado pelo Spring Initializr: Web, Data JPA, Validation, Actuator, PostgreSQL Driver, Flyway).
- Postgres 17, Redis 8 (marco 3), OpenObserve, tudo no `compose.yaml` da raiz.
- Instrumentação: **agente Java do OpenTelemetry** (`-javaagent`), sem código de instrumentação manual além das métricas de negócio.
- Carga: k6 pela imagem Docker `grafana/k6`.

## Arquitetura

```
cliente ──HTTP──> Spring Boot :8080 ──JDBC──> Postgres :5432
                       │   └──(marco 3)──> Redis :6379
                       └──OTLP/HTTP (traces, métricas, logs)──> OpenObserve :5080
```

Um serviço só. Camadas: `controller` → `service` → `repository`. O cache entra no `service`, atrás de uma interface simples.

## Decisões de design para estudar (e justificar em `notes/`)

1. **Geração do código curto.** Candidatos: (a) sequência do Postgres codificada em base62; (b) aleatório de 7 caracteres com retry em colisão; (c) hash da URL truncado. Comece por (a): é previsível e sem colisão. Anote a desvantagem (códigos enumeráveis) e quando (b) faria sentido.
2. **Tamanho do código.** 62^7 ≈ 3,5 trilhões. Faça a conta de quantos anos isso dura a X URLs/dia.
3. **Modelo de dados.** Tabela `short_url(id bigint pk, code varchar unique, target_url text, created_at, hits bigint)`. Discutir: contar hits no mesmo UPDATE do redirect (contenção) contra acumular e gravar em lote.
4. **302 vs 301.** 301 deixa o navegador cachear e você perde a contagem. Por isso 302.
5. **Cache.** Cache-aside no Redis, chave `code`, TTL de 24 h. Medir hit ratio. Discutir invalidação (aqui quase não existe: o mapeamento é imutável).

## Como ligar o OpenTelemetry

Baixe o agente (fica fora do git):

```bash
curl -sLo opentelemetry-javaagent.jar \
  https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/latest/download/opentelemetry-javaagent.jar
```

Variáveis para apontar ao OpenObserve (org `default`, OTLP por HTTP com Basic Auth do usuário root do `.env`):

```bash
set -a; source .env; set +a
export OTEL_SERVICE_NAME=url-shortener
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:5080/api/default
export OTEL_EXPORTER_OTLP_HEADERS="Authorization=Basic $(printf '%s:%s' "$O2_USER" "$O2_PASSWORD" | base64 -w0)"
export OTEL_LOGS_EXPORTER=otlp
export OTEL_METRICS_EXPORTER=otlp
export OTEL_METRIC_EXPORT_INTERVAL=10000   # 10 s, para ver resultado rápido no estudo

./mvnw spring-boot:run -Dspring-boot.run.jvmArguments="-javaagent:opentelemetry-javaagent.jar"
```

O agente já instrumenta Spring MVC, JDBC, HikariCP, Lettuce (Redis) e Logback, e injeta `trace_id`/`span_id` no MDC dos logs.

## Riscos e pegadinhas

- O OpenObserve não sobe com senha fraca: `O2_PASSWORD` precisa de 8+ caracteres com maiúscula, minúscula, dígito e especial. Se trocar a senha depois do primeiro boot, recrie o volume (`docker compose down && docker volume rm url-shortener_o2data`), porque o usuário root é criado só uma vez.
- Endpoint OTLP validado: `POST /api/default/v1/traces` com Basic Auth → 200; sem auth → 401.
- Se nada aparecer no OpenObserve: confira o header `Authorization` (erro 401 aparece no log da app com `OTEL_JAVAAGENT_DEBUG=true`) e se o endpoint termina em `/api/default` sem `/v1/traces`; o agente acrescenta o sufixo sozinho.
- Testes de carga no WSL2 medem também o overhead da virtualização. Compare sempre números da mesma máquina.
- Não rode k6 e app disputando CPU sem anotar isso no resultado.
