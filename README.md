# n8n-furia

Fluxos de automação em **n8n** que criei para o atendimento via WhatsApp de uma loja de veículos (Furia Motors). Este repositório existe **apenas para fins de portfólio**.

> Todos os dados sensíveis foram removidos: chaves de API, tokens, domínios, telefones, e-mails, dados de clientes e de execuções. Os valores no lugar (`SUA_GEMINI_API_KEY`, `example.com` etc.) são placeholders.

## O que os fluxos fazem

Atendimento automatizado no WhatsApp com IA, CRM e passagem para atendente humano.

| Grupo | Fluxos | Função |
|---|---|---|
| **1.x WPP** | Entrada, Fila 30min, Remover da Fila, Gerente da Fila | Recebe mensagens da WhatsApp Cloud API e agrupa as mensagens em fila/buffer (Redis) antes de processar |
| **2.x OUT / CORE / JANELA** | Chatwoot → WhatsApp, IA → WhatsApp, Envio WhatsApp, Reacende Janela 23h | Envio de respostas (humano ou IA), controle da janela de 24h do WhatsApp e pesquisa CSAT |
| **3.x BOT** | IA Atendimento, Buscar Veículos, Cadastro Cliente, Transferir Para Humano, GET Hora | Agente de IA com ferramentas: busca de estoque, cadastro de clientes no CRM, transferência para humano |
| **4. UTIL** | Geração de PDF | Gera contratos em PDF (HTML → Gotenberg) |
| **5. UTIL** | Processamento de Mídia | Transcreve áudio (Whisper), converte mídia (FFmpeg) e analisa imagens/vídeos/documentos com IA |

Os arquivos `Beta`, `Testes`, `Nodes Avulsos` e `Teste de cadastro...` são versões de teste e rascunhos.

## Stack

n8n · WhatsApp Cloud API · Chatwoot · Twenty CRM · Redis · Postgres · Google Gemini · OpenAI · Whisper · FFmpeg · Gotenberg · Google Drive

## Uso de IA

Os fluxos foram criados por mim. Usei IA (Claude, da Anthropic) **apenas** para preparar este repositório:

- remover os dados sensíveis dos arquivos exportados (chaves de API, tokens, domínios, telefones, e-mails, dados de clientes e de execuções);
- organizar o repositório e escrever este README e a licença;
- fazer o commit e o push.

Por isso o Claude aparece como colaborador nos commits. A lógica e a construção dos fluxos não foram feitas pela IA.

## Licença

**Copyright © 2026 Rosa (Edimarf09). Todos os direitos reservados (All rights reserved).**

Este código é publicado apenas para fins de portfólio e visualização. Não é permitido copiar, modificar, distribuir ou usar comercialmente sem autorização por escrito do autor. Veja [LICENSE](LICENSE).
