# Tus Derechos: open legal agents for people in Mexico (first version, 2026)

Tus Derechos was a WhatsApp assistant that answered everyday legal questions from people in Mexico, in plain Spanish, using public Mexican law. This repository publishes the two n8n workflows that ran the first public version in 2026, based on Mexico City law.

The project never reached sustained use, and it is not running anymore. It is published here as a reference for the open rebuild proposed in the Mozilla Fellowship 2027 application.

## What is inside

| File | What it does |
|---|---|
| `workflows/civil-agent-whatsapp-router.json` | The first version (42 nodes). Receives WhatsApp messages, removes duplicates, registers the user, checks the free-question quota, classifies the question by area of law, builds the prompt with recent history, answers with Claude and saves the conversation. It can also generate a written document for paid users. |
| `workflows/civil-agent-core.json` | The improved core (27 nodes). Same WhatsApp flow, rebuilt on Postgres: one AI agent with conversation memory per phone number, a legal knowledge base in pgvector exposed as a search tool, atomic quotas and case notes. |

Areas covered by the classifier and the knowledge base: labor, traffic, consumer, debts, tenancy and civil matters, platform work, migration, family and criminal (criminal questions are only informed and referred to a person).

## How it works

1. Meta sends the WhatsApp message to an n8n webhook.
2. The flow ignores repeated deliveries and media it cannot read.
3. New users get a welcome message; existing users are checked against their quota.
4. The question is classified by area of law and, when needed, the agent asks which Mexican state the person is in, because local law varies.
5. The agent answers with the articles that apply, what to do now, what not to sign, and when the case needs a lawyer.
6. The answer goes back through the WhatsApp Cloud API and the exchange is saved.

## What was removed before publishing

Access tokens, phone number IDs, spreadsheet IDs, webhook paths, payment links, email addresses and credential references were removed or replaced with placeholders such as `{{ $env.WHATSAPP_TOKEN }}` and `YOUR_GOOGLE_SHEET_ID`. No user data is included.

## Running it

You need your own n8n instance, a WhatsApp Cloud API app, an Anthropic API key, and Postgres with pgvector for the core workflow. Import a JSON file in n8n, create the credentials, set the environment variables and replace the placeholders.

## Known limits

- In this version the agent presents itself as a legal agent, but the prompts do not force an explicit "I am an AI" statement in every conversation. Mandatory AI disclosure is a requirement of the open rebuild.
- Answers were never systematically reviewed by lawyers. One known failure was a wrong answer about withdrawing retirement savings. Lawyer-reviewed evaluation is part of the rebuild.
- The knowledge base covered Mexico City law only.

## License

Released under the MIT License. Nothing here is legal advice.
