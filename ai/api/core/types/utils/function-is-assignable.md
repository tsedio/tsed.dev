---
title: isAssignable from @tsed/core
description: api documentation of isAssignable from @tsed/core
meta:
 - name: keywords
   description: api typescript node.js documentation isAssignable function
---
# isAssignable - @tsed/core

## Usage

```typescript
import { isAssignable } from "@tsed/core";
```

> See [/packages/core/src/utils/isAssignable.ts](https://github.com/tsedio/tsed/blob/v8.54.2/packages/core/src/utils/isAssignable.ts#L0-L0).

## Overview

```ts
function isAssignable(obj: any, key: string): boolean;
```

<!-- Description -->

## Description

Checks whether a key coming from external data can be set on an object without shadowing one of its inherited members.

An own key, a key unknown to the prototype chain and an inherited accessor with a setter are assignable. An inherited
method, getter without setter, prototype value or member of `Object.prototype` is not.

It does not check that an own property is writable.
