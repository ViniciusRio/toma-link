# Constituição

Projeto de estudo. O objetivo é aprender system design e observabilidade fazendo, e o encurtador é o caso guia.

1. **Eu escrevo o código da aplicação.** Agentes revisam, explicam e montam infra. Não escrevem as features.
2. **Medir antes de otimizar.** Toda otimização (cache, índice, pool) começa com um número do OpenObserve e termina com outro.
3. **Cada marco fecha com evidência:** print ou query do OpenObserve e uma nota curta em `notes/` com o que aprendi e o número antes/depois.
4. **Simples primeiro.** Um serviço, um banco. Só adiciono peça (Redis, fila) quando um marco pedir e a medição justificar.
5. **Padrões abertos.** Instrumentação via OpenTelemetry, sem SDK de fornecedor. O backend de observabilidade tem que ser trocável.
6. **Tudo roda local** com `docker compose` e o Maven Wrapper. Nada de conta em nuvem.
