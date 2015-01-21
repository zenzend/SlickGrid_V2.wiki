* Welcome to the SlickGrid_V2 wiki!
* inherited from SlickGrid of Hariharanpalani 
* fix bug: from 3 header columns Or more grouping is cell width do not match with childs columns width
* fix at:
* function createSpanHeaderRow() {
*    ...
*    bug: width += headerColumnWidthDiff 
*    fix: width += headerColumnWidthDiff * (m.endIndex - m.startIndex);

* }