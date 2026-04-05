# ADR-002: stdlib (pgx) vs ORM

**Status**: Aceito  
**Data**: 2024-11-15  
**Decisores**: Lucas Albuquerque

## Contexto

Para acesso ao banco de dados PostgreSQL, precisamos decidir entre usar SQL direto (via pgx/pgxpool) ou um ORM como GORM ou ent.

## Opções Consideradas

### pgx (stdlib-style)

- Driver PostgreSQL nativo em Go, sem dependências adicionais
- SQL escrito manualmente, total controle sobre queries
- pgxpool para connection pooling com configuração granular
- Suporte a prepared statements, COPY protocol, listen/notify
- Zero overhead de reflection em runtime para mapeamento de linhas
- `pgx/v5` com suporte a generics para scan type-safe

### sqlc

- Gerador de código: escreve SQL, gera structs e métodos Go type-safe
- Zero reflection em runtime
- Queries validadas em compile time contra o schema do banco
- Melhor dos dois mundos: SQL explícito + código gerado type-safe

### GORM

- ORM popular, API estilo ActiveRecord
- Conveniente para CRUDs simples
- Reflection pesada, queries geradas podem ser subótimas
- Difícil de otimizar queries específicas sem sair do ORM
- N+1 queries fáceis de introduzir acidentalmente
- Benchmark: 3-5x mais lento que pgx para reads em massa

### ent (Meta/Facebook)

- ORM com geração de código, type-safe
- Schema definido em Go
- Queries mais controláveis que GORM
- Steep learning curve, abstração pesada

## Decisão

Escolhemos **pgx + sqlc**.

## Justificativa

1. **Performance**: pgx é o driver mais rápido para PostgreSQL em Go. Em nossos benchmarks internos, pgx foi 3.2x mais rápido que GORM para reads de 1k linhas (2.1ms vs 6.7ms).
2. **Controle total**: SQL explícito permite usar índices específicos, CTEs, window functions e features PostgreSQL sem lutar contra o ORM.
3. **Previsibilidade**: nenhuma query surpresa. O que está no `.sql` é exatamente o que vai para o banco.
4. **sqlc elimina boilerplate**: os structs e métodos são gerados automaticamente, mantendo type-safety sem escrever scan manual para cada query.
5. **Connection pooling fino**: `pgxpool` permite configurar `MaxConns`, `MinConns`, `HealthCheckPeriod` com precisão necessária para alta concorrência.

## Consequências

- Migrations manuais (usamos `golang-migrate`), sem auto-migrate do ORM.
- Para queries dinâmicas complexas (filtros opcionais), precisamos de query builders manuais ou `squirrel`. Aceitável para os poucos endpoints que precisam disso.
- Devs precisam conhecer SQL — considerado pré-requisito para trabalhar em APIs de alta performance de qualquer forma.
- sqlc requer rodar `sqlc generate` após mudanças em `.sql` (integrado ao Makefile).
