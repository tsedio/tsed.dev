---
url: /api/core/types/utils/http/const-default-redacted-headers.md
description: api documentation of DEFAULT_REDACTED_HEADERS from @tsed/core
---

## Usage

```typescript
import { DEFAULT_REDACTED_HEADERS } from "@tsed/core";
```

> See [/packages/core/src/utils/http/redactHeaders.ts](https://github.com/tsedio/tsed/blob/v8.53.1/packages/core/src/utils/http/redactHeaders.ts#L0-L0).

## Overview

```ts
const DEFAULT_REDACTED_HEADERS: readonly string[];
```

## Description

Header names replaced by `"[REDACTED]"` when no redact setting is given:
`authorization`, `proxy-authorization`, `cookie`, `set-cookie` and `x-api-key`.
