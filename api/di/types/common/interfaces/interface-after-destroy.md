---
url: /api/di/types/common/interfaces/interface-after-destroy.md
description: api documentation of AfterDestroy from @tsed/di
---

## Usage

```typescript
import { AfterDestroy } from "@tsed/di";
```

> See [/packages/di/src/common/interfaces/AfterDestroy.ts](https://github.com/tsedio/tsed/blob/v8.54.2/packages/di/src/common/interfaces/AfterDestroy.ts#L0-L0).

## Overview

```ts
interface AfterDestroy {
    $afterDestroy(): Promise<any> | void;
}
```

## Description

Lifecycle hook interface for cleanup logic that must wait for the `$onDestroy` hooks.

Implement this interface to release a resource that other providers can still use in their own `$onDestroy` hook.
The `$afterDestroy` method is called automatically during application shutdown, once the `$onDestroy` hook of every
singleton provider has settled. A listener added with `$on()` or `$once()` is not always waited for.
It is not called on request-scoped providers.

### Usage

```typescript
import {Injectable, AfterDestroy} from "@tsed/di";

@Injectable()
class MyConnection implements AfterDestroy {
  async $afterDestroy() {
    // The other providers no longer need the connection
    await this.disconnect();
  }
}
```

## $afterDestroy

```ts
$afterDestroy(): Promise<any> | void;
```
