After [registering your global components](https://vuejs.org/guide/components/registration) you can register them in the `GlobalComponents` interface.

### Type declaration
Add a declaration file, eg. `globals.d.ts`:
```typescript
import {default as Test} from './src/Test.vue'

export {}

declare module 'vue' {
  export interface GlobalComponents {
    Test: typeof Test
  }
}
```
