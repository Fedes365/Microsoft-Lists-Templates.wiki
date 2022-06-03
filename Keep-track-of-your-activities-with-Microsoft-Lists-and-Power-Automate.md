![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Activity%20Tracking/Screen.png)

## ABOUT THIS SOLUTION
This tutorial will help you create a custom list to keep track of what's important to you, your team or even your organization. The solution provided here is based on a very simple concept: one or more users **take note** of events, information, tasks etc. thanks of a view properly **formatted with JSON**. This custom view groups each record by a date specified by users. Keep in mind that it's not the creation date, because the goal is to keep track of something occurred **in the past too**. That's why a user has to insert a date when a new record is added. Obviously, it's always possible to use the current date as reference (eg. if you have to track something on a daily basis).

Furthermore, this activity tracking list makes an extensive use of **[inlineEditField](https://docs.microsoft.com/en-us/sharepoint/dev/declarative-customization/formatting-advanced#inline-editing)** property, so that users are able to edit a record "_in place_" if they want. Alternatively, they can edit a record by using the standard right side pane.

This template has been tested with a **1920x1080** screen resolution.

## SOLUTION BREAKDOWN
Here is a visual description of the user interface:

![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Activity%20Tracking/Breakdown.png)

## How to:

**1) LIST CREATION:** Create a new list from scratch and add the following columns:


| **COLUMN NAME** | **COLUMN TYPE** |
|:-----------------|-----------------|
| **Title**           | It's the default Title column where you provide a short activity description               |
| **STATUS**       | Single choice column to select the activity status               |
| **PEOPLE**           | Multiple choice column to select people involved with an activity                |
| **DATE**     | Date column                |
| **DESCRIPTION**            | Multiple lines of text                |
| **Attachments**        | This is a standard column. Make sure that it's shown in "Allitems" standard view                |
| **ATTACHMENTS_NUMBER**   | Number column without thousands separator                |
| **FAVOURITE**        | Single line of text                |
| **Created**          | This is a standard column. Make sure that it's shown in "Allitems" standard view                |
| **Created By**        | This is a standard column. Make sure that it's shown in "Allitems" standard view                |
| **Modified**   | This is a standard column. Make sure that it's shown in "Allitems" standard view                |
| **Modified By**        | This is a standard column. Make sure that it's shown in "Allitems" standard view                |
