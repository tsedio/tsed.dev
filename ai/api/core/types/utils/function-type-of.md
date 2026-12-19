---
title: typeOf from @tsed/core
description: api documentation of typeOf from @tsed/core
meta:
 - name: keywords
   description: api typescript node.js documentation typeOf function
---
# typeOf - @tsed/core

## Usage

```typescript
import { typeOf } from "@tsed/core";
```

> See [/packages/core/src/utils/typeOf.ts](https://github.com/tsedio/tsed/blob/v8.53.1/packages/core/src/utils/typeOf.ts#L0-L0).

## Overview

```ts
function typeOf(value: any): any;
```

-   **value** (`any`): Any value except `null` and `undefined`.

<!-- Description -->

## Description

Returns the class of a value, read from its prototype chain. Unlike `classOf`, the own `constructor` and
`prototype` keys of an object are ignored, so a plain object holding them (user data) gives `Object`.
A class is returned as is, a function without prototype gives `Function`, an object without prototype
gives `Object` and a primitive gives its wrapper class (`String`, `Number`...).
