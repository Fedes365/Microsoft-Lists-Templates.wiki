<p align="center">

<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Stars%20Rating/Stars-Cover.gif">

<p>

## Introduction

Recently, Microsoft has introduced a disruptive change in Microsoft Lists: setValue. When applied into a list's JSON formatting, it can render action buttons which modify the items internally, without opening editors or forms.

Later, what I personally consider a game changer has been implemented by some Microsoft 365 developers and enthusiasts. The almost infinite possibilities offered by setValue in real use cases are demonstrated by [Tetsuya Kawahara](https://mynote365.hatenadiary.com/entry/2021/11/20/085945), [Michel Mendes](https://michelcarlo.com/2021/11/19/quick-sharepoint-approvals-using-list-formatting-to-set-field-values/), [Dennis Goedegebuure](https://www.expiscornovus.com/2021/11/22/course-registration-with-list-formatting/) and many others, which started sharing a lot of colorful and interactive samples.

Some days ago, a communication manager asked me to check if SharePoint could enable users to submit a quick feedback on items displayed in a list. Then, I had a look to the list's settings and stumbled upon a rating feature that looked a bit like a "legacy" solution ([details here](https://support.microsoft.com/en-us/office/add-a-ratings-feature-to-your-library-5901fcfd-19ca-4f27-a65f-284654298552)).

![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Stars%20Rating/Legacy-Rating.jpg)

After adding this rating column, I immediately noticed 3 main issues: ❌no formatting options, ❌ no voters details, ❌not fully compatible with SharePoint modern experience. While asking to myself if there was something better to implement, an idea popped into my head...

***
## ⭐ setValue action: a basic star rating column

![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Stars%20Rating/Rating-Column.gif)

If you just need a basic tool to rate files (e.g. documents downloaded from the Internet) and other items, a number column with 0 default value and JSON formatting may come in handy. Based on the star you click on, setValue action will update the RATING column shown above with a number from 1 to 5 and visually displaying 1 or more filled stars. If needed, the X close to the star icons will reset your rating to 0. Obviously, this is a very basic example, whose code is available [here](https://github.com/Fedes365/Stars-Rating/blob/main/Basic-Rating-Column).