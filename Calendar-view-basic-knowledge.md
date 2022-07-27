<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Calendar-View/Calendar-View-Cover.png" width="70%" height="70%">
<br>
<br>
This guide will help you to get a basic knowledge of Microsoft Lists custom JSON formatting for calendar views. The instructions provided here are focused on 3 main use cases:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **1.** **[Conditional formatting based on a single choice column](https://github.com/Fedes365/Microsoft-Lists-Templates/wiki/Calendar-view-basic-knowledge#conditional-view-formatting-based-on-a-single-choice-column)**<br><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **2.** **[Conditional formatting with specific date/now comparison](https://github.com/Fedes365/Microsoft-Lists-Templates/wiki/Calendar-view-basic-knowledge#conditional-formatting-with-specific-datenow-comparison)**<br><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **3.** **[Conditional formatting based on person column internal properities](https://github.com/Fedes365/Microsoft-Lists-Templates/wiki/Calendar-view-basic-knowledge#conditional-formatting-based-on-person-column-internal-properities)**<br><br>


***
<br>

### Conditional view formatting based on a single choice column

In this case, we want to highlight and mark an event based on its assigned category. The following image shows an example of conditional formatting applied to a calendar view, based on a single choice column named **PROJECT**:

![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Calendar-View/calendar-view-formatting.png)

![](../images/calendar-view-formatting.png)

In this example, **PROJECT** column has the following options:
- Project A
- Project B
- Project C
- Project D
- Project E

The JSON code below makes use of SharePoint Online Modern UI classes to apply colors, borders and a hover effect through the **[Excel-style expression syntax](https://docs.microsoft.com/en-us/sharepoint/dev/declarative-customization/formatting-syntax-reference#excel-style-expressions)**:


```
{
  "$schema": "https://developer.microsoft.com/json-schemas/sp/v2/calendar-formatting.schema.json",
  "additionalEventClass": "=if([$PROJECT] =='Project A' && @isSelected == false, 'sp-css-backgroundColor-successBackground50 sp-css-color-BlackText sp-css-borderColor-GreenText ms-bgColor-sharedGreenCyan10--hover ms-fontColor-white--hover', if([$PROJECT] =='Project A' && @isSelected == true, 'ms-bgColor-green sp-css-color-WhiteText', if([$PROJECT] =='Project B' && @isSelected == false, 'sp-css-backgroundColor-BgPeach sp-css-color-BlackText sp-css-borderColor-RedText ms-bgColor-sharedRed10--hover ms-fontColor-white--hover', if([$PROJECT] =='Project B' && @isSelected == true, 'sp-css-backgroundColor-redDark sp-css-color-WhiteText', if([$PROJECT] =='Project C' && @isSelected == false, 'sp-css-backgroundColor-BgGold sp-css-color-BlackText sp-css-borderColor-BrownText ms-bgColor-yellow--hover ms-fontColor-white--hover', if([$PROJECT] =='Project C' && @isSelected == true, 'ms-bgColor-sharedOrange10 sp-css-color-BlackText', if([$PROJECT] =='Project D' && @isSelected == false, 'ms-bgColor-communicationTint20 sp-css-color-BlackText sp-css-borderColor-BlueText ms-bgColor-sharedCyanBlue10--hover ms-fontColor-white--hover', if([$PROJECT] =='Project D' && @isSelected == true, 'sp-css-backgroundColor-BlueText sp-css-color-WhiteText', if([$PROJECT] =='Project E' && @isSelected == false, 'sp-css-backgroundColor-BgLilac sp-css-color-BlackText sp-css-borderColor-DarkPurpleText ms-bgColor-sharedBlueMagenta20--hover ms-fontColor-white--hover', if([$PROJECT] =='Project E' && @isSelected == true, 'sp-css-backgroundColor-BgPurple sp-css-color-WhiteText', if(@isSelected == false, 'sp-css-backgroundColor-neutralBackground20 sp-css-color-BlackText ms-bgColor-neutralTertiaryAlt--hover ms-fontColor-black--hover', 'sp-css-backgroundColor-neutralTertiary sp-css-color-WhiteText')))))))))))"
}
```
<br>

### 🧱 Let's break down the JSON code! 🧱
<br>

![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Calendar-View/Code-breakdown-description.png)

<br>

The gif image below shows the final result:

![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Calendar-View/calendar-view-formatting-result.gif)

<br>

### Conditional formatting with specific date/now comparison

This use case implementation brings some new and interesting things. We can apply a conditional formatting by performing a comparison between a specific date, such as the end date and another specific date or even **[@now](https://docs.microsoft.com/en-us/sharepoint/dev/declarative-customization/formatting-syntax-reference#now)**. To make everything works correctly, Microsoft introduced a new operator, not documented yet but used in OOTB formatting).<br>
This new operator is **toDateString()** and when used, it will convert a date into a "_short and friendly_" format. For example, a date originally expressed as 07/07/2022, thanks to this operator would be converted into **Wed Jul 27 2022**. Apparently, the result **will not vary** based on user's locale.<br>
In the following example, we want apply a conditional formatting by checking the end date along with **[@now](https://docs.microsoft.com/en-us/sharepoint/dev/declarative-customization/formatting-syntax-reference#now)**.<br><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * If the end date is **before** now (or today), the color will be red.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * If the end date is **equal** to now (or today), the color applied will be cyan.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * If the end date is **after** now (or today), the applied color will be green.<br><br>
The following image shows the final result, taking 27 of July as today:
<br>
<br>
![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Calendar-View/Date-comparison.png)

### Conditional formatting based on person column internal properities
