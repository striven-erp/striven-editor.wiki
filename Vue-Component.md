## Using the Component

```js
<template>
    <striven-editor ref="editor" :minimal="true" />
</template>

<script>
import { VueStrivenEditor as StrivenEditor } from '@striven-erp/striven-editor';

export default {
    components: { StrivenEditor }
}
</script>
```

## Using Vue Component Methods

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

## Custom Toolbar Button with Vue

```js
<template>
    <striven-editor :custom-toolbar-button="customButton" />
    <button ref="customButton">Send</button>
</template>

<script>
export default {
    data () {
        return {
            customButton: () => this.$refs.customButton
        }
    }
}
</script>
```