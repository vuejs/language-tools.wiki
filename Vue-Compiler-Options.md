This option can be configured globally in the `vueCompilerOptions` field of the `tsconfig.json` file or locally using a special comment syntax at the root of an SFC. Example:

```json [tsconfig.json]
{
  "vueCompilerOptions": {
    "fallthroughAttributes": true,
    "strictTemplates": true
  }
}
```

```vue [app.vue]
<!-- @fallthroughAttributes true -->
<!-- @strictTemplates true -->

<script setup lang="ts">
...
</script>
```