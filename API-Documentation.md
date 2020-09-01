## Editor Options

|Option|Type|Default|Description|
|:-:|:-:|:-:|:-:|
|toolbarHide|```Boolean```|```false```|Enable the toolbar slide animation|
|toolbarBottom|```Boolean```|```false```|Render the toolbar beneath the editor|
|minimal|```Boolean```|```false```|Display minimal editor options|
|metaUrl|```String```|```null```|An endpoint to make a ```POST``` request for a urls metadata. <br /> See [Fetching Metadata](#meta-data-post-request)|
|extensions|```Array``` of ```String```|```[ ".doc", ".docx", ".xls", ".xlsx", ".ppt", ".pptx", ".pdf",".tif", ".jpeg", ".jpg", ".gif", ".bmp", ".txt", ".csv", ".png", ".msg", ".wav", ".mp3", ".mp4", ".zip", ".rtf", ".eps", ".ai", ".psd", ".avi", ".mov", ".wmv", ".cfg", ".wss", ".vsd", ".vsdx", ".tsd", ".lic" ]```|An array of file extensions allowed for upload|
|uploadOnPaste|```Boolean```|```false```|Enable uploading images on paste.|
|fileUpload|```Boolean```|```true```|Enable the ability to upload files with editor|
|onInvalidFile|```Function```|```null```|Handler function to pass when an attached file is invalid|
|onValidFile|```Function```|```null```|Handler function to pass when a file is successfully attached to the editor|
|toolbarOptionFillColor|```String```|```#333```|Fill color for the toolbar option SVGs|
|placeholder|```String```|```null```|Default text to display when the editor is empty|
|sanitizePaste|```Boolean```|```false```|*Clean* pasted content of any HTML styles|
|sanitizePaste|```Boolean```|```false```|*Clean* pasted content of any HTML styles|
|imageUrl|```String```|```null```|An endpoint to make a ```POST``` request for writing encoded images to the server. <br /> See [Referencing Encoded Images](#writing-encoded-images-to-a-server)|
|toolbarTemplate|```DOM Node```|```null```|A custom HTML DOM Node option can be passed to append to the toolbar|
|activeOptionColor|```String```|```#ddd```|Fill color for the toolbar action to change to when active.|
|onEnter(```e```)|```Function```|```null```|Handler function that fires when the the enter key is pressed|

## Editor Methods

|Method|Return Type|Description|
|:-:|:-:|:-:|
|getFiles|```Array``` of ```File```|Returns an Array of Files attached to the editor|
|getContent|```String```|Returns an HTML String of the editor's contents|
|setContent(```String```)|None|Set the editor ```innerHTML``` content by passing an HTML string|
|clearContent|None|Clear the editor of its current contents|
|clearFiles|None|Clear the files currently attached to the editor|
|getRange|```Range```|Get the current [Range](https://developer.mozilla.org/en-US/docs/Web/API/Range) of the window at index ```0```|
|setRange(```Range```)|None|Clears the current range of the ```window``` and sets it to the range option that is passed. If no option is passed, then the current editor instance of the range is used.|
|attachFile(```File```)|None|Attaches given file to the editor|
|openLinkMenu|None|Opens the ```insertLink``` menu|
|closeLinkMenu|None|Closes the ```insertLink``` menu|
|openImageMenu|None|Opens the ```insertImage``` menu|
|closeImageMenu|None|Closes the ```insertImage``` menu|
|overflow|None|Manually update the editor to handle overflow content <br /> ```overflowX``` ```overflowY```|
|getMeta(```String```)|```Promise```|Returns a promise containing data from ```POST``` request to ```metaURl``` using the passed url as ```targetUrl``` <br /> ```const { url, title, image, description } = res```|
|getImage(```String```)|```Promise```|Returns a promise containing data from ```POST``` request to ```imageUrl``` and passes ```imageEncoding``` in the body <br /> ```const { imageRef } = res```|
|toolbarSlideUp|None|Manually trigger the toolbar open animation|
|toolbarSlideDown|None|Manually trigger the toolbar close animation|
|getActiveOptions|```Array``` of ```String```|Returns an array of currently active toolbar options|
|getTextContent|```String```|Returns the text content of the editor with no HTML|
|toolbarState|None|Updates the toolbars state based on the options passed in by ```toolbarOptions```|
|executeCommand(```String```)|```None```|Executes an document command from the [toolbar options list](#list-of-toolbar-options)|
|linkMenuSlideIn|None|Manually open the link menu with animation.|
|imageMenuSlideIn|None|Manually open image menu with animation.|
|pruneScripts|```HTML Node```|Return element with all ```<script>``` tags removed|
|pruneStyles|```HTML Node```|Return element with all ```<style>``` tags removed|
|pruneInlineStyles|```HTML Node```|Return element with all inline styles with ```position``` on child nodes removed|