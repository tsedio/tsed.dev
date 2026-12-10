---
title: mayBeThenable from @tsed/core
description: api documentation of mayBeThenable from @tsed/core
meta:
 - name: keywords
   description: api typescript node.js documentation mayBeThenable function
---
# mayBeThenable - @tsed/core

## Usage

```typescript
import { mayBeThenable } from "@tsed/core";
```

> See [/packages/core/src/utils/mayBeThenable.ts](https://github.com/tsedio/tsed/blob/v8.50.5/packages/core/src/utils/mayBeThenable.ts#L0-L0).

## Overview

```ts
function mayBeThenable(value: any): value is object;
```

<!-- Description -->

## Description

Checks if `await` could adopt a value: any object or function, `null` excepted.

A `then` method may come from an accessor, a subclass or a Proxy that does not report it, so only `await` itself can
tell, reading `then` once. Use it to skip the microtask ticks of an `await` on a primitive. A `then` added to
`Number.prototype` or `String.prototype` is not supported.

Unlike {@link isPromise}, it does not read `then`, and it accepts an object with a `subscribe()` method.
