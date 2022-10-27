<p align="center">
<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Custom%20Attachments/Custom-Attachments.png"  width="700">
</p>

<p align="center">
<a href="https://github.com/Fedes365/Microsoft-Lists-Templates/wiki"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Back-Button.svg" width="15%" height="15%">
</p>

Since SharePoint classic experience, attachments have always been under debate among experts and users: those who find them useless and a bad practice, those who actively use them... and those who "_it depends_". In any case, the (in)famous attachments icon was the only "Out Of The Box" available feature to communicate if one or more file were added to an item list or not.

<p align="center">
<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Custom%20Attachments/Attachments-OOTB.png" width="60%" height="60%">
</p>

A lot of things have changed since then. Microsoft Lists is increasingly packed with great new features and the new **split operator** makes possible to implement a better user experience, when it comes to use attachments in a list.

### Change the OOTB attachments icon
The easiest way to improve the OOTB icon visibility is to replace it with a new one. To make this work, we'll have to insert a custom JSON code into the formatting box of the attachments column. Since the attachments column is not listed among the other columns (such as _Modified_, _Created_ and so on) , here is a trick: in the list settings, click on any column name, for example "Modified" and on the address bar replace what's after **&Field=** with Attachments. See the sample image below 👇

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

Thanks to the new split operator of JSON custom formatting and a Power Automate flow, we can change the user interface and thus the corresponding user experience for attachments in Microsoft Lists. Here are the steps required, including the Power Automate flow:

Let's say that we have already an existent list with some items and attachments added to them.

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

**4) POWER AUTOMATE FLOW:**

