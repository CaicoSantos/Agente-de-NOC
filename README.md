# Agente de NOC com IA (AIOps)

Agente de automação que recebe alertas de incidentes por webhook, usa inteligência artificial para classificar a severidade, indicar a causa provável e sugerir o próximo passo, salva o incidente em um banco de dados e avisa a equipe pelo Telegram.

Projeto pessoal de portfólio, construído para aplicar IA e automação (AIOps) a um problema real de operações: reduzir o tempo entre o alerta chegar e a equipe saber o que fazer com ele.

## O que ele faz

- Recebe alertas de incidentes por requisição HTTP (webhook)
- Classifica a severidade do incidente, de P1 (crítico) a P4 (baixo), com o Google Gemini
- Indica a causa provável e sugere o próximo passo da tratativa
- Salva o incidente classificado no Supabase, na tabela `public.incidentes`
- Envia notificação formatada para a equipe no Telegram

> Status: fluxo funcionando de ponta a ponta. Alertas de teste (INC-031 e INC-032) foram recebidos, classificados pela IA, salvos no banco e notificados no Telegram com sucesso.

## Como funciona

```text
Alerta (POST) → Webhook no n8n → Google Gemini classifica
              → Supabase salva o incidente → Telegram avisa a equipe
```

1. **Webhook** — recebe o alerta por requisição POST no caminho `aiops-alerta`.
2. **Basic LLM Chain + Google Gemini Chat Model** — analisa o alerta e responde com a classificação estruturada: severidade, causa provável e próximo passo.
3. **Supabase (Create a row)** — grava o incidente na tabela `public.incidentes`.
4. **Telegram (Send a text message)** — envia o aviso formatado em HTML para a equipe.

## Stack

| Tecnologia | Uso no projeto |
| --- | --- |
| n8n | Orquestração do workflow e integração entre os serviços |
| Google Gemini | Classificação de severidade, causa provável e próximo passo |
| Supabase | Banco de dados PostgreSQL onde os incidentes são salvos |
| SQL | Criação e ajuste da tabela e das permissões de acesso |
| Webhook / APIs REST | Recebimento dos alertas e comunicação entre os nós |
| Telegram API | Notificação da equipe sobre novos incidentes |
| JSON | Formato dos alertas e da resposta estruturada da IA |

## Base de incidentes

A tabela `public.incidentes` foi povoada inicialmente com 30 incidentes reais de operação (INC-001 a INC-030), importados de uma planilha de controle. Essa base histórica é o que permite, na próxima etapa do projeto, o agente consultar incidentes anteriores parecidos antes de sugerir a causa e o próximo passo de um alerta novo.

A visualização desses dados fica no projeto irmão, o [Painel de Incidentes NOC](https://github.com/CaicoSantos/painel-noc-caico), publicado em [caicosantos.github.io/painel-noc-caico](https://caicosantos.github.io/painel-noc-caico/), com KPIs, gráficos por severidade e categoria e tabela com busca e filtros.

## Como rodar

### Pré-requisitos

- Conta no n8n (Cloud ou self-hosted)
- Conta no Supabase, com um projeto criado
- Chave de API do Google Gemini, criada no Google AI Studio
- Bot do Telegram criado com o BotFather e o ID do chat que receberá os avisos

### Passo a passo

1. Crie a tabela `incidentes` no Supabase, com os campos do incidente (ticket, início, severidade, ativo/serviço, categoria, status, responsável, causa provável e próximo passo).
2. Importe o arquivo `agente-de-noc (1).json` deste repositório no n8n.
3. Crie as credenciais no n8n:
   - **Google Gemini** — para o nó Google Gemini Chat Model
   - **Supabase** — para gravar na tabela `incidentes`
   - **Telegram** — com o token do bot
4. Ative o workflow e envie um alerta de teste por POST para a URL do webhook `aiops-alerta`.
5. Confira o registro criado no Table Editor do Supabase e a notificação recebida no Telegram.

> Nunca versione chaves de API, tokens ou senhas no repositório. As credenciais ficam salvas apenas dentro do n8n.

## Desafios encontrados e aprendizados

- **Formatação no Telegram** — as tags HTML apareciam como texto literal na mensagem; a correção foi definir o Parse Mode como HTML nos campos adicionais do nó do Telegram.
- **Coluna faltando no banco** — o campo `proximo_passo` precisou ser criado via SQL na tabela `incidentes` antes de o mapeamento funcionar.
- **Permissões no Supabase** — a gravação exigiu ajuste de permissões e uso da chave adequada do projeto, em vez da chave pública.
- **Saída estruturada da IA** — o prompt foi desenhado para a IA responder em formato previsível, permitindo mapear cada campo direto para a coluna certa da tabela.

## Próximos passos

- Fazer o agente consultar os incidentes antigos no Supabase antes de classificar um alerta novo, usando o histórico para sugerir causa e próximo passo com mais precisão
- Adicionar imagens do workflow, da notificação no Telegram e da tabela de incidentes a este README
- Tratar erros e reenvios no webhook, para nenhum alerta se perder

## Autor

Caico Santos — desenvolvedor júnior em transição para automação e IA aplicada.

- GitHub: [github.com/CaicoSantos](https://github.com/CaicoSantos)
- LinkedIn: [linkedin.com/in/caíco-santos](https://linkedin.com/in/caíco-santos/)
