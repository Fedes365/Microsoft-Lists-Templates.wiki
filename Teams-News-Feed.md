# A Microsoft Teams news feed in your SharePoint homepage!

**NOTE:** this template is optimized for the "_One-third section layout_" of a SharePoint page as shown below:

<img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Templates/main/Microsoft%20Teams%20news%20feed/Sections-Layout.png" width="335.2px" height="312.8px">

![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Microsoft%20Teams%20news%20feed/Home-Demo-Resized.png)

## How to:
**1)** Create a new List from scratch and add the following columns:
| **COLUMN NAME** | **COLUMN TYPE** |
|:-----------------|-----------------|
| **Title**           | It's the default Title column                |
| **MESSAGE**       | Multiple lines of text                |
| **TIMEDETAILS**           | Date and time                |
| **USER**     | Person with NO groups and NO multiple choices                |
| **MESSAGEURL**            | Multiple lines of text                |
| **SUBJECT**        | Single line of text                |
| **IMPORTANT**   | Single line of text                |

**2)** Create a new List view and provide a custom name. For example: "News View"

**3)** Open the list settings (gear icon at the top right corner). Make sure that all the columns of the previous step are enabled with a checkmark. Then, go to the Views section and select the custom view that you've created in the previous step. Scroll down to the "Sort" section and apply the settings as shown in the image below:

![](https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Templates/main/Microsoft%20Teams%20news%20feed/Sort-settings.png)

**4)** What's your favourite style? 😀 Have a look at the gallery below and click to copy the corresponding JSON code:

| <p align="center">**PREVIEW**</p> | <p align="center">**JSON CODE LINK**</p> |
|:-----------------|-----------------|
| <p align="center"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Templates/main/Microsoft%20Teams%20news%20feed/MS-Style-Thumb.png" width="300px" height="244px"></p>| <p align="center">Click **[HERE](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Microsoft%20Teams%20news%20feed/NewsFeed%20-%20MSTeams%20style)**</p> |
| <p align="center"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Templates/main/Microsoft%20Teams%20news%20feed/Green-Style-Thumb.png" width="300px" height="244px"></p>| <p align="center">Click **[HERE](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Microsoft%20Teams%20news%20feed/NewsFeed%20-%20Green%20style)**</p> |
| <p align="center"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Templates/main/Microsoft%20Teams%20news%20feed/Blue-Style-Thumb.png" width="300px" height="244px"></p>| <p align="center">Click **[HERE](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Microsoft%20Teams%20news%20feed/NewsFeed%20-%20Blue%20style)**</p> |
| <p align="center"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Templates/main/Microsoft%20Teams%20news%20feed/Red-Style-Thumb.png" width="300px" height="244px"></p>| <p align="center">Click **[HERE](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Microsoft%20Teams%20news%20feed/NewsFeed%20-%20Red%20style)**</p> |
| <p align="center"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Templates/main/Microsoft%20Teams%20news%20feed/Purple-Style-Thumb.png" width="300px" height="244px"></p>| <p align="center">Click **[HERE](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Microsoft%20Teams%20news%20feed/NewsFeed%20-%20Purple%20style)**</p> |
| <p align="center"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Templates/main/Microsoft%20Teams%20news%20feed/Orange-Style-Thumb.png" width="300px" height="244px"></p>| <p align="center">Click **[HERE](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Microsoft%20Teams%20news%20feed/NewsFeed%20-%20Orange%20style)**</p> |
| <p align="center"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Templates/main/Microsoft%20Teams%20news%20feed/Yellow-Style-Thumb.png" width="300px" height="244px"></p>| <p align="center">Click **[HERE](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Microsoft%20Teams%20news%20feed/NewsFeed%20-%20Yellow%20style)**</p> |
| <p align="center"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Templates/main/Microsoft%20Teams%20news%20feed/SkyBlue-Style-Thumb.png" width="300px" height="244px"></p>| <p align="center">Click **[HERE](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Microsoft%20Teams%20news%20feed/NewsFeed%20-%20SkyBlue%20style)**</p> |
| <p align="center"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Templates/main/Microsoft%20Teams%20news%20feed/Nitro-Style-Thumb.png" width="300px" height="244px"></p>| <p align="center">LOL, do you really want to use<br> the Fluo/Nitro style?😆<br>Ok... Click **[HERE](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Microsoft%20Teams%20news%20feed/NewsFeed%20-%20Nitro%20style)**</p> </p> |

**5)** **List View Formatting**: Format your custom view by pasting the JSON code into the view formatting box (Advanced formatting mode)

<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Microsoft%20Teams%20news%20feed/Paste-JSON.png" width="441px" height="495px">

## Power Automate basic flow tutorial: when a new conversation is added in a Microsoft Teams Channel, create a new item in Microsoft Lists

This basic cloud flow tutorial is made up with **4 steps**:

**1) TRIGGER**: When a new channel message is added

<img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Templates/main/Microsoft%20Teams%20news%20feed/Trigger.png" width="793px" height="505px">

**2) ACTION**: Get message details

**3) ACTION**: Initialize variable. **⚠️ Read carefully ⚠️:** for unknown reasons, after getting a message details, the create item step was adding random new lines into the message box column of Microsoft Lists. To solve this problem, I used this workaround explained **[HERE](https://powerusers.microsoft.com/t5/Building-Flows/Replace-Newline-in-Flow-Expression/m-p/58873)**

**4) ACTION**: Create item

**Here is the complete Power Automate flow illustration** 👇

![](https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Templates/main/Microsoft%20Teams%20news%20feed/Flow-Complete.png)