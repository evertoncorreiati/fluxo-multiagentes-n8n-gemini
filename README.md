[README.md](https://github.com/user-attachments/files/35773414/README.md)
# Fluxo Multiagentes com Gemini (n8n)

Atividade em grupo: expansão de um fluxo de atendimento multiagentes no n8n usando modelos Google Gemini.

## Link do chat (n8n)

Teste o fluxo pelo chat público: https://grupo-multiagentes.app.n8n.cloud/webhook/00000000-0000-0000-0000-000000000000/chat

## Como funciona

O usuário envia uma mensagem pelo chat. O **Agente Orquestrador** (temperatura 0.1) classifica a intenção em `TÉCNICO`, `COMERCIAL`, `FINANCEIRO` ou `OUTRO`. O nó **Roteador** (Switch) encaminha a mensagem para o especialista correspondente, e o **Agente Revisor de Qualidade** ajusta o tom e entrega a resposta final.

```
Chat → Orquestrador → Roteador ─┬─ TÉCNICO    → Agente 2A Técnico    ─┐
                                ├─ COMERCIAL  → Agente 2B Comercial  ─┤
                                ├─ FINANCEIRO → Agente 2C Financeiro ─┼→ Revisor → Resposta
                                └─ OUTRO      → Agente Orientador    ─┘
```

## O que foi implementado

- Nova categoria `FINANCEIRO` no prompt do Agente de Triagem (boletos, segunda via, notas fiscais, pagamentos e reembolsos).
- Nova rota `FINANCEIRO` no Switch.
- **Agente 2C Especialista Financeiro**, conectado ao Google Gemini, com saída ligada ao Revisor de Qualidade.
- Tratamento de mensagens fora das opções: a categoria `OUTRO` cai na saída de fallback do Switch e vai para o **Agente Orientador**, que recusa assuntos externos com educação e apresenta as categorias disponíveis.
- Comparação no Switch tolerante a espaços, maiúsculas/minúsculas e à ausência de acento em `TÉCNICO`.

## Testes

| Mensagem enviada | Classificação esperada | Caminho |
|---|---|---|
| "Bom dia, preciso da segunda via do meu boleto" | FINANCEIRO | Orquestrador → Roteador → Agente 2C → Revisor |
| "Qual a previsão do tempo amanhã?" | OUTRO | Orquestrador → Roteador (fallback) → Orientador → Revisor |

## Como importar

1. No n8n, crie um novo workflow e use **Import from File** com o arquivo `fluxo_multi_agentes_gemini.json`.
2. Configure suas credenciais do Google Gemini e do Google Sheets (as credenciais não vão junto no arquivo).
3. Abra o chat do workflow e envie as mensagens de teste.

## Tecnologias

n8n, Google Gemini, Google Sheets.
