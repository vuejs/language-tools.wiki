After [registering your global components](https://vuejs.org/guide/components/registration) you can register them in the `GlobalComponents` interface.

### Type declaration

Add a declaration file, eg. `components.d.ts`:

```ts
declare module 'vue' {
  export interface GlobalComponents {
    Test: typeof import('./src/Test.vue')['default'];
  }
}

export {};
```
