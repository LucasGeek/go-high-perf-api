# ADR-001: chi vs gin vs fiber

**Status**: Aceito  
**Data**: 2024-11-15  
**Decisores**: Lucas Albuquerque

## Contexto

Precisamos de um roteador HTTP para a API em Go. As opções mais populares são chi, gin e fiber. A escolha impacta performance, compatibilidade com a stdlib e facilidade de teste.

## Opções Consideradas

### chi

- Leve, 100% compatível com `net/http` (usa `http.Handler` e `http.Request` nativos)
- Middleware composável com `chi.Middleware`
- Zero dependências externas além do próprio chi
- Routing via `{param}` e wildcards
- Benchmark: ~900ns/op, ~0 allocs/op para rotas simples

### gin

- O mais popular em stars no GitHub
- API própria (`gin.Context`) — não é `net/http` nativo
- Performance boa, mas usa um pool de `gin.Context` que pode ser surpresa
- Binding e validação de request embutidos
- Benchmark: ~700ns/op, mas com allocs maiores em cenários complexos

### fiber

- Inspirado no Express.js, API mais familiar para devs Node
- Baseado em fasthttp, não em `net/http` — incompatível com middleware do ecossistema Go
- Performance excelente em benchmarks sintéticos
- Problemas reais: sem suporte a `context.Context` nativo, dificuldade com libs que esperam `net/http`

## Decisão

Escolhemos **chi**.

## Justificativa

1. **Compatibilidade com stdlib**: chi usa `net/http` puro. Todo middleware, client HTTP, e biblioteca Go que espera `http.Handler` funciona sem adaptadores.
2. **Testabilidade**: handlers podem ser testados com `httptest.NewRecorder()` e `http.NewRequest()` sem dependência do framework.
3. **Sem magia**: sem contexto proprietário, sem binding automático com reflection opaca. O código é explícito.
4. **Ecosystem**: qualquer middleware escrito para `net/http` (ex: `golang.org/x/net`, OpenTelemetry) funciona diretamente.
5. **Manutenibilidade**: código com chi é mais fácil de entender para alguém que conhece Go mas não conhece gin/fiber.

**Por que não gin**: a `gin.Context` proprietária cria acoplamento desnecessário e dificulta reutilização de middleware do ecossistema.

**Por que não fiber**: a incompatibilidade com `net/http` é um bloqueador. Qualquer biblioteca que precise de `http.Request` nativo (pprof, OpenTelemetry, etc.) requer workarounds feios.

## Consequências

- Sem binding automático de request (usamos `encoding/json` + validação manual ou `go-playground/validator`).
- Precisamos escrever nosso próprio error handler middleware (simples, ~30 linhas).
- Devs acostumados com gin precisam de adaptação mínima, mas o código resultante é mais idiomático em Go.
