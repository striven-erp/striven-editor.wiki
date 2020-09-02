## Mentions

If you are looking for @mention support with the Striven Editor, we recommend using [tributejs](https://github.com/zurb/tribute).

### Example

```js
import { StrivenEditor } from '@striven-erp/striven-editor';
import Tribute from "tributejs";

// ...Initialize editor options
// ...Initialize tribute options

const editor = new StrivenEditor(document.getElementById('editor'), editorOptions);
const tribute = new Tribute(tributeOptions);

tribute.attach(editor.body);
```