This tool came into existence to eliminate repeated compilation of datasheets of a system.

A electronic / mechanical system is made of different component which are selected as per the requirement of the project or client requirement. One such example would be of Fire Alarm system.

In addition some supporting documents like UL listing and FM approval along with AHJ approvals may be required. 

Due to repeatedly changing nature of the compiled (submittal) document it helps to  build a database [(SQLite)](http://sqlite.org/) that stores the map of these individual files details. And a simple script [(PowerShell)](http://technet.microsoft.com/en-us/scriptcenter/dd742419.aspx) that compiles [Pdftk](http://www.pdflabs.com/tools/pdftk-the-pdf-toolkit/) multiple pdf's in shell mode.

**Definition: **
