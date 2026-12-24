---
title: classOf from @tsed/core
description: api documentation of classOf from @tsed/core
meta:
 - name: keywords
   description: api typescript node.js documentation classOf function
---
# classOf - @tsed/core

## Usage

```typescript
import { classOf } from "@tsed/core";
```

> See [/packages/core/src/utils/classOf.ts](https://github.com/tsedio/tsed/blob/v8.53.5/packages/core/src/utils/classOf.ts#L0-L0).

## Overview

```ts
function classOf(target: any): any;
```

-   **target** (`any`): Instance or constructor.

<!-- Description -->

## Description

Returns the constructor of a target. If `target` is already a class
(constructor function), it is returned as is; if it is an instance,
its constructor is returned.

It reads the own `prototype` and `constructor` keys of `target`, so do not use it on objects that come
from external data (a request body, parsed JSON): use `typeOf` instead.

```ts
class A {}
classOf(A) === A; // true
classOf(new A()) === A; // true
```
