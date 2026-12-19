---
url: /api/core/types/utils/http/type-redact-headers-setting.md
description: api documentation of RedactHeadersSetting from @tsed/core
---

## Usage

```typescript
import { RedactHeadersSetting } from "@tsed/core/src/utils/http/redactHeaders";
```

> See [/packages/core/src/utils/http/redactHeaders.ts](https://github.com/tsedio/tsed/blob/v8.53.1/packages/core/src/utils/http/redactHeaders.ts#L0-L0).

## Overview

```ts
type RedactHeadersSetting<Ctx = unknown> = false | string | readonly string[] | ((key: string, value: unknown, ctx: Ctx) => unknown);
```

## Description

Header redaction setting: a header name or a list of header names (case-insensitive), a function that returns
the value to keep for each header, or `false` to keep all headers as is.
