---
title: DEFAULT_REDACTED_HEADERS from @tsed/core
description: api documentation of DEFAULT_REDACTED_HEADERS from @tsed/core
meta:
 - name: keywords
   description: api typescript node.js documentation DEFAULT_REDACTED_HEADERS const
---
# DEFAULT_REDACTED_HEADERS - @tsed/core

## Usage

```typescript
import { DEFAULT_REDACTED_HEADERS } from "@tsed/core";
```

> See [/packages/core/src/utils/http/redactHeaders.ts](https://github.com/tsedio/tsed/blob/v8.53.1/packages/core/src/utils/http/redactHeaders.ts#L0-L0).

## Overview

```ts
const DEFAULT_REDACTED_HEADERS: readonly string[];
```

<!-- Description -->

## Description

Header names replaced by `"[REDACTED]"` when no redact setting is given:
`authorization`, `proxy-authorization`, `cookie`, `set-cookie` and `x-api-key`.
