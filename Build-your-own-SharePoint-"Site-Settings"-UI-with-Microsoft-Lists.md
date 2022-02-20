![](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Custom%20Site%20Settings%20UI/Settings-Header.gif)

## DISCLAIMER
This template has been built in English. If you want to use a different language for your custom "settings page", you would have to translate the **Title** and **SETTINGS_GROUP** data values (see table below). Furthermore, you would have to translate all the custom columns headers and change their reference in the JSON code. The Title column header and its JSON internal name - [$Title] - should be excluded from this translation process, given that it's a standard field.

**Example:** [$SETTINGS_LINK] ---> _translation_ ---> [$YOUR_LANGUAGE_COLUMN_INTERNAL_NAME]

## How to:
**1) New List creation**: create a new List from scratch and add the following columns:
| **COLUMN NAME** | **COLUMN TYPE** |
|:-----------------|-----------------|
| **Title**           | It's the default Title column                |
| **SETTINGS_LINK**       | Multiple lines of text                |
| **ICON**           | Single line of text                |
| **SETTINGS_GROUP**     | Single line of text                |

<br>

**2) Table data**: the first item must be added manually. After that, you can copy the data table below (excluding the column headers) and paste it into your List by using the quick edit/ grid mode feature:

| **Title**                           | SETTINGS_LINK                                                                           | ICON                        | SETTINGS_GROUP                 |
|-------------------------------------|-----------------------------------------------------------------------------------------|-----------------------------|--------------------------------|
| Quick launch                        | /_layouts/15/quiklnch.aspx                                                              | Rocket                      | Look and Feel                  |
| Navigation Elements                 | /_layouts/15/navoptions.aspx                                                            | CompassNW                   | Look and Feel                  |
| Change the look                     | /_layouts/15/designgallery.aspx                                                         | Color                       | Look and Feel                  |
| Device Channels                     | /_layouts/15/RedirectPage.aspx?Target={SiteCollectionUrl}DeviceChannels                 | Devices3                    | Look and Feel                  |
| Import Design Package               | /_layouts/15/DesignPackageInstall.aspx                                                  | Product                     | Look and Feel                  |
| Design Manager                      | /_layouts/15/RedirectPage.aspx?Target={SiteCollectionUrl}{LayoutsFolder}DesignSite.aspx | Design                      | Look and Feel                  |
| Navigation                          | /_layouts/15/AreaNavigationSettings.aspx                                                | MapDirections               | Look and Feel                  |
| Configure search settings           | /_layouts/15/SiteAdmin.aspx                                                             | AdminSLogoInverse32         | Microsoft Search               |
| Result Sources                      | /_layouts/15/manageresultsources.aspx?level=site                                        | Emoji2                      | Search                         |
| Result Types                        | /_layouts/15/manageresulttypes.aspx?level=site                                          | Emoji2                      | Search                         |
| Query Rules                         | /_layouts/15/listqueryrules.aspx?level=site                                             | Emoji2                      | Search                         |
| Schema                              | /_layouts/15/listmanagedproperties.aspx?level=site                                      | Emoji2                      | Search                         |
| Search Settings                     | /_layouts/enhancedSearch.aspx?level=site                                                | Emoji2                      | Search                         |
| Searchable columns                  | /_layouts/15/NoCrawlSettings.aspx                                                       | Emoji2                      | Search                         |
| Search and offline availability     | /_layouts/15/srchvis.aspx                                                               | Emoji2                      | Search                         |
| Configuration Import                | /_layouts/15/importsearchconfiguration.aspx?level=site                                  | Emoji2                      | Search                         |
| Configuration Export                | /_layouts/15/exportsearchconfiguration.aspx?level=site                                  | Emoji2                      | Search                         |
| Manage site features                | /_layouts/15/ManageFeatures.aspx                                                        | WebComponents               | Site Actions                   |
| Enable search configuration export  | /_layouts/15/Enablesearchconfigsettings.aspx                                            | SearchAndApps               | Site Actions                   |
| Reset to site definition            | /_layouts/15/reghost.aspx                                                               | ViewOriginal                | Site Actions                   |
| Regional settings                   | /_layouts/15/regionalsetng.aspx                                                         | World                       | Site Administration            |
| Language settings                   | /_layouts/15/muisetng.aspx                                                              | LocaleLanguage              | Site Administration            |
| Export Translations                 | /_layouts/15/exporttranslations.aspx                                                    | ReceiptForward              | Site Administration            |
| Import Translations                 | /_layouts/15/importtranslations.aspx                                                    | ReceiptReply                | Site Administration            |
| Site libraries and lists            | /_layouts/15/mcontent.aspx                                                              | FabricDataConnectionLibrary | Site Administration            |
| User alerts                         | /_layouts/15/sitesubs.aspx                                                              | Ringer                      | Site Administration            |
| RSS                                 | /_layouts/15/siterss.aspx                                                               | ActivityFeed                | Site Administration            |
| Sites and workspaces                | /_layouts/15/mngsubwebs.aspx                                                            | Room                        | Site Administration            |
| Workflow settings                   | /_layouts/15/wrksetng.aspx                                                              | VisioDiagram                | Site Administration            |
| Term store management               | /_layouts/15/termstoremanager.aspx?RedirectToModernExperience=true                      | TagSolid                    | Site Administration            |
| Translation Status                  | /_layouts/15/RedirectPage.aspx?Target={SiteCollectionUrl}Translation%20Status           | InfoSolid                   | Site Administration            |
| Recycle bin                         | /_layouts/15/AdminRecycleBin.aspx                                                       | RecycleBin                  | Site Collection Administration |
| Search Result Sources               | /_layouts/15/manageresultsources.aspx?level=sitecol                                     | SearchBookmark              | Site Collection Administration |
| Search Result Types                 | /_layouts/15/manageresulttypes.aspx?level=sitecol                                       | ReviewRequestSolid          | Site Collection Administration |
| Search Query Rules                  | /_layouts/15/listqueryrules.aspx?level=sitecol                                          | DocumentSearch              | Site Collection Administration |
| Search Schema                       | /_layouts/15/listmanagedproperties.aspx?level=sitecol                                   | HintText                    | Site Collection Administration |
| Search Settings                     | /_layouts/enhancedSearch.aspx?level=sitecol                                             | ConfigurationSolid          | Site Collection Administration |
| Search Configuration Import         | /_layouts/15/importsearchconfiguration.aspx?level=sitecol                               | ExportMirrored              | Site Collection Administration |
| Search Configuration Export         | /_layouts/15/exportsearchconfiguration.aspx?level=sitecol                               | Export                      | Site Collection Administration |
| Site collection features            | /_layouts/15/ManageFeatures.aspx?Scope=Site                                             | GiftboxOpen                 | Site Collection Administration |
| Site hierarchy                      | /_layouts/15/vsubwebs.aspx                                                              | Org                         | Site Collection Administration |
| Site collection audit settings      | /_layouts/15/AuditSettings.aspx                                                         | ComplianceAudit             | Site Collection Administration |
| Portal site connection              | /_layouts/15/portal.aspx                                                                | SplitObject                 | Site Collection Administration |
| Site collection app permissions     | /_layouts/15/appprincipals.aspx                                                         | AlertSettings               | Site Collection Administration |
| Storage Metrics                     | /_layouts/15/storman.aspx                                                               | SearchData                  | Site Collection Administration |
| Content type publishing             | /_layouts/15/contenttypesyndicationhubs.aspx                                            | PostUpdate                  | Site Collection Administration |
| HTML Field Security                 | /_layouts/15/HtmlFieldSecurity.aspx                                                     | Embed                       | Site Collection Administration |
| Site collection health checks       | /_layouts/15/sitehealthcheck.aspx                                                       | Medical                     | Site Collection Administration |
| Site collection upgrade             | /_layouts/15/siteupgrade.aspx                                                           | SubstitutionsIn             | Site Collection Administration |
| Site collection navigation          | /_layouts/15/SiteNavigationSettings.aspx                                                | Globe2                      | Site Collection Administration |
| Audit log reports                   | /_layouts/15/Reporting.aspx?Category=Auditing                                           | MarkAsProtected             | Site Collection Administration |
| Content Type Policy Templates       | /_layouts/15/Policylist.aspx                                                            | Stack                       | Site Collection Administration |
| Variations Settings                 | /_layouts/15/VariationSettings.aspx                                                     | VariableGroup               | Site Collection Administration |
| Variation labels                    | /_layouts/15/VariationLabels.aspx                                                       | AccountActivity             | Site Collection Administration |
| Variation logs                      | /_layouts/15/VariationLogs.aspx                                                         | Backlog                     | Site Collection Administration |
| Translatable columns                | /_layouts/15/SiteTranslatableColumns.aspx                                               | TripleColumnEdit            | Site Collection Administration |
| Suggested Content Browser Locations | /PublishedLinks/                                                                        | POI                         | Site Collection Administration |
| Site columns                        | /_layouts/15/mngfield.aspx                                                              | QuadColumn                  | Web Designer Galleries         |
| Site content types                  | /_layouts/15/mngctype.aspx?RedirectToModernExperience=true                              | Picture                     | Web Designer Galleries         |

<br>

**3) New Gallery view creation**: create a new Gallery view and provide a custom name. For example: "Settings View"

**4) Grouping**: go to the advanced list settings (gear icon on the top-right corner), scroll down to the Views Section, click on the gallery view created in the previous step and group the items by the SETTINGS_GROUP column:

![](https://raw.githubusercontent.com/Fedes365/Microsoft-Lists-Templates/main/Custom%20Site%20Settings%20UI/Grouping-List.png)

**5) JSON code**: copy the JSON code available [here](https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Custom%20Site%20Settings%20UI/Settings-View)

**6) Gallery View Formatting**: format your custom view by pasting the JSON code into the view formatting box (Advanced formatting mode):

<img src="https://github.com/Fedes365/Microsoft-Lists-Templates/blob/main/Custom%20Site%20Settings%20UI/Paste-JSON.png" width="517px" height="674px">

<br>
<br>

## ICONS

If you don't like the icons currently used in this template, you can change them by switching to the standard list view. The [Fluent UI Icon Search](https://www.flicon.io/) engine could help you find your preferred icons!
