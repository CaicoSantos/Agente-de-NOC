# Agente de NOC com IA (AIOps)

Agente de automação que recebe alertas de NOC (Network Operations Center) por webhook, consulta o histórico de incidentes, classifica cada alerta com inteligência artificial usando esse contexto, salva o registro no banco de dados e avisa a equipe no Telegram — sem triagem manual.

Projeto de portfólio construído para aplicar, na prática, AIOps: automação de operações de TI com IA generativa, integração de APIs e banco de dados.

Repositório: [github.com/CaicoSantos/Agente-de-NOC](https://github.com/CaicoSantos/Agente-de-NOC)

## O que ele faz

- Recebe alertas de incidentes por requisição POST
- Consulta os últimos 5 incidentes no Supabase antes de classificar
- Classifica a severidade em **P1, P2, P3 ou P4**
- Indica a causa provável do incidente
- Sugere o próximo passo para a equipe de NOC
- Salva o incidente classificado no Supabase
- Envia a notificação formatada para o Telegram

> Status: fluxo funcionando de ponta a ponta, com consulta ao histórico. Validado em 20/12/2026 com alerta de latência de 280ms e perda de pacotes de 15%, classificado como P1, salvo e notificado no Telegram.

## Como funciona

1. **Webhook (POST, `aiops-alerta`)** — o alerta chega no n8n pela rota `aiops-alerta`.
2. **Supabase (Get many rows)** — busca os últimos 5 incidentes da tabela `public.incidentes`.
3. **Code in JavaScript** — junta o alerta novo com o histórico em um único item.
4. **Basic LLM Chain + Google Gemini Chat Model** — a IA analisa o alerta com o contexto do histórico e devolve a severidade (P1 a P4), a causa provável e o próximo passo.
5. **Supabase (Create a row)** — o incidente classificado é salvo na tabela `public.incidentes`.
6. **Telegram (Send Message)** — a equipe recebe o aviso formatado, com Parse Mode em **HTML**.

```text
Alerta -> Webhook POST aiops-alerta (n8n)
       -> Supabase Get many rows (últimos 5 incidentes)
       -> Code in JavaScript (alerta + histórico)
       -> Basic LLM Chain + Google Gemini
       -> Supabase · public.incidentes
       -> Telegram (Parse Mode HTML)
```

## Prints

Print real do workflow executado com sucesso, com todos os nós verdes e a notificação do Telegram.

### Workflow AIOps no n8n

![Workflow AIOps no n8n](images/workflow-aiops.png)

### Notificação no Telegram

![Notificação no Telegram](images/telegram.png)

### Tabela incidentes no Supabase

![Tabela incidentes no Supabase](images/tabela-incidentes.png)

> Antes de tirar cada print, confira que não aparece nenhuma chave de API, token, senha ou credencial na tela.

## Base de incidentes e resultados

O agente trabalha sobre a base histórica de incidentes do NOC importada para a tabela `public.incidentes`, no Supabase:

| Indicador | Valor |
| --- | ---: |
| Incidentes na base | 30 |
| Período / registros | INC-001 a INC-030 |
| MTTR | 2,07 horas |
| Dentro do SLA | 96,2% |

Dos 30 incidentes, 26 foram resolvidos e 25 deles ficaram dentro do SLA. Essa base é a referência usada para testar a classificação do agente.

### Testes validados

| Teste | Resultado |
| --- | --- |
| INC-031 | Recebido, classificado, salvo e notificado |
| INC-032 | Recebido, classificado, salvo e notificado |
| INC-033 | Recebido, classificado, salvo e notificado |

No teste do INC-031, as tags HTML da mensagem apareceram como texto no Telegram. O ajuste foi definir o **Parse Mode como HTML** nas configurações adicionais do nó do Telegram — depois disso, a notificação passou a chegar formatada.

## Stack

| Tecnologia | Uso no projeto |
| --- | --- |
| n8n | Orquestração do workflow, a partir do webhook `aiops-alerta` |
| Google Gemini | Classificação de severidade, causa provável e próximo passo |
| Supabase | Banco de dados PostgreSQL, tabela `public.incidentes` |
| Telegram | Notificação dos incidentes para a equipe, com Parse Mode HTML |
| APIs REST e JSON | Entrada do alerta e saída estruturada da IA |

## Estrutura do banco de dados

Tabela `public.incidentes`, no Supabase. Além dos campos do controle de incidentes (ticket, datas, severidade, categoria, status e responsável), a tabela tem a coluna `proximo_passo`, preenchida pela classificação da IA junto com a severidade e a causa provável.

## Como rodar

### Pré-requisitos

- Conta no n8n (Cloud ou self-hosted)
- Conta no Supabase, com a tabela `public.incidentes` criada
- Chave de API do Google Gemini, criada no Google AI Studio
- Bot do Telegram e o chat de destino das notificações

### Passo a passo

1. Crie a tabela `incidentes` no Supabase, incluindo a coluna `proximo_passo`.
2. Importe o JSON do workflow **Agente NOC com IA** no n8n.
3. Crie as credenciais no n8n:
   - **Google Gemini** — para o nó Google Gemini Chat Model
   - **Supabase** — use a chave secreta (Secret key) do projeto
   - **Telegram** — token do bot que vai enviar os avisos
4. Confira o webhook: método **POST** e path **`aiops-alerta`**.
5. No nó do Telegram, defina o **Parse Mode como HTML** nas configurações adicionais.
6. Ative o workflow e envie um alerta de teste em POST para o webhook. Confira a linha criada no Supabase e a mensagem no Telegram.

> [!WARNING]
> Nunca suba chaves de API, tokens ou senhas para o GitHub. Exporte o workflow sem credenciais e configure cada chave direto na sua instância do n8n.

## Projeto relacionado: Painel de Incidentes NOC

O **Painel de Incidentes NOC** é um projeto **separado** deste agente. O agente é o fluxo de automação no n8n que classifica e registra os incidentes; o painel é a página que visualiza os KPIs e a tabela dessa mesma base. Cada um tem o seu próprio repositório:

- **Este projeto — Agente de NOC:** [github.com/CaicoSantos/Agente-de-NOC](https://github.com/CaicoSantos/Agente-de-NOC)
- **Painel no ar:** [caicosantos.github.io/painel-noc-caico](https://caicosantos.github.io/painel-noc-caico/)
- **Repositório do painel:** [github.com/CaicoSantos/painel-noc-caico](https://github.com/CaicoSantos/painel-noc-caico)

## Desafios encontrados e aprendizados

- **Formatação no Telegram** — as tags `<b>` apareciam como texto na mensagem. A correção foi ativar o Parse Mode HTML no nó do Telegram.
- **Permissão no Supabase** — a gravação na tabela `incidentes` exigiu o mesmo ajuste feito no projeto de vagas: uso da Secret key e permissões liberadas na tabela.
- **Classificação consistente** — a IA precisa devolver sempre severidade, causa provável e próximo passo no mesmo formato, para o registro salvar completo no Supabase.

## Estrutura sugerida do repositório

```text
Agente-de-NOC/
├── README.md
├── images/
│   ├── workflow-aiops.png        # print do workflow AIOps no n8n
│   ├── telegram.png              # print da notificação no Telegram
│   └── tabela-incidentes.png     # print da tabela incidentes no Supabase
├── workflow/
│   └── agente-noc-aiops.json     # workflow do n8n exportado, sem credenciais
└── sql/
    └── create-table-incidentes.sql  # criação da tabela incidentes no Supabase
```

## Sobre o autor

Sou o **Caico Santos**, analista de redes focado em monitoramento e NOC, com Zabbix, Grafana e Linux. Estou em transição de carreira para IA e automação, aprendendo n8n, Supabase, SQL, Python e IA generativa aplicada — e este agente AIOps é um dos meus projetos de portfólio nessa jornada.

- GitHub: [CaicoSantos](https://github.com/CaicoSantos)
- LinkedIn: [linkedin.com/in/caíco-santos](https://linkedin.com/in/caíco-santos/)
