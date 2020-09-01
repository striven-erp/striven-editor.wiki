## Install Package

```sh
$ npm install @striven-erp/striven-editor
```

## Initialize Editor

```js
import { StrivenEditor } from 'striven-editor';

const editor = new StrivenEditor(editorEl);
```

## Passing Options to the Editor

```js
import StrivenEditor from 'striven-editor';

const editor = new StrivenEditor(editorEl, { toolbarHide: true, toolbarBottom: true });