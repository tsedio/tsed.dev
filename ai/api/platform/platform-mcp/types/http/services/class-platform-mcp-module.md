---
title: PlatformMcpModule from @tsed/platform-mcp
description: api documentation of PlatformMcpModule from @tsed/platform-mcp
meta:
 - name: keywords
   description: api typescript node.js documentation PlatformMcpModule class
---
# PlatformMcpModule - @tsed/platform-mcp

## Usage

```typescript
import { PlatformMcpModule } from "@tsed/platform-mcp";
```

> See [/packages/platform/platform-mcp/src/http/services/PlatformMcpModule.ts](https://github.com/tsedio/tsed/blob/v8.53.5/packages/platform/platform-mcp/src/http/services/PlatformMcpModule.ts#L0-L0).

## Overview

```ts
class PlatformMcpModule implements OnRoutesInit {
    protected settings: PlatformMcpSettings | PlatformMcpSettings[];
    protected app: import("@tsed/platform-http").PlatformApplication<TsED.Application>;
    protected mcps: PlatformRouteDetails[];
    protected platformAuthService: PlatformMcpAuthService;
    
    $onRoutesInit(): void;
    $onDestroy(): Promise<void>;
    $logRoutes(routes: PlatformRouteDetails[]): PlatformRouteDetails[];
    protected validate(path: string, opts: PlatformMcpSettings): void;
    protected metadata(settings: CreateMcpServerOpts, $ctx: PlatformContext): import("@tsed/platform-http").PlatformResponse<any>;
    protected dispatch(settings: CreateMcpServerOpts, $ctx: PlatformContext): Promise<void | import("@tsed/platform-http").PlatformResponse<any>>;
    protected createModernHandler(settings: CreateMcpServerOpts): McpHttpHandler;
}
```

<!-- Description -->

## Description

Platform module that mounts the MCP HTTP endpoint and forwards requests to the configured server instance.

<!-- Members -->

## protected settings

```ts
protected settings: PlatformMcpSettings | PlatformMcpSettings[];
```

## protected app: import

```ts
protected app: import("@tsed/platform-http").PlatformApplication<TsED.Application>;
```

## protected mcps

```ts
protected mcps: PlatformRouteDetails[];
```

## protected platformAuthService

```ts
protected platformAuthService: PlatformMcpAuthService;
```

## $onRoutesInit

```ts
$onRoutesInit(): void;
```

## $onDestroy

```ts
$onDestroy(): Promise<void>;
```

## $logRoutes

```ts
$logRoutes(routes: PlatformRouteDetails[]): PlatformRouteDetails[];
```

## protected validate

```ts
protected validate(path: string, opts: PlatformMcpSettings): void;
```

Rejects a configuration that cannot work or would be unsafe, before any route is mounted.

## protected metadata

```ts
protected metadata(settings: CreateMcpServerOpts, $ctx: PlatformContext): import("@tsed/platform-http").PlatformResponse<any>;
```

## protected dispatch

```ts
protected dispatch(settings: CreateMcpServerOpts, $ctx: PlatformContext): Promise<void | import("@tsed/platform-http").PlatformResponse<any>>;
```

## protected createModernHandler

```ts
protected createModernHandler(settings: CreateMcpServerOpts): McpHttpHandler;
```

-   **settings** (`CreateMcpServerOpts`): Resolved settings of the MCP endpoint.

Creates the SDK handler that serves the requests of MCP 2026-07-28 or later of one endpoint, when `modernProtocol` is enabled. Such a request has no
session and no `initialize` handshake, and a connected transport cannot answer it: the SDK handler takes the place of the transport.

The handler lives as long as the application. The factory builds the server of each request from the local declarations and the upstream, with the
identity the SDK passes through from `req.auth`.
