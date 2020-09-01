## Using the Binding

```js
import ko from 'knockout';
import { KoStrivenEditor } from '@striven-erp/striven-editor';

new KoStrivenEditor(ko);
```

```html
<div data-bind="striveneditor: editorConfig" />
```

## Using the Binding

```js

function ViewModel() {
     const self = this;

     // Passing options to the editor
     self.editorConfig = ko.observable({
          minimal: true,
          toolbarBottom: true,
          toolbarHide: true
     });

     // Accessing the editor API
     self.sendMessage = function() {
          self.editorConfig.api.getContent();
     }
}

```