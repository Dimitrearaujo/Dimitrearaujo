# Dimitre Araújo

[English](#english) · [Português](#português)

## English

AI Engineer and founder of [CD Tech](https://cdtech-site.pages.dev), in Fortaleza, Brazil. I build products that use LLMs, and most of my work is on what keeps them reliable in production: cost, privacy, evaluation and knowing when not to call the model.

### How I work

- I use an LLM only where it beats a rule. Everything else is deterministic, typed and testable.
- An expensive mistake is never executed on its own. The automation prepares, and a person approves.
- Prompts are code. When the prompt changes, the evals run against the same prompt used in production.

### Products

The code for these is private, so here is what each one does and how it is built.

**[Nara](https://sejanara.com.br)** is a customer management system for stores, with WhatsApp and Instagram in the same place. It is currently in pilot.

- Claude drafts the message from facts in the database. The store owner reads it, edits it and sends it.
- When a store imports a spreadsheet, the model sees only column titles and formats, never customer data.
- Questions about sales are answered by rules and SQL, with no model involved, because a sales number can't be made up.
- Every model call has a timeout, a cost cap and a log entry. Evals against the real model run in CI.
- Each store's data is isolated with RLS in Postgres, and the project has more than 1,300 automated tests.
- Built with TypeScript, React and Supabase (Postgres and Edge Functions on Deno).

**[Aran](https://play.google.com/store/apps/details?id=br.com.cdtech.aran)** is an Android app for a shop's stock, sales and store credit. It is live on Google Play in Brazil, with a free plan.

- In the top plan, Claude drafts the message the shop sends to its customer.
- Built with React Native, Expo and Supabase.

**[Zelo](https://sejazelo.com)** is a desktop app for teams that support customers on WhatsApp.

- It keeps a local database and has license keys and signed automatic updates.
- Built with Tauri, Svelte, Node and SQLite.

### Open code

| Repository | What it does |
|---|---|
| [mcp-server-python](https://github.com/Dimitrearaujo/mcp-server-python) | MCP server with three tools: knowledge base search, business context and summarization |
| [langchain-agent-processos](https://github.com/Dimitrearaujo/langchain-agent-processos) | ReAct agent with four custom tools that looks for bottlenecks in a business process |
| [rag-python-documentos](https://github.com/Dimitrearaujo/rag-python-documentos) | RAG with no framework: PDF ingestion, embeddings, vector search in SQLite and answers from Claude |
| [claude-ops-agent](https://github.com/Dimitrearaujo/claude-ops-agent) | Reads a task list, finds what is overdue and sends a summary to Slack or email |
| [shopify-automation-hub](https://github.com/Dimitrearaujo/shopify-automation-hub) | Receives Shopify webhooks with HMAC verification and forwards them to Notion, Slack and Klaviyo |
| [n8n-processamento-nf](https://github.com/Dimitrearaujo/n8n-processamento-nf) | n8n workflow that turns invoices received by email into spreadsheet rows |

### Background

I come from 17 years in IT support and infrastructure, keeping other people's systems running. That is where I got the habit of asking how something breaks before asking whether it works.

### Contact

[Website](https://cdtech-site.pages.dev) · [LinkedIn](https://www.linkedin.com/in/dimitrearaujo/) · [WhatsApp](https://wa.me/5585989321168) · dimitrearaujo@gmail.com

---

## Português

Engenheiro de IA e fundador da [CD Tech](https://cdtech-site.pages.dev), em Fortaleza. Construo produtos que usam LLM, e a maior parte do meu trabalho está no que faz eles aguentarem produção: custo, privacidade, avaliação e saber quando não chamar o modelo.

### Como eu trabalho

- LLM só onde ele ganha da regra. O resto é determinístico, tipado e testável.
- O erro caro nunca é executado sozinho. A automação prepara, e quem aprova é gente.
- Prompt é código. Mudou o prompt, rodam os evals com o mesmo prompt de produção.

### Produtos

O código deles é privado, então aqui vai o que cada um faz e como foi construído.

**[Nara](https://sejanara.com.br)** é um sistema de clientes pra loja, com o WhatsApp e o Instagram no mesmo lugar. Está em piloto.

- O Claude escreve o rascunho da mensagem com os fatos do banco. A dona da loja lê, ajusta e manda.
- Na importação de planilha, o modelo só vê o título e o formato de cada coluna, nunca o dado das clientes.
- Pergunta sobre venda é respondida por regra e SQL, sem modelo, porque número de venda não pode sair inventado.
- Toda chamada ao modelo tem timeout, teto de custo e registro. Os evals com o modelo real rodam no CI.
- Os dados de cada loja são isolados por RLS no Postgres, e o projeto tem mais de 1.300 testes automáticos.
- Feito com TypeScript, React e Supabase (Postgres e Edge Functions em Deno).

**[Aran](https://play.google.com/store/apps/details?id=br.com.cdtech.aran)** é um aplicativo Android de estoque, vendas e fiado da loja. Está na Google Play, com plano grátis.

- No plano Completo, o Claude escreve o rascunho da mensagem que a loja manda pra cliente.
- Feito com React Native, Expo e Supabase.

**[Zelo](https://sejazelo.com)** é um programa de computador pra equipe que atende pelo WhatsApp.

- Guarda os dados num banco local e tem licença por chave e atualização automática assinada.
- Feito com Tauri, Svelte, Node e SQLite.

### Código aberto

| Repositório | O que faz |
|---|---|
| [mcp-server-python](https://github.com/Dimitrearaujo/mcp-server-python) | Servidor MCP com três ferramentas: busca em base de conhecimento, contexto do negócio e resumo |
| [langchain-agent-processos](https://github.com/Dimitrearaujo/langchain-agent-processos) | Agente ReAct com quatro ferramentas próprias que procura gargalo em processo de empresa |
| [rag-python-documentos](https://github.com/Dimitrearaujo/rag-python-documentos) | RAG sem framework: leitura de PDF, embeddings, busca vetorial em SQLite e resposta pelo Claude |
| [claude-ops-agent](https://github.com/Dimitrearaujo/claude-ops-agent) | Lê uma lista de tarefas, acha o que está atrasado e manda um resumo no Slack ou por e-mail |
| [shopify-automation-hub](https://github.com/Dimitrearaujo/shopify-automation-hub) | Recebe webhooks da Shopify com verificação HMAC e repassa pra Notion, Slack e Klaviyo |
| [n8n-processamento-nf](https://github.com/Dimitrearaujo/n8n-processamento-nf) | Fluxo no n8n que transforma nota fiscal recebida por e-mail em linha de planilha |

### De onde eu venho

Venho de 17 anos em suporte e infraestrutura de TI, mantendo sistema dos outros de pé. É de lá que vem a mania de perguntar como uma coisa quebra antes de perguntar se ela funciona.

### Contato

[Site](https://cdtech-site.pages.dev) · [LinkedIn](https://www.linkedin.com/in/dimitrearaujo/) · [WhatsApp](https://wa.me/5585989321168) · dimitrearaujo@gmail.com
