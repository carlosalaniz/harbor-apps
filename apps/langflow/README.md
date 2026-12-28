# Langflow

Langflow is a drawing board for AI. You connect blocks (a question, a model, a search in your documents) and get a chatbot or an automatic job that other programs can call.

## First start

1. Press **New Flow** and choose a template.
2. Give the model block a key for an AI service, or choose Ollama (see below).
3. Open the **Playground** and try it.

## Local models

Install the **Ollama** app first and let Langflow link to it at install (*Talks privately to*; optional). Langflow
then knows Ollama's address (`http://ollama-link:11434`, in `OLLAMA_BASE_URL`): choose Ollama as the provider in a
Language Model or Embedding Model component and pick one of the models you downloaded in Ollama. In the older
Ollama component, type that address as the Ollama API URL. Langflow's SSRF protection stays on; only the
`ollama-link` host is allowed (`LANGFLOW_SSRF_ALLOWED_HOSTS`).

## Good to know

- **There is no login, and flows can run Python code.** Whoever opens it can use your keys. Keep Harbor's password on, and do not give it a public address without one.

## What is kept

- `app`: Your flows, uploaded files and settings.
- `db`: The list of flows, keys and chats.

Harbor keeps this when you update the app, and when you remove it unless you choose **Delete everything**. It never deletes a folder of your own.

## Links

- Website: https://www.langflow.org/
- Source code: https://github.com/langflow-ai/langflow
- Help: https://github.com/langflow-ai/langflow/issues

## Pictures

- The icon is the same picture as `langflow.png` in [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0).
- Names and logos belong to their owners. This package is not made or endorsed by the project.
