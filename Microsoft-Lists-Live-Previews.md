## What is Microsoft Lists File Preview?

According to Microsoft Docs:

_Use the special elmType **filepreview** in conjunction with the src attribute set to **@thumbnail.<Size>** to view thumbnails for files in your document libary. If the thumbnail loads successfully, a small brand type icon is visible on the bottom left. If the thumbanil fails to load (or if the file type doesn't support thumbnails), a file type icon is shown instead._

**_"elmType": "filepreview",_**
**_<br>_**
**_"attributes": {_**
**_<br>_**
**_"src": "@thumbnail.medium"_**
**_<br>_**
**_}_**

Here is are responsive example of filepreview in a document library with **@thumbnail.large** setup:

![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Live-Preview/FilePreview.gif)

## What if we use it in a list created with Microsoft Lists?

If **@thumbnail.<Size>** attribute value is replaced with a file/digital content link, then Microsoft Lists shows it as an iframe. Not all file and digital content are supported. Furthermore, it's important to use the correct links to make Microsoft Lists get and display a content inside an iframe. Here are some tested examples, with their respective link structure and visual result:

## Excel tables
1) Open your file in Excel Online
2) Click on File tab
3) Click on Share option (left pane)
4) Select Embed option
5) Copy the code provided in the embed box and paste it on Notepad (or any other app you use to take notes).
6) Copy just what's after the src="**copy what's inside here**" and paste it into the Microsoft Lists JSON. It should look like this:

**_"elmType": "filepreview",_**
**_<br>_**
**_"attributes": {_**
**_<br>_**
**_"src": "https://contoso.sharepoint.com/sites/sitename/_layouts/15/Doc.aspx?sourcedoc={7fe25400-f0ad-4b12-ae57-6298b40df62a}&action=embedview&wdAllowInteractivity=False&wdHideHeaders=True&wdInConfigurator=True"_**
**_<br>_**
**_}_**

Here is the visual result in a column with 600px width and 400px height:

<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Live-Preview/Excel.png" width="600px" height="530px">

