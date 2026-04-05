# Architecture — Go High Performance API

## Visão Geral

API construída em Go seguindo Clean Architecture, otimizada para alta concorrência e baixa latência. O foco é demonstrar padrões que maximizam throughput sem sacrificar legibilidade ou testabilidade.

## Estrutura de Diretórios

```
.
├── cmd/
│   └── api/           # Entrypoint: main.go, wire-up de dependências
├── internal/
│   ├── domain/        # Entidades, interfaces de repositório
│   ├── application/   # Use cases (lógica de negócio pura)
│   ├── infrastructure/
│   │   ├── postgres/  # pgxpool, repositórios concretos
│   │   ├── redis/     # cache, rate limiting
│   │   └── metrics/   # Prometheus collectors
│   └── presentation/
│       ├── handlers/  # HTTP handlers (chi)
│       └── middleware/ # Logger, auth, rate limit, metrics
├── benchmarks/
│   └── k6/            # Scripts de load test
└── docs/
    └── adr/           # Architecture Decision Records
```

## Middleware Chain

Cada request passa pela seguinte cadena de middleware, na ordem:

```
Request
  → RequestID (gera trace ID)
  → Logger (structlog, JSON)
  → Recover (panic → 500, sem crash)
  → RateLimit (token bucket via Redis)
  → Auth (JWT validation)
  → Metrics (Prometheus: duration histogram, status counter)
  → Handler
```

O custo total do middleware chain é < 200µs em P99 medido com pprof.

## Connection Pooling

### PostgreSQL (pgxpool)

```go
config, _ := pgxpool.ParseConfig(dsn)
config.MaxConns = 50
config.MinConns = 10
config.MaxConnLifetime = 30 * time.Minute
config.MaxConnIdleTime = 5 * time.Minute
config.HealthCheckPeriod = 1 * time.Minute
```

Prepared statements cacheados por conexão eliminam parse overhead em queries repetidas.

### Redis

```go
redis.NewClient(&redis.Options{
    PoolSize:     100,
    MinIdleConns: 10,
    DialTimeout:  2 * time.Second,
    ReadTimeout:  1 * time.Second,
    WriteTimeout: 1 * time.Second,
})
```

Pipeline batching para operações em lote (ex: invalidação de cache múltiplo).

## Concorrência em Go

Go usa goroutines leves (~2KB stack inicial, cresce dinamicamente) com o scheduler M:N mapeando goroutines em threads do OS. Para esta API:

- Cada request roda em sua própria goroutine (gerenciada pelo net/http)
- Sem uso de goroutine pools (o scheduler Go é eficiente o suficiente)
- `context.Context` propagado em toda a call chain para cancelamento e timeout
- `errgroup` para operações paralelas dentro de um handler (ex: buscar de DB + cache em paralelo)

## Métricas (Prometheus)

```
http_requests_total{method, path, status}   counter
http_request_duration_seconds{method, path} histogram (buckets: 1ms→10s)
db_pool_acquired_connections               gauge
db_pool_idle_connections                   gauge
cache_hits_total / cache_misses_total      counter
```

Expostas em `/metrics` (protegido por IP allowlist).

## Profiling (pprof)

Endpoints disponíveis em `/debug/pprof/` (apenas em ambiente de dev/staging):

| Endpoint | Uso |
|---|---|
| `/debug/pprof/profile?seconds=30` | CPU profile |
| `/debug/pprof/heap` | Heap allocation snapshot |
| `/debug/pprof/goroutine` | Goroutine dump (detecta leaks) |
| `/debug/pprof/trace?seconds=5` | Execution trace |

## Comparação Go vs Java Virtual Threads

| Aspecto | Go 1.22 | Java 21 VT |
|---|---|---|
| Modelo de concorrência | goroutines (M:N) | Virtual Threads (M:N sobre carrier threads) |
| Stack inicial | ~2 KB | ~4 KB |
| Startup time | ~50ms | ~1.5-2s |
| Memória idle | ~28 MB | ~210 MB |
| GC | incremental, baixas pausas | G1/ZGC, pausas configuráveis |
| Ecosystem | stdlib forte, menos libs | Maven Central, Spring, enorme |

**Conclusão**: Go vence em densidade de instâncias e latência de cauda. Java VT vence em ecossistema, ferramental corporativo e familiaridade de times enterprise.

## Graceful Shutdown

```go
srv := &http.Server{Handler: router}

quit := make(chan os.Signal, 1)
signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
<-quit

ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()
srv.Shutdown(ctx)  // drena requests em andamento
pgPool.Close()
redisClient.Close()
```

## Decisões Arquiteturais

Ver ADRs:
- [ADR-001: chi vs gin vs fiber](docs/adr/ADR-001-chi-vs-gin-vs-fiber.md)
- [ADR-002: stdlib vs ORM](docs/adr/ADR-002-stdlib-vs-orm.md)
