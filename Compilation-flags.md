### SPRITER_CUSTOM_MAP
If you want to use a special feature to create charMap by code.

Example : 

`engine.getSpriter('uniqueId').addCustomCharacterMap('specialCharMapName', 'textToReplace', 'replaceBy', folderIdStart, folderLength);`

It will replace _textToReplace_ by _replaceBy_ in the folder _folderIdStart_. _FolderLength_ allows to replace in the next folders too.

This feature allows dynamic charMap so you don't need to set in Spriter Pro software.

### SPRITER_DEBUG

Add some traces to your app to help debug
