<p align="center">
<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Dependent-DropDown/Dependent%20Drop-Down.png"  width="700">
</p>

<p align="center">
<a href="https://github.com/Fedes365/Microsoft-Lists-Templates/wiki"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Back-Button.svg" width="15%" height="15%">
</p>

When it comes to tracking data, sooner or later users may need to **display dynamically** the available options in a drop-down menù, depending if one or more conditions are met or not somewhere else. This mechanism is supported for instance by Microsoft Excel as explained <a href="https://www.youtube.com/watch?v=vh2jdOQ5VLs">here</a> and <a href="https://www.youtube.com/watch?v=7mo4COng7Sg">here</a>.<br>
Now it's Microsoft Lists turn and thanks to some **JSON formatting features** we can track data and use a drop-down menù conditionally, based on previous choices.

Here is a basic step-by-step tutorial to create our first **dependent drop-down menù**.

## 📑 Use case example description

Let's say that we want to track data of a car fleet in our organization. To make it simple, let's say that our organization manages some car models coming only from two brands: **Ford** and **Toyota**. For each item created in Microsoft Lists, we want to select one of these two **car brand** from a drop-down menù and select a corresponding **car model** from another drop-down menù. The available car models options must be shown in just **one drop-down menù**, according to the brand we have previously selected.

## 🚀 How to
**1) LIST CREATION:** Let's create a new list from scratch with the following columns, including their **exact names**:

| **COLUMN NAME** | **COLUMN TYPE** |
|:-----------------|-----------------|
| **Title** | It's the default single line of text column. You can make it not mandatory through the advanced list settings, since it's not necessary for this tutorial. |
| **CAR_USER** | People column. You can setup single or multiple choice. |
| **CAR_BRAND** | Single choice column. Since there are only 2 options, a radio button style is recommended. Setup the following options: **Ford** and **Toyota** |
| **FORD_CAR_MODEL** | Single choice column. Suggested options for this example are: **Mondeo** - **Orion** - **Taurus** - **Escort** - **Evos** |
| **TOYOTA_CAR_MODEL** | Single choice column. Suggested options for this example are: **Yaris** - **Prius** - **Avensis** - **Corolla** - **Supra** |
| **CAR_MODEL** | Calculated column. Make sure that you create it after `FORD_CAR_MODEL` and `TOYOTA_CAR_MODEL`. This is a very important column because it's supposed to read the Ford or Toyota card models choices in a reliable way. What's the formula we should add for this calculated column? Keep scrolling below **before saving** 👇 |

<br>

**2) Formula for CAR_MODEL calculated column** - 
When you create a calculated column, add the following formula:

`=IF([CAR_BRAND]="Ford",FORD_CAR_MODEL,IF([CAR_BRAND]="Toyota",TOYOTA_CAR_MODEL,IF([CAR_BRAND]="","")))`

⚠️**Warning:** the **IF** function name depends on **your site language**. In case of English/USA the function name will be **IF** for sure, but in other cases it will be different. Check this [great video tutorial](https://www.youtube.com/watch?v=RKytnJ29c6o&list=PLmEJaQr5TFs6DN0_rul-CqP9OQFR-0PwS) of [Nate Chamberlain](https://www.natethetrainer.com/) if you need more info about.<br><br>

**3) NEW LIST VIEW CREATION:** Create a new list view and make it as default.

<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Dependent-DropDown/Create-List-View.png" width="60%"><br><br>

**4) COLUMN HEADERS POSITION:** Drag and drop the column headers sorting them according to the image below:

<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Dependent-DropDown/Drag-Drop.gif" width="90%"><br><br>

**5) JSON CODE:** Copy the JSON code available [HERE](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Dependent-DropDown/Dependent-Dropdown-View.json).<br><br>

**6) LIST VIEW FORMATTING:** Paste the JSON code into the view formatting box (Advanced formatting mode):

<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Dependent-DropDown/Paste-JSON.png" width="60%"><br><br>

**7) FINAL RESULT SAMPLE:** Here is a sample of the final result integrated into Microsoft Teams after following the steps of this tutorial:

<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Dependent-DropDown/Dependent-Dropdown-Result.gif"><br><br>

## 💡 Specify conditional formula to show or hide columns
Since we are using rowFormatter along with inline editing, users wouldn't need to use a list form, except for item creation. Therefore, we can make the `CAR_USER` field visible in a form and hide permanently all the other fields. To make this work, we can add a [conditional formula](https://learn.microsoft.com/en-us/sharepoint/dev/declarative-customization/list-form-conditional-show-hide#specify-conditional-formula-to-show-or-hide-columns), which result will be always false. For example, if we wanted to hide the `CAR_BRAND` field from a list form, the formula would be:<br>

`=if([$CAR_BRAND] == '', 'false', 'false')`

## 💡 Use an empty character to hide column headers if not required
You may have noticed that all columns headers are still visibile in our custom view. Since `FORD_CAR_MODEL` and `TOYOTA_CAR_MODEL` work as data source to be read by `CAR_MODEL` calculated column, then they can be "hidden" by renaming them with a fully supported Unicode empty character. [Emptycharacter](https://emptycharacter.com/) website provides the Unicode with a "visual" preview and for this sample we could use the "_**Em Quad**_" character to rename `FORD_CAR_MODEL` and `TOYOTA_CAR_MODEL` column headers and make them "empty".

<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Dependent-DropDown/Before-After.png" width="80%"><br><br>

## 🧱 Solution breakdown
Here is a visual description of the user interface:

<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Dependent-DropDown/Solution-Breakdown.png" width="80%">

## ❓ What's the logic behind this solution to get a dependent drop-down menù?
Let's step back and focus on what we've just implemented. This sample solution and its dependency mechanism of drop-down menù relies on 4 main features offered by Microsoft Lists:<br><br>
**1) Row formatting:** we can use the [rowFormatter](https://learn.microsoft.com/en-us/sharepoint/dev/declarative-customization/view-list-formatting#build-custom-list-rows) element to define a totally custom layout of field values inside a row, using the same syntax used in Column Formatting. In other words, we can completely build from scratch a Microsoft Lists row, deciding what to display or not, including a style! This feature is very useful, since there may be some columns that shouldn't be visible or accessible by other users. In fact, the `FORD_CAR_MODEL` and `TOYOTA_CAR_MODEL` columns play the role of the source options we can select through their respective drop-down menù. The rowFormatter allows us to display the values of these two columns, through their respective boxes in JSON code.

**2) Conditional JSON formatting:** we can implement a conditional display through JSON formatting: `FORD_CAR_MODEL` and `TOYOTA_CAR_MODEL` boxes containing their respective values are displayed **conditionally**, based on the `CAR_BRAND` previously selected (Ford or Toyota). **Here is the dependency magic!** Nothing less and nothing more.

<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Dependent-DropDown/Conditional-Display.png" width="80%"><br><br>

**3) Inline Editing:** together with rowFormatter, [this feature](https://learn.microsoft.com/en-us/sharepoint/dev/declarative-customization/formatting-advanced#inline-editing) allows users to select the options from drop-down menùs without leaving the current user interface. In other words, this allows the users to edit items "in-place", within our custom view built with rowFormatter, without navigating away to a item edit form.

<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Dependent-DropDown/Inline-Editing.gif" width="80%"><br><br>

**4) Calculated column:** you're probably wondering why we used a calculated column if we already have all the needed columns. Well, you're right but the problem comes up when we want to use other OOTB features, such as list sorting, filtering and so forth. If we used `FORD_CAR_MODEL` and `TOYOTA_CAR_MODEL` to perform such operations, the items resulting from these operations wouldn't be consistent, especially if we wanted to export our list to Excel. Therefore, we need a calculated column to contain the **last car model selected** by a users, with 100% reliability.

***

<p align="center">
<a href="https://github.com/Fedes365/Microsoft-Lists-Templates/wiki"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Back-Button.svg" width="15%" height="15%"></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://github.com/Fedes365/Microsoft-Lists-Templates/wiki/Ford-or-Toyota%3F-A-Dependent-drop-down-men%C3%B9-with-Microsoft-Lists#-use-case-example-description"><img src="https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Hub/main/Top-Button.svg" width="15%" height="15%"></a>
</p>
<br>
<br>
