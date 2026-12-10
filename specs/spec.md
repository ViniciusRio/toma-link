# Spec: encurtador de URL observável

## Objetivo

Um encurtador de URL em Spring Boot, instrumentado com OpenTelemetry e observado no OpenObserve. Serve de treino prático para entrevistas de system design e para os requisitos de observabilidade comuns em vagas de Java pleno.

## Requisitos funcionais

- **RF1** `POST /api/urls` com `{"url": "https://..."}` devolve `201` com `{"code": "aB3xK9q", "shortUrl": "http://localhost:8080/aB3xK9q"}`.
- **RF2** `GET /{code}` responde `302` com `Location` para a URL original, ou `404` se o código não existe.
- **RF3** Validação na entrada: só `http`/`https`, até 2048 caracteres, nada de apontar para o próprio encurtador. Inválido → `400` com mensagem clara.
- **RF4** A mesma URL enviada duas vezes pode gerar códigos diferentes. Deduplicar fica fora do escopo e vira ponto de discussão de design.
- **RF5** Cada redirect conta um acesso. `GET /api/urls/{code}/stats` devolve o total.

## Requisitos não funcionais (metas de estudo, medidas no OpenObserve)

| Métrica | Meta |
| --- | --- |
| p95 do redirect, sem cache | medir e registrar (linha de base) |
| p95 do redirect, com cache | < 10 ms local |
| p99 do redirect sob carga (k6, 200 req/s) | < 50 ms |
| Taxa de erro sob carga | < 0,1% |

Proporção esperada de leitura/escrita: ~100:1. O design deve favorecer leitura.

## Observabilidade (o centro do estudo)

- **Traces:** todo request gera um trace com spans de HTTP, JDBC e (marco 3) Redis. Um redirect lento tem que ser explicável só olhando o trace.
- **Métricas:** latência HTTP por rota (histograma), taxa de erro, pool de conexões (HikariCP), JVM (heap, GC, threads), hit/miss do cache.
- **Logs:** JSON estruturado, com `trace_id` e `span_id` em cada linha, para pular do log para o trace no OpenObserve.
- **Métrica de negócio própria:** contador `shortener.urls.created` e `shortener.redirects` com atributo `result` (`hit`, `miss`, `not_found`).
- **Dashboard** com os quatro sinais de ouro (latência, tráfego, erros, saturação) do redirect.
- **Alerta/SLO:** p99 do redirect > 50 ms por 5 min, e taxa de erro > 1%.

## Fora do escopo

Autenticação de usuários, domínios customizados, expiração de links, UI web, deploy em nuvem, múltiplas instâncias. Cada um desses é bom tema para discutir no estudo de system design e ficar anotado em `notes/`.

## Critério de pronto do projeto

Consigo explicar em 10 minutos, com os dashboards abertos: o design, onde está o gargalo, o que o cache mudou em números e como eu descobriria um problema em produção usando só traces, métricas e logs.
