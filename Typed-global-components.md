After [registering your global components](https://vuejs.org/guide/components/registration) you can register them in the `GlobalComponents` interface of `@vue/runtime-core` and configure your `tsconfig` to get type hints in your templates.

### Type declaration
Add a declaration file, eg. `globals.d.ts`:
```typescript
import { type GlobalComponents as A } from '@vue/runtime-core'
import Test from './src/Test.vue'

declare module '@vue/runtime-core' {
  export interface GlobalComponents extends A {
    Test: typeof Test
  }
}
```
### pnpm
If you're using `pnpm`, please add `@vue/runtime-core` as a dependency.
```bash
pnpm add @vue/runtime-core
```

### tsconfig
Add the following to your `tsconfig.json`:
```js
{
  // ...
  "vueCompilerOptions": {
    "strictTemplates": true,
    "lib": "@vue/runtime-core"
  }
  // ...
}
```