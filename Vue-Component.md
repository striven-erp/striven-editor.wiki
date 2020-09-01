```js
<template>
    <striven-editor ref="editor" :minimal="true" />
</template>

<script>
import { VueStrivenEditor as StrivenEditor } from '@striven-erp/striven-editor';

export default {
    components: { StrivenEditor },
    mounted () {
         const editor = this.$refs.editor.editor;
         
         console.log(editor.getContent());
    }
}
</script>
```