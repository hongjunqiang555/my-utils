# @hongjunqiang555/my-utils

A collection of practical TypeScript utility functions for everyday development.

## Install

```bash
npm install @hongjunqiang555/my-utils
```

## Usage

```ts
import { deepClone, debounce, randomId } from "@hongjunqiang555/my-utils";

// Deep clone objects
const copy = deepClone({ a: 1, b: { c: 2 } });

// Debounce function calls
const onResize = debounce(() => console.log("resized"), 300);

// Generate random ID
const id = randomId(12); // "aB3xK9mQwP2z"
```

## API

### `deepClone<T>(obj: T): T`

Creates a deep copy of an object, including nested objects, arrays, and Date instances.

### `debounce<T>(fn: T, delay: number): (...args: Parameters<T>) => void`

Returns a debounced version of the given function that delays invoking `fn` until `delay` milliseconds have elapsed since the last invocation.

### `randomId(length?: number): string`

Generates a random alphanumeric string. Default length is `8`.

## License

ISC
