---
url: /api/core/types/utils/function-is-primitive-array.md
description: api documentation of isPrimitiveArray from @tsed/core
---

## Usage

```typescript
import { isPrimitiveArray } from "@tsed/core";
```

> See [/packages/core/src/utils/isPrimitive.ts](https://github.com/tsedio/tsed/blob/v8.50.5/packages/core/src/utils/isPrimitive.ts#L0-L0).

## Overview

```ts
function isPrimitiveArray(target: any): target is (string | number | boolean)[];
```

## Description

Checks if a value is an array holding only primitives (string, number, or boolean), without holes.

An empty array is accepted. Boxed values (`new String("a")`) and constructors are not primitives.
