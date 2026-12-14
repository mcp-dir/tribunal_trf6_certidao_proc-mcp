# Instalação detalhada

Tribunal TRF6: Certidão Judicial Cível, Criminal e Eleitoral é um servidor MCP remoto. Aponte seu cliente pra `https://api.mcp.ai/p_tribunal_trf6_certidao_proc`. Snippets rápidos: [INSTALL.md](../INSTALL.md).

| Cliente | URL | Auth |
|---|---|---|
| Claude Desktop | `https://api.mcp.ai/p_tribunal_trf6_certidao_proc` | OAuth 2.1 ou agent-auth |
| Cursor | `https://api.mcp.ai/p_tribunal_trf6_certidao_proc` | OAuth 2.1 ou agent-auth |
| VS Code (Copilot) | `https://api.mcp.ai/p_tribunal_trf6_certidao_proc` | OAuth 2.1 ou agent-auth |

A config JSON é a mesma em todos: só a URL, sem headers.

## Desinstalar

Remova o bloco `mcpServers.tribunal_trf6_certidao_proc` (ou `servers.tribunal_trf6_certidao_proc` no VS Code) do config do cliente e reinicie.
