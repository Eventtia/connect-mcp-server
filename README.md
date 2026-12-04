<p align="center">
  <img src="./logo.svg" alt="Eventtia logo" width="96" height="96">
</p>

<h1 align="center">Eventtia MCP Server</h1>

<p align="center">
  <strong>Manage events, attendees, registrations, agendas, check-ins and payments on Eventtia from any AI assistant.</strong>
</p>

<p align="center">
  <a href="https://www.eventtia.com/mcp-server/">Documentation</a> ·
  <a href="https://registry.modelcontextprotocol.io/v0.1/servers?search=com.eventtia">MCP Registry</a> ·
  <a href="https://www.eventtia.com">Website</a> ·
  <a href="mailto:info@eventtia.com">Support</a>
</p>

<p align="center">
  <a href="https://glama.ai/mcp/connectors/com.eventtia/connect"><img src="https://glama.ai/mcp/connectors/com.eventtia/connect/badges/score.svg" alt="Eventtia MCP connector on Glama"></a>
  <a href="https://launchmcp.co/mcp/servers/eventtia-tech/eventtia-mcp-server?utm_source=badge&utm_medium=referral" target="_blank" rel="nofollow noopener noreferrer"><img src="https://launchmcp.co/featured-badge.png?v=1" alt="Featured on Launch MCP" width="200" height="52" /></a>
  <a href="https://hookmcp.com"><img src="https://hookmcp.com/badge.svg" alt="Listed on HookMCP" width="168" height="28"></a>
  <a href="https://mcpexplorer.com/listings/dc70b429-3b1c-4192-a0ad-a016a8a1a2f3"><img src="https://mcpexplorer.com/badge/listing/dc70b429-3b1c-4192-a0ad-a016a8a1a2f3.svg" alt="Listed on MCP Explorer" height="20" /></a>
</p>

---

## Overview

The Eventtia MCP Server is Eventtia's official remote [Model Context Protocol](https://modelcontextprotocol.io) server. It connects Claude, ChatGPT, Microsoft Copilot, Gemini, Cursor, VS Code or any other MCP client to your Eventtia account. Your assistant can then create events and sessions, register and confirm attendees, build attendee types and registration forms, manage speakers, workshops and check-in points, record payments, and answer questions about your event data in plain language.

It exposes **51 tools** (26 read, 22 write, 3 delete) built on top of the Eventtia REST API. They work with the same data model and the same permissions as the rest of the platform. The server is included in every Eventtia plan at no extra cost.

> **This repository contains documentation only.** The Eventtia MCP Server is a hosted service operated by Eventtia, so there is nothing to install or run. This repo has no source code. It holds the README, the registry metadata (`server.json`) and the logo.

## Endpoint

| | |
|---|---|
| **URL** | `https://connect-mcp.eventtia.com/mcp` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.1 (authorization code with PKCE, dynamic client registration) |
| **Registry name** | [`com.eventtia/connect`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.eventtia) |

## Authentication

- The server uses **OAuth 2.1** with **PKCE (S256)** and **dynamic client registration**. MCP clients that support remote OAuth servers register and sign in automatically.
- Users sign in with **their own Eventtia account**. The assistant gets a token tied to that account. It never receives the password and never uses a shared master key.
- **Every action respects your Eventtia permissions.** The assistant can only do what your Eventtia role already allows. To give an assistant narrower access, connect it with an Eventtia user that has a more limited role.
- To revoke access, remove the connector from your assistant.

OAuth metadata is published at `https://connect-mcp.eventtia.com/.well-known/oauth-protected-resource/mcp` and `https://connect-mcp.eventtia.com/.well-known/oauth-authorization-server`.

## Setup

After connecting, try asking: *"List my upcoming Eventtia events."*

### Claude (claude.ai and Claude Desktop)

Eventtia is listed in Claude's connectors directory:

1. Open **Settings → Connectors**.
2. Search the connectors library for **Eventtia**, click **Connect**, then sign in with your Eventtia account.

You can also add it as a custom connector. Go to **Settings → Connectors → Add custom connector** and enter:

```
https://connect-mcp.eventtia.com/mcp
```

### Claude Code

```bash
claude mcp add --transport http eventtia https://connect-mcp.eventtia.com/mcp
```

### ChatGPT

Eventtia is published as an official plugin in ChatGPT's plugin directory:

1. Open **Plugins** in ChatGPT and search for **Eventtia** ([direct link](https://chatgpt.com/plugins/plugin_asdk_app_6a7a3b763a608191b5fc15790f21ede0)).
2. Click **Install plugin**, then **Connect**, and sign in with your Eventtia account.

Plugin availability depends on your ChatGPT plan and region.

### Cursor

Install from [cursor.directory/plugins/eventtia](https://cursor.directory/plugins/eventtia) with **Add to Cursor**, or add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "eventtia": {
      "type": "http",
      "url": "https://connect-mcp.eventtia.com/mcp"
    }
  }
}
```

### VS Code (GitHub Copilot)

Add this to `.vscode/mcp.json` in your workspace (or run **MCP: Add Server** and choose HTTP):

```json
{
  "servers": {
    "eventtia": {
      "type": "http",
      "url": "https://connect-mcp.eventtia.com/mcp"
    }
  }
}
```

### Any other MCP client

Point any client that supports remote Streamable HTTP servers with OAuth at the endpoint. For example:

```json
{
  "mcpServers": {
    "eventtia": {
      "url": "https://connect-mcp.eventtia.com/mcp"
    }
  }
}
```

Sign in with your Eventtia account when the client asks.

## Tools

51 tools in 8 categories. **R** = read, **W** = write, **D** = delete.

### Events (8)

| Tool | Description | Type |
|---|---|---|
| `createEvent` | Create event | W |
| `updateEvent` | Update event | W |
| `listEvents` | List events | R |
| `getEvent` | Get event details | R |
| `getEventSummary` | Event summary | R |
| `getEventModules` | Enabled modules | R |
| `listEventCustomFields` | Event custom fields | R |
| `searchCities` | City search | R |

### Attendees and registration (8)

| Tool | Description | Type |
|---|---|---|
| `createAttendee` | Register attendee | W |
| `updateAttendee` | Update attendee | W |
| `getAttendee` | Get attendee | R |
| `listAttendees` | List attendees | R |
| `confirmAttendee` | Confirm attendee | W |
| `rejectAttendee` | Reject attendee | W |
| `resendAttendeeEmail` | Resend registration email | W |
| `getAttendeeEventCheckin` | Check-in status | R |

### Attendee types and forms (9)

| Tool | Description | Type |
|---|---|---|
| `createAttendeeType` | Create attendee type | W |
| `updateAttendeeType` | Update attendee type | W |
| `listAttendeeTypes` | List attendee types | R |
| `getAttendeeType` | Get attendee type | R |
| `createAttendeeTypeCustomField` | Create custom field | W |
| `updateAttendeeTypeCustomField` | Update custom field | W |
| `listAttendeeTypeCustomFields` | List custom fields | R |
| `getAttendeeTypeFormSchema` | Get form schema | R |
| `listAttendeeTypeGroupLimits` | Group registration limits | R |

### Agenda and sessions (7)

| Tool | Description | Type |
|---|---|---|
| `createSession` | Create session | W |
| `updateSession` | Update session | W |
| `getSession` | Get session | R |
| `destroySession` | Delete session | D |
| `listSessions` | List sessions | R |
| `enrollAttendeeInSession` | Enroll attendee | W |
| `unenrollAttendeeFromSession` | Unenroll attendee | W |

### Workshops (6)

| Tool | Description | Type |
|---|---|---|
| `createWorkshop` | Create workshop | W |
| `updateWorkshop` | Update workshop | W |
| `listWorkshops` | List workshops | R |
| `getWorkshop` | Get workshop | R |
| `getWorkshopStats` | Attendance statistics | R |
| `listAttendeeWorkshopCheckins` | Workshop check-ins | R |

### Speakers (4)

| Tool | Description | Type |
|---|---|---|
| `createSpeaker` | Create speaker | W |
| `updateSpeaker` | Update speaker | W |
| `listSpeakers` | List speakers | R |
| `getSpeaker` | Get speaker | R |

### Check-in and access control (6)

| Tool | Description | Type |
|---|---|---|
| `createCheckpoint` | Create checkpoint | W |
| `updateCheckpoint` | Update checkpoint | W |
| `deleteCheckpoint` | Delete checkpoint | D |
| `listCheckpoints` | List checkpoints | R |
| `getCheckpoint` | Get checkpoint | R |
| `listAttendeeCheckpointCheckins` | List checkpoint check-ins | R |

### Payments (3)

| Tool | Description | Type |
|---|---|---|
| `createPayment` | Create payment | W |
| `listPayments` | List payments | R |
| `deletePayment` | Delete payment | D |

For anything outside the MCP server's scope, see the [Eventtia REST API](https://docs-connect-api-v3.eventtia.com/).

## Example prompts

- "Create a one-day conference in Lisbon on June 3 with a 300-person capacity."
- "Show me every attendee who registered but has not been confirmed yet."
- "Create a student attendee type with a reduced ticket and a school name field."
- "How many people have checked in at the main entrance so far today?"
- "Compare registration numbers across our last five events."

## Security and privacy

- **Your permissions apply.** Every tool call runs as the signed-in user and is checked against that user's Eventtia role.
- **No stored copy of your data.** The MCP server is stateless. It turns each named tool call into an Eventtia API request and caches nothing between calls.
- **Auditable.** Every write is recorded in your Eventtia history and attributed to your account.
- **No model training.** Eventtia does not train AI models on your prompts or event data. Your AI assistant provider has its own data policy.
- **Revocable.** Remove the connector from your assistant and its access ends.

To report a security issue, email [info@eventtia.com](mailto:info@eventtia.com). See also Eventtia's [Privacy Policy](https://www.eventtia.com/privacy-policy/), [Security & Compliance](https://www.eventtia.com/security-compliance/) and the [status page](https://status.eventtia.com).

## Registry

The server is published in the official MCP Registry as **`com.eventtia/connect`**:
<https://registry.modelcontextprotocol.io/v0.1/servers?search=com.eventtia>

The [`server.json`](./server.json) in this repository is a copy of the published registry entry.

## Links

- Documentation and setup guide: <https://www.eventtia.com/mcp-server/>
- Website: <https://www.eventtia.com>
- REST API reference: <https://docs-connect-api-v3.eventtia.com/>
- Help Center: <https://help.eventtia.com/knowledge>
- Status: <https://status.eventtia.com>

## Support

Questions, onboarding help or issues: **[info@eventtia.com](mailto:info@eventtia.com)**

## License

The documentation in this repository is released under the [MIT License](./LICENSE). The Eventtia MCP Server itself is a hosted service provided under Eventtia's terms of service.
