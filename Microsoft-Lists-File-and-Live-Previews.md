## What is Microsoft Lists File Preview?

According to [Microsoft Docs](https://docs.microsoft.com/en-us/sharepoint/dev/declarative-customization/formatting-syntax-reference#filepreview):

_Use the special elmType **filepreview** in conjunction with the src attribute set to **@thumbnail.< Size >** to view thumbnails for files in your document library. If the thumbnail loads successfully, a small brand type icon is visible on the bottom left. If the thumbanil fails to load (or if the file type doesn't support thumbnails), a file type icon is shown instead. Generally speaking, filepreview has the following JSON structure:_

**_"elmType": "filepreview",_**
**_<br>_**
**_"attributes": {_**
**_<br>_**
**_"src": "@thumbnail.medium"_**
**_<br>_**
**_}_**

Here is a responsive example of filepreview in a document library with **@thumbnail.large** setup:

![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Live-Preview/FilePreview.gif)
<br>
<br>

## What if we use it in a list created with Microsoft Lists?

If **@thumbnail.< Size >** attribute value is replaced with a file/digital content link, Microsoft Lists will display it as an **iframe**. Not all files and digital contents are supported. Furthermore, as illustrated below, it's important to use a specific link to make Microsoft Lists get and display a content inside an iframe. In this tutorial you'll find some examples I tested, with their respective link structure and visual result. Please, bear in mind this is an **experimental** usage of Microsoft Lists, given that it's not documented in Microsoft Docs yet.

The following examples are based on JSON column formatting. You can test them with a _ready to use_ JSON code available [here](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Live-Preview/JSON-Column-Preview).

**⚠️Important**: all files must be stored in a SharePoint team/communication site document library (NO OneDrive for Business).
<br>
<br>

## Excel tables
1) Open your file in Excel Online
2) In the address bar of your browser, replace the **action** URL parameter with **embedview** as shown below
3) Copy the link from the address bar and paste it into your Microsoft Lists JSON
4) If you want to get rid of the table header, just add this parameter at the end of your link: **&wdHideHeaders=True**

![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Live-Preview/Excel-Link.png)

Here is the visual result in a 600px width and 400px height column:
<br>
<br>

<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Live-Preview/Excel.png" width="600px" height="530px">
<br>
<br>

***

## Word documents
1) Open your file in Word Online
2) In the address bar of your browser, replace the **action** URL parameter with **embedview** as shown below
3) Copy the link from the address bar and paste it into your Microsoft Lists JSON

![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Live-Preview/Word-Link.png)

Here is the visual result in a 600px width and 400px height column:
<br>
<br>

<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Live-Preview/Word.png" width="600px" height="530px">
<br>
<br>

***

## PowerPoint presentations
1) Open your file in PowerPoint Online
2) In the address bar of your browser, replace the **action** URL parameter with **interactivepreview** as shown below
3) Copy the link from the address bar and paste it into your Microsoft Lists JSON

![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Live-Preview/PowerPoint-Link.png)

Here is the visual result in a 600px width and 400px height column:
<br>
<br>

<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Live-Preview/PowerPoint.png" width="600px" height="530px">
<br>
<br>

***

## Visio diagrams
1) Open your file in Visio Online
2) In the address bar of your browser, replace the **action** URL parameter with **embedview** as shown below
3) Copy the link from the address bar and paste it into your Microsoft Lists JSON

![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Live-Preview/Visio-Link.png)

Here is the visual result in a 600px width and 400px height column:
<br>
<br>

<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Live-Preview/Visio.png" width="600px" height="530px">
<br>
<br>

***

## PDF documents
When it comes to PDFs, I found out two different ways to display them: you can use the direct link or the Office viewer link.

###  Direct link method
In this case, you can get the SharePoint file path by opening the information pane, as explained [here](https://support.microsoft.com/en-us/office/file-activity-in-a-document-library-6105ecda-1dd0-4f6f-9542-102bf5c0ffe0). Once you copied the file path, you can paste it into your Microsoft Lists JSON.

Here is the visual result in a 600px width and 400px height column:
<br>
<br>

<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Live-Preview/PDF-Direct.png" width="600px" height="530px">
<br>
<br>

### Office link method
Alternatively, you can use the Office link viewer by copying the URL from address bar and pasting it into your Microsoft Lists JSON.

Here is the visual result in a 600px width and 400px height column:
<br>
<br>

<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Live-Preview/PDF-Office.png" width="600px" height="530px">
<br>
<br>

***

### YouTube videos
You can embed a YouTube video too!<br>
We have to make a little change to a YouTube link:

**From** https://www.youtube.com/watch?v=eUa7AOX0_EQ **---> to** https://www.youtube.com/embed/eUa7AOX0_EQ

Paste it into your Microsoft Lists JSON. Here is the visual result in a column with 600px width and 400px height:
<br>
<br>

<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Live-Preview/YouTube.png" width="600px" height="530px">
<br>
<br>

***

### Bing maps and Google maps
To display an interactive map iframe, get the embedding link provided by Bing Maps or Google Maps and paste it into your Microsoft Lists JSON.

Here is the visual result in a 600px width and 400px height column:
<br>
<br>

![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Live-Preview/Map.gif)
<br>
<br>

## ... other examples will be added soon. Stay tuned.