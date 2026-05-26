---
name: henrique-whatsapp-automacao
description: Conectar agentes Claude ao WhatsApp via Z-API ou API Oficial do WhatsApp Business. Estrutura webhooks, configuração de agente SDR, integração com Supabase para histórico de conversas e automação de fluxos comerciais. Use quando precisar criar ou configurar um agente IA que atende, qualifica e converte leads via WhatsApp.
license: MIT
metadata:
  author: souhenriquesantos
  version: "1.0.0"
---

# WhatsApp & Automação com Agentes IA

Stack completo para conectar Claude ao WhatsApp e automatizar operações comerciais. Suporta Z-API (QR Code) e API Oficial do WhatsApp Business.

## Quando usar

- Criar agente SDR que atende leads via WhatsApp
- Configurar webhook Z-API com processamento via Inngest
- Estruturar histórico de conversas no Supabase
- Implementar qualificação automática com tool use
- Montar CRM Kanban com movimentação automática por agente
- Criar follow-up automatizado pós-captura de lead

## Stack técnico

```
WhatsApp (Z-API / API Oficial)
  ↓ webhook
Next.js API Route (/api/webhook/whatsapp)
  ↓ evento async
Inngest (fila de processamento)
  ↓ executa
Agente Claude (claude-sonnet-4-5)
  ↓ tool use
Supabase (leads, mensagens, kanban)
  ↓ broadcast
Pusher (live feed em tempo real)
```

## Configuração Z-API

### 1. Inicializar conexão
```typescript
// Buscar QR code para escanear
GET /api/whatsapp/qr
// Retorna: { qr: "base64...", status: "disconnected" | "connected" }
```

### 2. Webhook de entrada
```typescript
// app/api/webhook/whatsapp/route.ts
export async function POST(req: Request) {
  const body = await req.json()
  await inngest.send({
    name: "sdr/message.received",
    data: { phone: body.phone, text: body.text, ... }
  })
  return Response.json({ ok: true }) // responde imediato (< 3s)
}
```

### 3. Enviar mensagem
```typescript
// lib/zapi.ts
export async function zapiSendText(phone: string, text: string) {
  await fetch(`${ZAPI_URL}/send-text`, {
    method: "POST",
    headers: { "Client-Token": ZAPI_TOKEN },
    body: JSON.stringify({ phone, message: text })
  })
}
```

## Agente SDR — Tool Use

### 5 ferramentas disponíveis
```typescript
const tools: Tool[] = [
  { name: "etiquetar_lead", description: "Adiciona tag ao lead (ex: 'qualificado', 'hot', 'perdido')" },
  { name: "mover_kanban", description: "Move lead para outro estágio do CRM" },
  { name: "qualificar_lead", description: "Salva score de qualificação (0-100) com justificativa" },
  { name: "agendar_reuniao", description: "Registra agendamento com data, hora e link" },
  { name: "notificar_humano", description: "Envia alerta para vendedor humano assumir conversa" }
]
```

### Loop agentico
```typescript
while (response.stop_reason === "tool_use") {
  const toolUses = response.content.filter(b => b.type === "tool_use")
  for (const tool of toolUses) {
    broadcastEvent(agentId, { type: "tool_call_start", tool: tool.name })
    const result = await executeTool(tool.name, tool.input)
    messages.push({ role: "user", content: [{ type: "tool_result", ... }] })
  }
  response = await claude.messages.create({ messages, tools, ... })
}
```

## Regras operacionais

1. Webhook SEMPRE retorna 200 imediato (Inngest processa async)
2. Histórico de contexto: últimas 20 mensagens da conversa
3. Loop agentico: máximo 10 iterações por mensagem
4. Áudio: transcrever com Whisper antes de passar ao agente
5. Notificar humano quando score < 30 ou quando agente não sabe responder
6. Rate limit: 1 mensagem/segundo por número (Z-API)
