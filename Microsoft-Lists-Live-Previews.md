# filepreview
## What is it?

According to Microsoft Docs:

_Use the special elmType **filepreview** in conjunction with the src attribute set to **@thumbnail.<Size>** to view thumbnails for files in your document libary. If the thumbnail loads successfully, a small brand type icon is visible on the bottom left. If the thumbanil fails to load (or if the file type doesn't support thumbnails), a file type icon is shown instead._

`"elmType": "filepreview",
"attributes": {
  "src": "@thumbnail.medium"
 }`

Here is an example of filepreview in a document library:
