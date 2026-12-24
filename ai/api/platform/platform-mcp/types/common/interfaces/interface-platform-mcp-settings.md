---
title: PlatformMcpSettings from @tsed/platform-mcp
description: api documentation of PlatformMcpSettings from @tsed/platform-mcp
meta:
 - name: keywords
   description: api typescript node.js documentation PlatformMcpSettings interface
---
# PlatformMcpSettings - @tsed/platform-mcp

## Usage

```typescript
import { PlatformMcpSettings } from "@tsed/platform-mcp";
```

> See [/packages/platform/platform-mcp/src/common/interfaces/PlatformMcpSettings.ts](https://github.com/tsedio/tsed/blob/v8.53.5/packages/platform/platform-mcp/src/common/interfaces/PlatformMcpSettings.ts#L0-L0).

## Overview

```ts
interface PlatformMcpSettings {
    path?: string;
    enabled?: boolean;
    name?: string;
    version?: string;
    title?: Implementation["title"];
    description?: Implementation["description"];
    websiteUrl?: Implementation["websiteUrl"];
    icons?: Implementation["icons"];
    tools?: TokenProvider[];
    resources?: TokenProvider[];
    prompts?: TokenProvider[];
    serverOptions?: ServerOptions;
    configureServer?: (server: McpServer) => void;
    transportOptions?: StreamableHTTPServerTransportOptions;
    modernProtocol?: boolean;
    upstream?: PlatformMcpUpstreamSettings;
    auth?: PlatformMcpAuthSettings | PlatformMcpPreAuthSettings;
    cors?: boolean | PlatformMcpCorsSettings;
}
```

<!-- Description -->

## Description

Configuration fragment accepted under `configuration.mcp` to wire the Platform MCP module.

<!-- Members -->

## path

```ts
path?: string;
```

Mount path for the MCP endpoint. Defaults to `/mcp`.

## enabled

```ts
enabled?: boolean;
```

Whether the HTTP endpoint should be enabled. Defaults to `true`.

## name

```ts
name?: string;
```

Optional name reported to MCP clients. Falls back to the Ts.ED app name.

## version

```ts
version?: string;
```

Optional version reported to MCP clients. Falls back to the Ts.ED app version.

## title

```ts
title?: Implementation["title"];
```

Optional human-readable server title exposed to MCP clients.

## description

```ts
description?: Implementation["description"];
```

Optional server description exposed to MCP clients.

## websiteUrl

```ts
websiteUrl?: Implementation["websiteUrl"];
```

Optional canonical website URL exposed to MCP clients.

## icons

```ts
icons?: Implementation["icons"];
```

Optional icon descriptors exposed to MCP clients.

## tools

```ts
tools?: TokenProvider[];
```

Optional tokens registered through configuration.

## resources

```ts
resources?: TokenProvider[];
```

## prompts

```ts
prompts?: TokenProvider[];
```

## serverOptions

```ts
serverOptions?: ServerOptions;
```

Optional low-level MCP server options forwarded to `new McpServer(serverInfo, options)`.

## configureServer:

```ts
configureServer?: (server: McpServer) => void;
```

Called with every new `McpServer`, after the configured tools, resources and prompts are registered and before the
server is connected to a transport. Use it for what needs the server instance, such as attaching an SDK extension.

The HTTP endpoint creates a server per request, so the callback runs on every request. It must be synchronous.

## transportOptions

```ts
transportOptions?: StreamableHTTPServerTransportOptions;
```

Optional transport options for the MCP server.

## modernProtocol

```ts
modernProtocol?: boolean;
```

Also serve MCP 2026-07-28 and later on the HTTP endpoint: a request whose `Mcp-Protocol-Version` header names
such a revision is answered by the SDK `createMcpHandler` instead of the transport. Defaults to `false`.

Only `enableJsonResponse: false`, `keepAliveMs` and `maxRequestBodySize` of `transportOptions` apply to these
requests. The SDK enforces `maxRequestBodySize` on a body it reads itself, not on one the platform has already
parsed: the limit of the platform body parser bounds that one. One SDK handler serves all these requests of an
endpoint, so its limit of open `subscriptions/listen` streams is shared by the callers.

The DNS rebinding protection options do not apply to these requests, so the application refuses to start when
`enableDnsRebindingProtection` is set together with `modernProtocol`. Validate the `Host` and `Origin` headers in
front of the endpoint instead, e.g. with `hostHeaderValidation` and `originValidation` of
`@modelcontextprotocol/node`.

## upstream

```ts
upstream?: PlatformMcpUpstreamSettings;
```

Third-party MCP server exposed through this endpoint (gateway mode).

## auth

```ts
auth?: PlatformMcpAuthSettings | PlatformMcpPreAuthSettings;
```

Protect the HTTP endpoint: with an OAuth authorization server (`issuer`, `resource`, ...), with a custom
check (`preAuth`), or with both.

## cors

```ts
cors?: boolean | PlatformMcpCorsSettings;
```

Let MCP clients running in a browser (e.g. the MCP Inspector) call the endpoint: answers the CORS preflight
and adds the CORS headers to every response of the endpoint, 401 challenges included, exposing the
`WWW-Authenticate`, `Mcp-Session-Id` and `Mcp-Protocol-Version` headers.

`true` allows any origin. Disabled by default, so an application keeps its own CORS middleware.
