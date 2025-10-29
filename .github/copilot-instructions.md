# Instruções para Agentes de IA - BBDW 2025

## Visão Geral do Projeto

Este é um sistema de análise de clusters Kubernetes/OpenShift baseado em IA, desenvolvido para demonstração no BBDW 2025. O objetivo é usar Inteligência Artificial para auxiliar no controle do binpacking ratio em clusters Kubernetes.

### Arquitetura de Componentes

```
┌─────────────────────────────────────────────────────────┐
│  Frontend (agent-ai/src/main/resources/META-INF/)      │
│  └─ dashboard.html, feedback.html, index.html          │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│  Backend - Quarkus Java 21 (agent-ai/)                 │
│  ├─ ChatResource: Endpoints de chat (síncronos/SSE)    │
│  ├─ Múltiplos Agents (AgentBBDW, AgentGemini, etc.)    │
│  ├─ Redis: Persistência de memória de chat             │
│  ├─ RAG: Embeddings OpenAI + Redis Vector Store        │
│  ├─ Feedback System: Análise de sentimento             │
│  └─ Memory Compaction: Resumo automático de histórico  │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│  MCP Server - Node.js (mcp-server-k8s-live/)           │
│  └─ Fornece ferramentas para consultar K8s via MCP     │
│     (pods, deployments, events, logs, binpacking, etc) │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│  Cluster Kubernetes/OpenShift                          │
└─────────────────────────────────────────────────────────┘
```

## Padrões Arquiteturais Essenciais

### 1. Agents AI via @RegisterAiService (LangChain4j)

Cada modelo de IA é um serviço declarativo usando anotações:

```java
@RegisterAiService(
    modelName = "my-model",
    chatMemoryProviderSupplier = BeanChatMemoryProviderSupplier.class
)
@ApplicationScoped
public interface AgentBBDW {
    
    @McpToolBox("k8s-server")  // Conecta ao MCP Server para tools
    @SystemMessage("...")       // Define personalidade do agent
    String sendMessageWithMcp(@MemoryId String memoryId, @UserMessage String message);
}
```

- **Convenção**: Um agente POR modelo de LLM (ver `agent-ai/src/main/java/com/redhat/chat/Agent*.java`)
- **Routing**: `ChatResource.routeMessage()` seleciona o agente baseado no parâmetro `model`
- **Configuração**: Cada agente tem seu próprio `modelName` mapeado em `application.properties`

### 2. MCP (Model Context Protocol) - Ponte para Kubernetes

O `mcp-server-k8s-live` expõe ferramentas que os agents podem invocar:

- **Protocolo**: Suporta STDIO, SSE e HTTP Streamable (JSON-RPC)
- **Tools Registry**: `src/tools/registry.js` centraliza todas as ferramentas
- **Autenticação**: Via `K8S_BEARER_TOKEN` e `K8S_API_URL` (env vars)
- **Tool Examples**: `get_live_binpacking`, `get_pods`, `get_logs`, `get_events`, `get_deployments`

**Configuração no Quarkus**:
```properties
quarkus.langchain4j.mcp.k8s-server.url=${MCP_SERVER:http://localhost:3000/mcp}
```

### 3. Persistência de Memória com Redis

- **Store Customizado**: `RedisChatMemoryStore` implementa `ChatMemoryStore` do LangChain4j
- **Estrutura**: `chat-memory:{sessionId}` → lista JSON de mensagens
- **Compactação Automática**: `ChatMemoryCompactionService` resume mensagens antigas usando IA
  - Mantém últimas 6 mensagens intactas
  - Compacta se > 10 mensagens no histórico
  - Endpoint: `POST /compaction/compact-all`

### 4. Sistema de Feedback com Análise de Sentimento

- **Arquitetura Assíncrona**: Fila in-memory + processamento em lote
- **Sentiment Agent**: `SentimentAnalysisAgent` analisa feedbacks consolidados
- **Endpoints**:
  - `POST /feedback` - Submete feedback
  - `GET /feedback/analysis` - Análise atual
  - `GET /feedback/trigger-processing` - Força processamento

## Fluxos de Desenvolvimento Críticos

### Executar o Sistema Localmente

```bash
# 1. Iniciar Redis
docker-compose up -d

# 2. Configurar variáveis (obrigatórias)
export OPENAI_API_KEY=your-key
export MCP_SERVER=http://localhost:3000/mcp  # ou endpoint do MCP
export K8S_API_URL=https://your-cluster:6443
export K8S_BEARER_TOKEN=your-token

# 3. Iniciar MCP Server
cd mcp-server-k8s-live
npm install
npm start  # Porta 3000 por padrão

# 4. Iniciar Quarkus App (em outra aba)
cd agent-ai
./mvnw quarkus:dev  # Porta 8080

# 5. Acessar UI
open http://localhost:8080
```

### Build e Deploy no OpenShift

```bash
# Build da aplicação Quarkus
cd agent-ai
./mvnw clean package -DskipTests

# Deploy no OpenShift
oc new-app . --name=agent-ai \
  -e OPENAI_API_KEY=your-key \
  -e MCP_SERVER=http://mcp-server:3000/mcp \
  -e REDIS_URL=redis://redis:6379

# IMPORTANTE: Aumentar timeout do Router (modelos lentos como GPT-5)
oc annotate route agent-ai haproxy.router.openshift.io/timeout=600s
```

**Problema Comum**: Timeout de 30s do OpenShift Router causa `ERR_EMPTY_RESPONSE` para modelos lentos. Sempre configure o timeout!

### Adicionar Novo Modelo de IA

1. **Criar o Agent Interface** (`agent-ai/src/main/java/com/redhat/chat/`):
```java
@RegisterAiService(modelName = "novo-modelo", ...)
public interface AgentNovoModelo {
    @McpToolBox("k8s-server")
    @SystemMessage("...")
    String sendMessageWithMcp(@MemoryId String memoryId, @UserMessage String message);
}
```

2. **Configurar em `application.properties`**:
```properties
quarkus.langchain4j.novo-modelo.chat-model.provider=openai
quarkus.langchain4j.openai.novo-modelo.chat-model.model-name=gpt-4o
quarkus.langchain4j.openai.novo-modelo.api-key=${openai.key}
quarkus.langchain4j.openai.novo-modelo.timeout=${model.timeout}
```

3. **Adicionar no `ChatResource`**:
```java
@Inject AgentNovoModelo agentNovoModelo;

// Atualizar routeMessage() com novo case
```

### Adicionar Nova Ferramenta MCP

1. **Criar handler** em `mcp-server-k8s-live/src/tools/`:
```javascript
export async function myNewTool(args) {
    const data = await k8sGet('/api/v1/...');
    return { content: [{ type: 'text', text: JSON.stringify(data) }] };
}
```

2. **Registrar em `registry.js`**:
```javascript
{
    name: 'my_new_tool',
    description: 'Descrição da ferramenta',
    inputSchema: { type: 'object', properties: { ... } },
    handler: myNewTool
}
```

## Convenções Específicas do Projeto

### Estrutura de Endpoints REST

- **Chat**: `/chat/message` (POST, síncrono) e `/chat/stream` (POST, SSE)
- **Memória**: `/chat/history/{sessionId}` (GET), `/chat/memory/{sessionId}` (DELETE)
- **RAG**: `/rag/ingest` (POST), `/rag/status` (GET)
- **Feedback**: `/feedback` (POST), `/feedback/analysis` (GET)
- **Compactação**: `/compaction/compact-all` (POST)
- **Admin**: `/admin/redis/keys` (GET), `/admin/mcp/events/{requestId}` (GET)

### Configuração de Modelos LLM

**Padrão de nomeação**:
- `my-model`: gpt-4o-mini (padrão)
- `gpt35-model`: gpt-3.5-turbo
- `gpt4o-mini-model`: gpt-4o-mini
- `gpt4o-nano-model`: gpt-4o-nano
- `gemini-model`: gemini-2.5-flash

**Timeouts**: Todos usam `model.timeout=300s` (configurável via env)

### Gestão de Memória de Chat

- **Max Messages**: 30 mensagens por sessão (configurável)
- **Session ID**: Gerado pelo cliente (UUID), usado como `memoryId`
- **Compactação**: Automática via endpoint ou scheduled (se habilitado)
- **Formato Redis**: Lista de `StoredChatMessage` (mensagem + timestamp)

### RAG (Retrieval Augmented Generation)

- **Embedding Model**: `text-embedding-3-small` (OpenAI)
- **Vector Store**: Redis com índice `openshift-docs`
- **Documentos**: `agent-ai/src/main/resources/rag-documents/` (MD, TXT, PDF, HTML)
- **Segmentação**: Max 500 chars por segmento, overlap de 50 chars
- **Ingestão**: Manual via endpoint `/rag/ingest`

## Debugging e Observabilidade

### Logs do MCP

O `McpEventService` captura chamadas de tools MCP:
- **Thread-local RequestId**: Correlaciona logs de uma requisição
- **Pattern Matching**: Extrai tool names dos logs do MCP Transport
- **Endpoint de Debug**: `GET /admin/mcp/events/{requestId}` mostra tools chamados

### Logs Importantes

```bash
# Ver logs do Quarkus
./mvnw quarkus:dev

# Ver logs do MCP Server
K8S_API_URL=... K8S_BEARER_TOKEN=... npm start

# Ver logs do Redis
docker-compose logs -f redis
```

### Verificar Estado do Redis

```bash
# Via endpoint
curl http://localhost:8080/admin/redis/keys

# Diretamente no Redis
docker exec -it bbdw-2025-redis-1 redis-cli
> KEYS chat-memory:*
> LRANGE chat-memory:{sessionId} 0 -1
```

## Dependências Externas Críticas

- **Quarkus**: 3.28.5 (framework base)
- **LangChain4j**: Integrado via `quarkus-langchain4j-bom`
- **Redis**: 7.2.0-v19 (stack-server com RediSearch para vector store)
- **MCP SDK**: `@modelcontextprotocol/sdk` (Node.js)
- **Node.js**: 18+ (para MCP Server)
- **Java**: 21 (para Quarkus)

## Problemas Conhecidos e Soluções

1. **Timeout em produção**: Configure `haproxy.router.openshift.io/timeout=600s` no Route
2. **MCP não conecta**: Verifique que `MCP_SERVER` está acessível e com protocolo correto (SSE/HTTP)
3. **Redis não persiste**: Use volume nomeado no docker-compose (já configurado)
4. **RAG não encontra documentos**: Rode `/rag/ingest` para popular o vector store
5. **Agents não usam MCP**: Verifique se `useMcp=true` no request E método tem `@McpToolBox`
