# Reorganise by dragging rows
When tags are extracted from your calendar, they are added to the sheet in order of appearance. You may want to order them differently, so just grab the row number and drag it up or down to reorder.

You may also want to insert empty rows or headings to create some overview. Go ahead, Time Insight will try to respect your ordering as much as possible.

# Summarise by concatenating multiple tags
Did you commit typing errors, creating two rows for the same activity? No problem, just put the two tags in the same cell (e.g. `#e-mail, #email`), and Time Insight will add up both tags as if they were the same.

Of course, you can use the same feature to group together activities to gain insight. For example, you could create a sheet that just gives an overview over your research and teaching activities:

    #AnalogElectronics, #IntroductionProgramming, #CS101
    #WritingArticle, #ReviewArticle, #Measurements

On another tab, you could create a sheet that details out your teaching activities:

    #AnalogElectronics
    #IntroductionProgramming
    #CS101


# Design your own time sheet
You can create your own time sheets, as long as two conditions are met:
1. Row 1 should somewhere contain a list of boundary dates. Currently, this list should continue to the end of the sheet (delete columns if necessary).
2. Column A should somewhere contain the magic word `Hashtag(s)`. From there on down, the content will be treated as hashtags.

Of course, if these constraints bother your layout, you may hide columns and rows (cf. Week time sheet template).

# Use formulas
You may use formulas to calculate period or task totals, or... whatever you like!

Just keep in mind: Time Insight tries to respect the content of column A (but it might occasionally add or modify tags). It will overwrite all hour cells rightward of the hashtags. Therefore, avoid placing your formulas there, because they may become overwritten.

Hint: to calculate a total from a certain cell on downwards, you may use this notation:

    =SUM(G7:G)

Which means 'from G7 on, all the way down column G' (whatever its actual length).

# Use conditional formatting
You may use conditional formatting on totals, in order to get a quick indication of projects going out of hand.

# Share a sheet as read-only
Your manager might want to have a look at your time sheet. Consider sharing your sheet in read-only mode.

If you only want to share a part of it, or a summarised view or chart, there is a trick:
1. Create another spreadsheet document.
2. Import the data that you want to expose from your document by means of the IMPORTRANGE function (copy the document identifier from the original spreadsheet's URL):

`=IMPORTRANGE("1SaoQI_hijP0umrYGw8Tnpc4Jhy6TMZfAW-vYRXlPdOI";"Monthly Overview!D6:AA7")`

3. You will need to give your permission once.
4. Share this newly created spreadsheet as read-only with your manager (or else he might tweak the formula to get access to other parts of your top-secret initial spreadsheet).

# Create invoices and other reports
Other add-ons use the same hashtag convention, but generate reports that may better suit your needs:

  * [TimeSheet](https://chrome.google.com/webstore/detail/timesheet/nebngbhpfeiihkkpkgfignmdfikfpclb?utm_source=permalink)