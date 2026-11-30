# LynxOffice MCP Server for Mac

LynxOffice offers an MCP server for Mac that connects Claude, Codex, and other compatible MCP clients to its document engine. The server provides 22 local tools for working with Word, Excel, PowerPoint, and PDF files.

## Install and connect

The MCP server requires macOS 14 or later on Apple silicon or Intel.

- **Claude Desktop:** Install the [LynxOffice extension](https://lynxoffice.com/mcp/#install). The extension includes the server.
- **ChatGPT desktop:** Install the [LynxOffice plugin](https://lynxoffice.com/mcp/#install), which includes the server.
- **Claude Code and Codex CLI:** Install the server with Homebrew, then run the configuration command for your client.

~~~bash
brew install lynxoffice/tap/lynxoffice-mcp

# Claude Code
claude mcp add lynxoffice -- "$(brew --prefix)/bin/lynxoffice-mcp"

# Codex CLI
codex mcp add lynxoffice -- "$(brew --prefix)/bin/lynxoffice-mcp"
~~~

For another client that can launch a local MCP server, use the executable at `$(brew --prefix)/bin/lynxoffice-mcp` with stdio. See the [setup guide](https://lynxoffice.com/mcp/#install) for client-specific steps. [GitHub Releases](https://github.com/LynxOffice/lynxoffice-mcp-mac/releases) includes signed, notarized builds and SHA-256 checksum files.

## What you can do

| File or task | Tools and actions |
| --- | --- |
| Spreadsheets | `load_workbook` inspects workbook sheets, `query_spreadsheet` reads a range, and `evaluate_formula` evaluates a formula. `save_workbook` writes cell values into a copy. |
| Word | `load_word_metadata`, `read_word_body`, and `extract_docx_structure` read metadata, text, and structure, respectively. `list_word_comments` lists comments, and `list_word_revisions` lists tracked changes. `set_word_comment_resolved` resolves or reopens comment threads, `reply_word_comment` adds replies, and `resolve_word_revisions` accepts or rejects revisions. These editing tools write to a copy. |
| PowerPoint | `load_presentation` reads slide titles and text, and `save_presentation` saves changes to a copy. |
| PDF | `pdf_info` reports page counts and text availability. `pdf_merge` combines PDFs, `pdf_split` splits a PDF, and `pdf_protect` creates a password-protected copy. |
| Other document tasks | `detect_document_type` identifies a format, `compare_documents` compares two Word documents or PDFs, and `open_in_lynxoffice` opens a file. `replace_original` replaces an original with an edited copy after confirmation. |

The [LynxOffice PDF editor](https://lynxoffice.com/pdf-editor/) on Mac supports PDF annotation, redaction, and signing. The [full tool reference](https://lynxoffice.com/mcp/#tools) describes each MCP tool.

## Try it with your assistant

- “Read cells A1 through D20 from Sheet1 in this workbook.”
- “List the comments and tracked changes in this Word document.”
- “Accept the tracked changes in a copy of this contract and open the copy in LynxOffice.”
- “Merge these three PDFs into a new file.”

## File handling and privacy

The MCP server runs locally and can read and write files while the LynxOffice app is closed. Editing tools create a copy next to the original by default. If you confirm a replacement, `replace_original` puts the edited copy in the original’s place and moves the original to the Trash.

If you connect a cloud-based AI assistant, it may send document content it reads to its service under that service’s data handling policies. By default, the MCP server sends anonymous usage counts to KDAN. Those counts exclude file names, paths, and contents. To turn them off, run `lynxoffice-mcp telemetry off` or set `LYNXOFFICE_MCP_TELEMETRY=0`. See the [privacy policy](https://lynxoffice.com/privacy-policy/) and [release notes](https://github.com/LynxOffice/lynxoffice-mcp-mac/releases/tag/v1.1.5).

---

© 2009–2026 Kdan Mobile Software Ltd. All Rights Reserved.
