---
title: redactHeaders from @tsed/core
description: api documentation of redactHeaders from @tsed/core
meta:
 - name: keywords
   description: api typescript node.js documentation redactHeaders function
---
# redactHeaders - @tsed/core

## Usage

```typescript
import { redactHeaders } from "@tsed/core";
```

> See [/packages/core/src/utils/http/redactHeaders.ts](https://github.com/tsedio/tsed/blob/v8.53.1/packages/core/src/utils/http/redactHeaders.ts#L0-L0).

## Overview

```ts
function redactHeaders<Headers extends Record<string, unknown> | undefined, Ctx = unknown>(headers: Headers, redact: RedactHeadersSetting<Ctx>, ctx?: Ctx): Headers;
```

-   **headers** (`Headers`): The headers to redact.

-   **redact** (`RedactHeadersSetting<Ctx>`): The redaction setting.

-   **ctx** (`Ctx`): Optional. A context given to the `redact` function.

<!-- Description -->

## Description

Return the headers with the values matched by `redact` replaced by `"[REDACTED]"` (or by the value
returned by the `redact` function).

The input is never changed: a copy is made only when a value is replaced, otherwise the same object is returned.
`false` returns the headers as is and `[]` redacts nothing. Any other invalid value, or a list holding a value
that is not a string, falls back to {@link DEFAULT_REDACTED_HEADERS}.
The lookup set of a list is cached by list identity: do not mutate a list after using it.
