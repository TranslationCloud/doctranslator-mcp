<p align="center">
  <img src="assets/logo.png" alt="DocTranslator" width="300">
</p>

# DocTranslator MCP server

Translate whole documents from your AI app. Add a PDF, Word, Excel or PowerPoint file and get back a translated file with the original layout, tables and formatting kept. 108 languages.

Nothing is priced, charged or sold in the chat. A translation runs only when your DocTranslator plan covers the whole document. Otherwise you continue in your [DocTranslator dashboard](https://dashboard.doctranslator.com).

This is a hosted (remote) MCP server. There is nothing to install or run. This repository holds the connection guide and the registry listing; the server itself runs at:

```
https://mcp.doctranslator.com/mcp
```

- Transport: streamable HTTP
- Sign-in: OAuth 2.1 with your DocTranslator account (PKCE, dynamic client registration)
- Registry name: `com.doctranslator/mcp`
- Product page: https://doctranslator.com/mcp

## Connect

You need a DocTranslator account. The first time your app uses the server, a browser window opens: sign in and approve the permissions. Your password is never shared with the app.

To disconnect an app later, open **Connected apps** on https://dashboard.doctranslator.com/mcp or https://dashboard.doctranslator.com/profile.

**Claude Code**

```bash
claude mcp add --transport http doctranslator https://mcp.doctranslator.com/mcp
```

**Claude Desktop and Claude.ai**

Settings → Connectors → Add custom connector, then paste `https://mcp.doctranslator.com/mcp`.

**VS Code (GitHub Copilot)**

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "doctranslator": {
      "type": "http",
      "url": "https://mcp.doctranslator.com/mcp"
    }
  }
}
```

**Cursor**

Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "doctranslator": {
      "url": "https://mcp.doctranslator.com/mcp"
    }
  }
}
```

**OpenAI Codex**

```bash
codex mcp add doctranslator --url https://mcp.doctranslator.com/mcp
codex mcp login doctranslator
```

**ChatGPT, Cline, Windsurf and other clients**

Add a remote MCP server of type HTTP with the address `https://mcp.doctranslator.com/mcp`. The client needs to support MCP sign-in (OAuth).

## Tools

| Tool | What it does | Permission |
|---|---|---|
| `get_account` | Shows your plan and the pages left this month. | `billing:read` |
| `list_languages` | Lists the languages and their codes. | none |
| `list_documents` | Lists your documents, newest first. | `orders:read` |
| `get_document` | Shows one document and how far its translation is. | `orders:read` |
| `check_document` | Says whether your plan covers the whole document. | `quotes:read` |
| `add_document` | Adds a file, with the language it is in and the language you want. | `documents:upload` |
| `get_upload` | Says whether the file from an upload page has arrived. | `documents:upload` |
| `preview_document` | Shows a translated preview of the first page, before you translate. Up to 5 documents a day. | `quotes:read` |
| `translate_document` | Starts the translation, only when your plan covers it. | `orders:create` |
| `get_download_link` | Gives a link to the translated file. It works for 15 minutes and 5 opens. | `orders:download` |

If an app you connected earlier still shows other tool names, refresh its tool list or disconnect it and connect again.

### Typical flow

1. `add_document` with the file and the two languages. This does not start the translation.
2. `check_document`. It says whether your plan covers the document, and if not, why.
3. `translate_document`.
4. `get_document` until the state is `finished`.
5. `get_download_link` to get the translated file.

## Adding a file

There are three ways:

1. **Attach it in the chat** (ChatGPT).
2. **Give a link.** A public https link that downloads the file without signing in. Google Drive, Google Docs and Dropbox share links work.
3. **Use the upload page.** The assistant gives you a one-time page. Open it in your browser and drop the file there. The link works for 30 minutes and takes one file.

## Files and limits

- Formats: PDF, Word (DOC, DOCX), Excel (XLS, XLSX, XLSM), PowerPoint (PPT, PPTX), CSV, TXT, HTML, JSON, EPUB, IDML, and PNG or JPG pictures.
- Up to 1 GB per file.
- The MCP connection itself costs nothing. Translations use your DocTranslator plan. See https://doctranslator.com/pricing.

## Support

support@doctranslator.com

## Licence

The documents and examples in this repository are released under the MIT licence. The DocTranslator service is covered by its own terms at https://doctranslator.com.
