---
title: isPrimitiveArray from @tsed/core
description: api documentation of isPrimitiveArray from @tsed/core
meta:
 - name: keywords
   description: api typescript node.js documentation isPrimitiveArray function
---
# isPrimitiveArray - @tsed/core

## Usage

```typescript
import { isPrimitiveArray } from "@tsed/core";
```

> See [/packages/core/src/utils/isPrimitive.ts](https://github.com/tsedio/tsed/blob/v8.50.5/packages/core/src/utils/isPrimitive.ts#L0-L0).

## Overview

```ts
function isPrimitiveArray(target: any): target is (string | number | boolean)[];
```

<!-- Description -->

## Description

Checks if a value is an array holding only primitives (string, number, or boolean), without holes.

An empty array is accepted. Boxed values (`new String("a")`) and constructors are not primitives.
