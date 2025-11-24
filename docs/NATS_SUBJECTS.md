# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-ugc-hub.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-ugc-hub.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-ugc-hub.state.mcp.create` - Criação de novo MCP
- `mcp-ugc-hub.state.mcp.update` - Atualização de MCP existente
- `mcp-ugc-hub.state.mcp.delete` - Exclusão de MCP
- `mcp-ugc-hub.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-ugc-hub.state.events.>` - Todos os eventos de estado
- `mcp-ugc-hub.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-ugc-hub.state.events.template` - Eventos relacionados a templates
- `mcp-ugc-hub.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-ugc-hub.state.cache.invalidate` - Invalidação de cache
- `mcp-ugc-hub.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-ugc-hub.mcp.generate` - Geração de projeto MCP
- `mcp-ugc-hub.mcp.validate` - Validação de projeto MCP
- `mcp-ugc-hub.mcp.deploy` - Deploy de projeto MCP
- `mcp-ugc-hub.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-ugc-hub.mcp.handlers.>` - Todos os handlers MCP
- `mcp-ugc-hub.mcp.handlers.tools` - Handlers de tools
- `mcp-ugc-hub.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-ugc-hub.ai.chat` - Requisições de chat
- `mcp-ugc-hub.ai.rag` - Operações de RAG
- `mcp-ugc-hub.ai.memory` - Operações de memória
- `mcp-ugc-hub.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-ugc-hub.ai.models.>` - Operações com modelos
- `mcp-ugc-hub.ai.models.load` - Carregamento de modelo
- `mcp-ugc-hub.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-ugc-hub.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-ugc-hub.infrastructure.storage.>` - Operações de storage
- `mcp-ugc-hub.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-ugc-hub.services.orchestration.>` - Operações de orquestração
- `mcp-ugc-hub.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-ugc-hub.monitoring.metrics.>` - Publicação de métricas
- `mcp-ugc-hub.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-ugc-hub.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-ugc-hub.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-ugc-hub.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-ugc-hub.<componente>.<evento>` ou `mcp-ugc-hub.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-ugc-hub-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-ugc-hub.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-ugc-hub.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-ugc-hub.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-ugc-hub.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

