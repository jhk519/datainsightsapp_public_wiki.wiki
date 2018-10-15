## Changelog

### **Version**: v0.4.1.0
**Date**: 2018/10/08
#### Notes:

**Databases, New and Changes**
* ODB now has an order_count column (cancelled orders are ignored)
* Renew Product Database using code master_file 

**Major UX Implementations**

**Minor UX Features**
* Improved titling system for graphs and tables
* Users can now enter an endless number of product codes and categories as data_filters when applicable.
* Allow user to open Cafe24 "search page" via ProductViewer entry box. 
* Users can now edit list of numbers to be ignored when presenting order_count data (Count of Orders, Breakdown by Customer's Nth Order).
* Limit of N Breakdown option has been increased to 20.
* Rewrite settings descriptions
* Delete buttons added for Events and Ignore Phone Numbers lists in Settingsmanager

**Queries**
* Count of Cancels by Item Query Added
* For Count of Orders breakdown "Customer's Nth Order", N Breakdowns is now applied
* Allow user to choose whether to use the same breakdown list for comparisons, or for the app to generate a new list 

**Bug Fixes**
* Korean text in graph legend, graph annotations and event labels will no longer display as glitched "boxes"
* Vertical scrollbar is no longer invisible in AnalysisPage Datatable
* Results in Datatable are now aligned to the right for better readability 
* Consider refactoring of "events viewer" in settingsmanager to a separate class.

**Back-End**
* Completely eliminate usage of ini file for user-editable settings, and convert to a pickle file like pagepresets. This should make code more readable, and most importantly allow Korean characters for events, and other settings. 
* Rewrite all widget internal config keys back to underscored style
* Move setdatesonload setting to querypanel

### **Version**: v0.4.0.0
**Release Date**: 2018/10/03
#### Notes:

**Databases, New and Changes**
* "pc_or_mobile_platform" and Product DB columns added into Order Generation

**Major UX Implementations**
* Complete re-make of QueryPanel to accommodate for much more flexible and open data retrieval. New features include:
    - Data can now be aggregated into chunks of up to 365 days and represented as Average or Sum
    - Daily Data can be represented as Sum, Average or Percentages
    - Metric Data can now have options such as "Net Revenue" or  "Original Revenue"  
    - Source data can now be filtered with options such as "Category" or "Platform"
    - Data can be broken down into groupings such as "Top N Products" or "Device"
    - The number of groupings for certain breakdowns can be changed (up to 10)

**Minor UX Features**
* Data points on graph now have data annotations on hover showing line_title, value and date. 
* Allow adding, editing and deleting of events
* Users can toggle whether or not they wish to show event highlights on graphs
* Setting added for automatic opening of Excels when exporting data to Excel.
* Allow users to force y-axis range from 0 (or a custom point)
* Added mouse-over descriptions to settings

**Queries**
* Overhaul of AnalysisPage means all previous queries are now "gone", replaced with a new system.

**Known Bugs**

**Back-End**
* Too many changes to list here.

### **Version**: v0.3.0.0
**Release Date**: 2018/09/12

#### Notes:

**Databases, New and Changes**
* Change DB generation from folder selection to single/multiple file selection.
* Change Order DB to pull cancel_status and respective queries. 

**Major UX Implementations**
* MULTIGRAPHER implemented, allowing users to preset searches for future use. Users can save up to four "searches"/graphs
per preset "page", with further options to rename, delete or rearrange slots and pages. 
* In Product Viewer page, allow search by terms other than product-code 
* When user opens calendar, move to month of current selection 

**Minor UX Features**
* Allow user to rewrite graph's title
* Allow user to choose linestyle of graph
* Allow user to clear all queries from an axis panels.

**Queries**

**Known Bugs**

**Back-End**
* Factor out controlpanel into either AnalysisPage, or Query Panel, with controlpanel widgets converted to classes.
* Create generic pop-up class 
* Create parent class for all project widgets (note: should integrate above popup class) 

### **Version**: v0.2.10.7

**Release Date**: 2018/07/22

#### Notes:

**Databases, New and Changes**
 - Customer DB

**Major UX Implementations**
 - Implement proper inputs for setting (date selector, folder selector) and validation for Settings page 
 - Allow users to export an Excel of customers who purchased a product in Product Viewer.

**Minor UX Features**
 - If user changes default colors in settings, automatically change the colors in AnalysisPage
 - For settings page, make it clear what "section" each setting belongs to
 - Represent available queries in alphabetical order
 - Minor adjustments to search layout

**Known Bugs**

**Back-End**
 - Comprehensive coverage of debug logging

### **Release Version**: v0.2.10.0

Release Date: 2018/07/03

#### Notes:

**Major UX Implementations**
 - Allow user to mirror queries from same period X days back
	 - For example, if user searches for total orders from June 6th to June 10th, user may request to add a "mirror" of total_orders from
(June 6th minus X Days) to (June 10th minus X Days)

**Minor UX Features**
 - Product Code filter now uses a checkbutton to toggle using the filter. Queries will automatically update and be disabled if the query cannot handle filtering by product
 - Raise error if date range is beyond available data
 - Proper naming of queries (e.g. average_order_size => Average Order Size")

**Known Bugs**
 - Mis-alignment of dates when mixing certain queries together in the same search.
 - Some searches using both axes do not appear properly in data table
 - Fixed same colors being defaults for both axis
 - Auto-search on Query Change not working 
 - Fixed color-chooser not working

-----


### **Release Version**: v0.2.9.6

**Release Date**: 2018/06/29

#### Notes:
**Major UX Implementations**
 - Analysis Page control panel has been overhauled with new UX/UI, and also paves way for
 upcoming "mirror comparison" feature. 

**Minor UX Features**
 - When user downloads DB from online, progress bar is now shown
----------
### **Release Version**: v0.2.9.5
**Release Date**: 2018/06/27

#### Notes:
**Major UX Implementations**
 - Settingsmanager now enables live update of user's settings such as export directory
 
**Minor UX Features**
 - Color choices no longer "reset" when changing metrics or scopes
 - Settingsmanager now enables live update of user's settings such as export directory
 
**Back-End**
 - Full refactoring and implementation of a 'M-VC' framework for project's widgets. Future phase will separate the View and Controller to become fully
 'M-V-C"-like. 