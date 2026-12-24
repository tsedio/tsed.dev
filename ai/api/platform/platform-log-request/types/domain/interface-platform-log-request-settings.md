---
title: PlatformLogRequestSettings from @tsed/platform-log-request
description: api documentation of PlatformLogRequestSettings from @tsed/platform-log-request
meta:
 - name: keywords
   description: api typescript node.js documentation PlatformLogRequestSettings interface
---
# PlatformLogRequestSettings - @tsed/platform-log-request

## Usage

```typescript
import { PlatformLogRequestSettings } from "@tsed/platform-log-request";
```

> See [/packages/platform/platform-log-request/src/domain/PlatformLogRequestSettings.ts](https://github.com/tsedio/tsed/blob/v8.53.5/packages/platform/platform-log-request/src/domain/PlatformLogRequestSettings.ts#L0-L0).

## Overview

```ts
interface PlatformLogRequestSettings {
    logRequest?: boolean;
    alterLog?: AlterLogCallback;
    redact?: RedactSetting;
    onLogResponse?: ($ctx: DIContext) => void;
}
```

<!-- Members -->

## logRequest

```ts
logRequest?: boolean;
```

Log all incoming requests. By default, true.

## alterLog

```ts
alterLog?: AlterLogCallback;
```

A function to alter the log object before it's logged.

## redact

```ts
redact?: RedactSetting;
```

Headers replaced by `"[REDACTED]"` by the default `alterLog`. By default: `authorization`, `proxy-authorization`,
`cookie`, `set-cookie` and `x-api-key`. Give a list, a function `(key, value, ctx) => value`, or `false` to log all headers.
Only used by `defaultAlterLog`: a custom `alterLog` must call `defaultAlterLog` or `redactHeaders` itself.

## onLogResponse:

```ts
onLogResponse?: ($ctx: DIContext) => void;
```

A function to log the server response.
