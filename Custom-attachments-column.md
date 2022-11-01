<p align="center">
<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Custom%20Attachments/Custom-Attachments.png"  width="700">
</p>

<p align="center">
<a href="https://github.com/Fedes365/Microsoft-Lists-Templates/wiki"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Back-Button.svg" width="15%" height="15%">
</p>

### THE ATTACHMENTS ICON: AN OLD STORY
Since SharePoint classic experience, attachments have always been under debate among experts and users: those who find them useless and a bad practice, those who actively use them... and those who **"_it depends_"**. In any case, even though some custom solutions allowed to partially overcome the existing limitations – as suggested [here](https://sharepoint.stackexchange.com/questions/301096/conditional-formatting-if-list-item-has-attachment) and [here](https://sharepoint.stackexchange.com/questions/287575/clickable-href-with-the-attachments) – the (in)famous attachments column and its icon were basically the "**O**ut **O**f **T**he **B**ox" available feature to communicate if one or more files were added to an item list or not.

<p align="center">
<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Custom%20Attachments/Attachments-OOTB.png" width="60%" height="60%">
</p>

A lot of things have changed since then. Microsoft Lists is increasingly packed with great new features and the new **split operator** makes possible to implement a better user experience, when it comes to use attachments in a list.

### Change the OOTB attachments icon
Since the attachments column is [now supported](https://learn.microsoft.com/en-us/sharepoint/dev/declarative-customization/column-formatting#supported-column-types) by JSON formatting, the easiest way to improve the OOTB icon visibility is to **replace it** with a new and better one. To make this work, we'll have to insert a custom JSON code into the formatting box of the attachments column. Because the attachments column is not listed among the other columns (such as _Modified_, _Created_ and so on), here is a trick: in the list settings, click on any column name, for example "_Modified_" and on the address bar replace what's after **`&Field=`** with **`Attachments`**. See the sample image below 👇

![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Custom%20Attachments/Modified-Column.png)

This workaround will allow us to open the OOTB Attachments column settings to paste a custom JSON code **[available HERE](https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Templates/main/Custom%20Attachments/New-Attachments-Icon.json)** into its column formatting box:

<p align="center">
<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Custom%20Attachments/Attachments-Column-Formatting.png" width="80%" height="80%">
</p>

After applying the custom JSON code, the OOTB Attachments column should have a new icon displayed (if one or more attachments are added to an item):

<p align="center">
<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Custom%20Attachments/New-Attachments-Icon.png" width="60%" height="60%">
</p>


***

### Create a new custom Attachments column

Thanks to the new split operator of JSON custom formatting and a Power Automate flow, we can change the user interface and thus the corresponding user experience for attachments in Microsoft Lists. Here are the steps required, including the Power Automate flow. Let's say that we have already an existent list with some items and attachments added to them:

**1) COLUMN CREATION:** Go to your list and create a new multiple lines of text column and name it **LIST_ATTACHMENTS**

**2) COLUMN FORMATTING:** Click the column name -> Column settings -> Format this column -> Switch to advanced mode. Copy the JSON code provided [here](https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Templates/main/Custom%20Attachments/Custom-Formatting-Column.json) and paste it into the column formatting box as shown in the image below:
<br>
<br>
<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Custom%20Attachments/Column-Formatting.png" width="50%" height="50%">
<br>
<br>
**3) LIST NAME REPLACEMENT:** go to line number **74** of the JSON code and replace the dummy text with your real list name, as shown in the image below:

![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Custom%20Attachments/Replace-List-Name.png)

**⚠️ Warning:** the real list name is the one you can find in your browser address bar! Therefore, if you have created a list named "Contoso Products", then you have to copy the coded name in the address bar, that is "Contoso%20Products":

![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Custom%20Attachments/List-URL.png)

### POWER AUTOMATE FLOW
This additional tutorial will help you create a flow to get the attachments when added to a record. This process **is mandatory**, given that it writes into the custom attachment column previously created and the custom JSON code translates it to clickable labels.

### HOW IT WORKS
A Power Automate flow uses a service account (or a personal account not meant for actual use of this solution) to check if one or more attachments are added to an item. This flow is triggered every time a new item is created or modified by other users.

Here is an overview of the Power Automate flow:
<br>

![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Custom%20Attachments/Attachments-Flow-Desc.png)

### HOW TO AVOID INFINITE LOOPS
At this point you may have noticed something weird: if a Power Automate account updates an item with all its attachments labels, then the trigger will run again, given that the item has been modified. This behaviour would lead to an infinite loop, where this flow would run again... again... and again just because the service account is doing what we setup!

How to prevent this unwanted behaviour?

As explained in a tutorial made by [Reza Dorrani](https://www.youtube.com/watch?v=oKN4_5o2NUA), you have to setup a trigger condition. In my example, the trigger condition checks if the item has been modified by a service account used to run the flow. If yes, the trigger condition will automatically stop the flow, then avoiding infinite loops.
<br>
<br>
<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Custom%20Attachments/Trigger-Condition.png" width="60%" height="60%">
<br>
<br>
### <<HEY, WAIT A MINUTE... WHAT'S THE SPLIT OPERATOR AND HOW DOES IT WORK?>>
💡 You can find out more about the split operator in a [detailed article](https://michelcarlo.com/2022/09/10/two-approaches-to-replace-all-occurrences-of-a-value-in-a-string-using-sharepoint-list-formatting-replaceall-split-join/) written by [**Michel Mendes**](https://www.linkedin.com/in/michelcarlo) and an [amazing implementation](https://github.com/pnp/List-Formatting/tree/master/column-samples/number-zero-to-ten-rating) shared by [**Tetsuya Kawahara**](https://www.linkedin.com/in/tetsuya-kawahara-730498180).

***

<p align="center">
<a href="https://github.com/Fedes365/Microsoft-Lists-Templates/wiki"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Back-Button.svg" width="15%" height="15%"></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/Fedes365/Microsoft-Lists-Templates/wiki/Ford-or-Toyota%3F-A-Dependent-drop-down-men%C3%B9-with-Microsoft-Lists#-use-case-example-description"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Top-Button.svg" width="15%" height="15%"></a>
</p>
<br>
<br>
