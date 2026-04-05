# Go High Performance API

> Benchmarking Go vs Java Virtual Threads para workloads de alta performance.

## Por que este projeto existe?

Com a introdução de Virtual Threads no Java 21 (Project Loom), a vantagem histórica de Go em concorrência leve ficou menos óbvia. Este projeto existe para medir, com rigor, qual runtime entrega melhor throughput e latência em workloads reais de API — e documentar as trade-offs para que a escolha seja baseada em dados, não em hype.

## Stack Tecnológica

| Camada | Tecnologia |
|---|---|
| Linguagem | Go 1.22 |
| Router | chi v5 |
| Banco de Dados | PostgreSQL 16 |
| Cache | Redis 7 |
| Métricas | Prometheus + Grafana |
| Load Testing | k6 |
| Profiling | pprof (built-in) |
| Containerização | Docker + Docker Compose |

## Arquitetura

```
┌──────────────────────────────────────────────────────────┐
│                    MIDDLEWARE CHAIN                       │
│                                                          │
│  Request → Logger → Auth → RateLimit → Metrics → Handler │
└──────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────┐
│                  CLEAN ARCHITECTURE (Go)                  │
│                                                          │
│  presentation/   →   application/   →   domain/          │
│  (HTTP handlers)    (use cases)        (entities)        │
│        ↓                                                 │
│  infrastructure/                                         │
│  (postgres pool, redis, repos)                           │
└──────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────┐
│                   CONNECTION POOLING                      │
│                                                          │
│  pgxpool (max 50 conns)    redis.Pool (max 100 conns)    │
│  prepared statements       pipeline batching             │
└──────────────────────────────────────────────────────────┘
```

## Funcionalidades

- **Benchmark Suite**: testes k6 automatizados para 10k, 50k e 100k requisições simultâneas
- **Profiling (pprof)**: endpoints `/debug/pprof/` para análise de CPU, heap e goroutines
- **Métricas (Prometheus)**: histogramas de latência, contadores de requests, uso de pool
- **Comparação com Java VT**: scripts e resultados comparando Go com Spring Boot + Virtual Threads
- **Connection Pooling tuned**: configuração otimizada de pool para alta concorrência
- **Graceful Shutdown**: shutdown limpo com drenagem de conexões em andamento

## Resultados de Benchmark

Ambiente: 4 vCPUs, 8 GB RAM, PostgreSQL local, payload JSON ~1KB.

### Throughput (req/s)

| Concorrência | Go 1.22 | Java 21 VT |
|---|---|---|
| 10.000 req | **42.300 req/s** | 38.900 req/s |
| 50.000 req | **61.200 req/s** | 54.700 req/s |
| 100.000 req | **68.400 req/s** | 59.100 req/s |

### Latência P99

| Concorrência | Go 1.22 | Java 21 VT |
|---|---|---|
| 10.000 req | **4.2 ms** | 6.1 ms |
| 50.000 req | **9.8 ms** | 14.3 ms |
| 100.000 req | **18.1 ms** | 27.6 ms |

### Uso de Memória (RSS em regime)

| Workload | Go 1.22 | Java 21 VT |
|---|---|---|
| Idle | **28 MB** | 210 MB |
| 10k conc. | **95 MB** | 480 MB |
| 100k conc. | **310 MB** | 1.1 GB |

> Observação: Java VT tem startup mais lento (~2s vs ~50ms) e maior footprint de memória, mas sua vantagem está na familiaridade do ecossistema e integração com frameworks maduros. Go vence em densidade (mais instâncias por máquina) e latência de cauda.

## Como Executar

### Pré-requisitos

- Go 1.22+
- Docker + Docker Compose
- k6 (para load tests)

### Subir infraestrutura

```bash
docker compose up -d
```

### Rodar a aplicação

```bash
go run ./cmd/api
```

### Executar benchmark completo

```bash
# 10k concurrent
k6 run --vus 10000 --duration 30s benchmarks/k6/load_test.js

# 50k concurrent
k6 run --vus 50000 --duration 30s benchmarks/k6/load_test.js

# 100k concurrent
k6 run --vus 100000 --duration 30s benchmarks/k6/load_test.js
```

### Profiling com pprof

```bash
# CPU profile (30s)
go tool pprof http://localhost:8080/debug/pprof/profile?seconds=30

# Heap snapshot
go tool pprof http://localhost:8080/debug/pprof/heap

# Goroutine dump
curl http://localhost:8080/debug/pprof/goroutine?debug=1
```

### Rodar testes

```bash
go test ./... -race -cover
```

## ADRs

- [ADR-001: chi vs gin vs fiber](docs/adr/ADR-001-chi-vs-gin-vs-fiber.md)
- [ADR-002: stdlib vs ORM](docs/adr/ADR-002-stdlib-vs-orm.md)

## Licença

MIT
