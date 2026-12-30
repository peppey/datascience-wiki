# Model Context Protocol (MCP)

## TL;DR

The Model Context Protocol (MCP) is an open protocol for connecting AI applications to external tools, data, and reusable prompts. It provides a common interface so that an application does not need to implement a different integration protocol for each service.

MCP does not itself make a language model autonomous, provide long-term memory, or grant access to data.

## Architecture

MCP separates the AI application from the services it connects to.

- **Host:** The AI application that manages the model, connections, user interaction, and consent.
- **Client:** A component of the host that communicates with a particular MCP server.
- **Server:** A local process or remote service that exposes a focused set of capabilities.

```text
AI application (host)
    ├── MCP client ── MCP server ── Project database
    └── MCP client ── MCP server ── Document service
```

The protocol uses JSON-RPC to exchange structured messages. Clients discover the server's available capabilities and exchange requests and responses according to the supported protocol version.

## Server Capabilities

| Capability | Purpose | Example |
|---|---|---|
| Tools | Invoke a function or perform an action | List a project's open tasks |
| Resources | Retrieve contextual data identified by a URI | Read a project specification |
| Prompts | Obtain reusable interaction templates | Prepare a structured code review |

A server does not need to expose all three types of capabilities. Tools can be read-only or have side effects, so their permissions must be considered separately.

## Example: Reading Project Tasks

An application may expose a read-only tool called `list_project_tasks`. The client discovers its input schema, and the host can make the tool available to the model. If the model requests a call, the host and server apply their authorization and validation policies.

An illustrative tool request is:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "list_project_tasks",
    "arguments": {
      "project_id": "demo-project"
    }
  }
}
```

The server returns the authorized task data, which the host may include in the model's context. The example is a protocol message, not a complete MCP connection or a runnable client.

## MCP vs. Function Calling

Function calling allows a model to request that its host execute a function. MCP standardizes how applications discover and communicate with tool and context providers.

An application can use function calling without MCP. It may also connect to several MCP servers and expose their tools to the model through function calling. The MCP server is not itself the agent or the language model.

## Transports and Deployment

- **Standard input/output (stdio):** A host communicates with a local process, commonly on the same machine.
- **Streamable HTTP:** A client connects to a service over HTTP, which can run on a different computer.

A local MCP server may be useful for accessing local files or databases. A remote server can support multiple clients and centralized services. A local connection is not automatically private if the host later sends retrieved data to an external model.

## Security and Permissions

MCP standardizes communication, not trust. The ability to discover a tool does not imply authorization to use it.

- Grant narrowly scoped access to the data and operations that are required.
- Enforce permissions and validate parameters on the server side.
- Treat returned data and descriptions as untrusted input.
- Require explicit user consent for consequential write operations.
- Protect credentials and avoid exposing sensitive data in logs or model context.
- Use appropriate authentication, encrypted transport, and authorization for remote services.

A project-management MCP server, for example, can expose task reading without exposing repository modification. The user's rights and project boundaries should be enforced by trusted application code, not solely by instructions given to the model.

## Further Reading

- [Official MCP architecture documentation](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)
- [MCP tools specification](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [MCP authorization specification](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)
