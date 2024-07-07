After [registering your global components](https://vuejs.org/guide/components/registration) you can register them in the `GlobalComponents` interface of `@vue/runtime-core` and configure your `tsconfig` to get type hints in your templates.

### Type declaration
Add a declaration file, eg. `globals.d.ts`:
```typescript
import Test from './src/Test.vue'

export {}

declare module 'vue' {
  export interface GlobalComponents {
    Test: typeof Test
  }
}
```
