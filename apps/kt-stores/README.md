# KT Stores

KT Stores keeps separate, growing knowledge stores of your documents that any AI agent can discover and search through
MCP. Keep one store for software development, one for a diet, one for home maintenance. Each store has a description
and tags, so an agent picks the right one without searching everything.

- **Stores are folders of your files.** The files are the source of truth, and the search index can always be rebuilt
  from them.
- **Drop in files or whole folders.** Markdown, text, HTML, Word, EPUB books, Safari web archives and PDFs are indexed
  in the background. Anything else is kept and waits until KT Stores can read it.
- **Documents are read by their structure.** PDFs keep their headings, paragraphs and tables, and search follows each
  document's sections. Scanned or garbled PDF pages can be read with OCR, which is off until you turn it on in
  Settings (Mistral OCR through OpenRouter, about $2 per 1,000 pages; Settings shows how many pages are waiting).
- **Images become searchable text.** A model you choose writes what each image shows, such as a table for a price list or
  a description for a photo. An image waits for you on the **Reviews** page when a price or another number could not be
  read, or its text looks wrong, while indexing continues. Off until you turn it on in Settings, which shows roughly
  what an image costs. When a store has too many to check, let its images pass: search still says nobody has checked
  them.
- **Chats are searchable too.** Apps and agents can add messages from any platform, and you can search them by
  conversation, sender and date.
- **Follow the progress** across every store in Activity. Indexing continues with the page closed, and after a restart.
  **Clear queue** stops indexing the files one store has waiting; they stay in the store and can be indexed later.
- **Descriptions and tags are written for you.** A store that already has them gets a suggestion to review, and never
  an automatic change.
- **View your files in the browser:** PDFs, Markdown, Word previews, and the exact text agents read.
- **Search one store, or ask all of them** and see which stores the LLM picks and why.
- **Chat with any OpenRouter model** about your stores. It uses the same tools agents get, so you can compare how well
  models find answers, with each answer's tool calls, time and cost.
- **Deleted items stay in the Trash for 30 days,** including ones deleted by agents. Chat messages
  are the exception: they are deleted for good.

## Getting started

1. Open KT Stores with the password Harbor shows after install.
2. In **Settings**, add an [OpenRouter](https://openrouter.ai/keys) API key.
3. Make a store and drop your documents in.

The text of your files is sent to OpenRouter for embedding and classification, and scanned PDF pages to Mistral OCR
when OCR is on. With reading images on, images go to the model you choose. By default your content goes only to
providers that do not collect it. Files whose names suggest secrets are skipped unless you choose **Index anyway**.

## Connect an agent

There are two MCP tokens: **full access** can do everything you can, and **read-only** can list, search and read. Both
are in KT Stores' **Settings**, under **Connect an agent**, where you can show, copy or regenerate either one, and copy a
ready-made config. Add this to any MCP client, using this app's MCP address from Harbor:

```json
{
  "mcpServers": {
    "kt-stores": {
      "type": "http",
      "url": "https://<this app's MCP address>/mcp",
      "headers": { "Authorization": "Bearer <your token>" }
    }
  }
}
```

## Source code

KT Stores is made by the maintainer of Harbor. Its source code is not public yet.

## Pictures

- The icon is the project's own.
