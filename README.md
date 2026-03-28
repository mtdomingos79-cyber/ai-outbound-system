# AI Outbound System

Sistema de prospecção outbound automatizado com IA, integrando CRM, WhatsApp Business API e plataforma de email/SMS para qualificação e nutrição de leads em escala.

## O problema

Prospecção manual é cara, lenta e inconsistente. A equipe comercial gasta horas em tarefas repetitivas — buscar contatos, enviar mensagens, fazer follow-up — e ainda perde o timing certo de abordagem.

## A solução

Pipeline automatizado que vai da lista de prospects até a conversa qualificada no WhatsApp, com IA gerando personalização, sequências automáticas e registro completo no CRM.

## Como funciona

```
Lista de prospects (CSV/planilha)
    ↓
Enriquecimento de dados (web scraping + busca manual)
    ↓
Importação para CRM (Atlas)
    ↓
Segmentação e priorização
    ↓
Templates de mensagem aprovados (Meta Business API)
    ↓
Disparo via WhatsApp Business API (Whapi)
    ↓
Lead responde → IA qualifica e registra no CRM
    ↓
Handoff para comercial com contexto completo
```

## Arquitetura

```
Fontes de dados (CSV, web)
    ↓
Atlas CRM (gestão de leads e pipeline)
    ↓
SendPulse (sequências de email/SMS/WhatsApp)
    ↓
Whapi (WhatsApp Business API gateway)
    ↓
Meta Business API (templates aprovados)
    ↓
IA (qualificação e personalização de mensagens)
```

## Stack

- **Atlas CRM** — gestão de pipeline e leads
- **SendPulse** — automação de sequências multicanal
- **Whapi** — gateway WhatsApp Business API
- **Meta Business API** — templates HSM aprovados
- **n8n** — orquestração dos fluxos de automação
- **Claude API** — qualificação e personalização com IA

## Funcionalidades

- Importação em lote de prospects com enriquecimento automático
- Segmentação por perfil e priorização por score
- Sequências automáticas de follow-up multicanal
- Templates HSM aprovados para disparo em escala
- Qualificação de respostas com IA antes do handoff comercial
- Dashboard de pipeline com status de cada lead

## Configuração

```env
WHAPI_TOKEN=seu_token_aqui
SENDPULSE_API_KEY=sua_api_key
SENDPULSE_API_SECRET=seu_api_secret
META_ACCESS_TOKEN=seu_token_aqui
META_PHONE_NUMBER_ID=seu_phone_id
ATLAS_API_KEY=sua_chave_aqui
ANTHROPIC_API_KEY=sua_chave_aqui
```

## Resultados

- Pipeline estruturado com 80+ leads qualificados
- Abordagem outbound ativa via WhatsApp com templates aprovados
- Tempo de resposta ao lead reduzido de horas para minutos
- Comercial recebe apenas leads já qualificados pela IA

---

Construído por [Matheus Domingos](https://github.com/mtdomingos79-cyber) — AI Product Operator
