---
title: RedactSetting from @tsed/platform-log-request
description: api documentation of RedactSetting from @tsed/platform-log-request
meta:
 - name: keywords
   description: api typescript node.js documentation RedactSetting type
---
# RedactSetting - @tsed/platform-log-request

## Usage

```typescript
import { RedactSetting } from "@tsed/platform/platform-log-request/src/domain/PlatformLogRequestSettings";
```

> See [/packages/platform/platform-log-request/src/domain/PlatformLogRequestSettings.ts](https://github.com/tsedio/tsed/blob/v8.53.1/packages/platform/platform-log-request/src/domain/PlatformLogRequestSettings.ts#L0-L0).

## Overview

```ts
type RedactSetting = RedactHeadersSetting<DIContext>;
```

<!-- Description -->

## Description

Headers to redact in the request logs: a list of header names (case-insensitive), a function
`(key, value, ctx) => value` that returns the value to log, or `false` to log the headers as is.
