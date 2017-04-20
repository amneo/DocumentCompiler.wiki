# Document Compiler

## Definition

* System = A combination of electrical or mechanical components incorporated with feedback to achieve a certain automated functionality.
* SI = System integrator , Contractor , Supplier
* AHJ = Authority having Jurisdiction Like Electricity , Water , Municipality and Fire Department.
* Project = Temporary endeavor undertaken to create a unique product or service (Source http://pmi.org)
* Part Numbers = Component/s of a system that has been selected by the SI to complete the functionality of system.
* Datasheet / Cut-sheet = A document that summarizes the performance and other technical characteristics of a product, machine, component (e.g., an electronic component), material, a subsystem (e.g., a power supply) or software in sufficient detail to be used by a design engineer to integrate the component into a system.(Source https://en.wikipedia.org/wiki/Datasheet)

## History
* 2012 A Powershell script that would read part numbers from a text file and compile their datasheets This tool came into existence to automate repeated compilation of cut sheets (datasheet).

## Scope

A electronic / mechanical system in construction industry is made of different components. The components are selected based on 

1. What is being Build (Project).
1. Statutory Requirements like (Fire Department Approvals & Utility Approvals [Electricity , Water , Municipality])
1. Technically what complies to the above two.

On the basis of above basic and most important factors the supplier , contractor or the system integrator does a selection of the system's component.  

From a quality and best practice stand point the supplier the SI is supposed


In addition some supporting documents like UL listing and FM approval along with AHJ approvals may be required. 

Due to repeatedly changing nature of the compiled (submittal) document it helps to  build a database [(SQLite)](http://sqlite.org/) that stores the map of these individual files details. And a simple script [(PowerShell)](http://technet.microsoft.com/en-us/scriptcenter/dd742419.aspx) that compiles [Pdftk](http://www.pdflabs.com/tools/pdftk-the-pdf-toolkit/) multiple pdf's in shell mode.

### Definition:

