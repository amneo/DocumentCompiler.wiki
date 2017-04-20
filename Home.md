# Document Compiler

## Definition

1. System = A combination of electrical or mechanical components incorporated with feedback to achieve a certain automated functionality.
1. SI = System integrator , Contractor , Supplier
1. AHJ = Authority having Jurisdiction Like Electricity , Water , Municipality, Fire , Environmental , Defense , Customs   Department.
1. Project = Temporary endeavor undertaken to create a unique product or service (Source http://pmi.org)
1. Part Numbers = Component/s of a system that has been selected by the SI to complete the functionality of system.
1. Datasheet / Cut-sheet = A document that summarizes the performance and other technical characteristics of a product, machine, component (e.g., an electronic component), material, a subsystem (e.g., a power supply) or software in sufficient detail to be used by a design engineer to integrate the component into a system.(Source https://en.wikipedia.org/wiki/Datasheet)
1. Third Party = Testing organisation that test the component for certain world wide acknowledged performance standard. Like UL , FM , EN , BS , VDS etc.
1. Technical Bid = Combination of documents that demonstrates and substantiates the suitability of proposed system to achieve what is being asked by the project & AHJ requirements. 

## History
* 2012 : A Powershell script that would read part numbers from a text file and compile their datasheets in given order.
* 2013 : SQLite was introduced to automate the mapping of the part numbers to third part and AHj documents.
* 2013-Q2 : Stable version released and the script was tested to produce  

## Scope

A electronic / mechanical system in construction industry is made of different components. The components are selected based on 

1. What is being Build (Project).
1. Statutory Requirements like (AHJ Approvals)
1. Technically what complies to the above two.

On the basis of above basic and most important factors the supplier , contractor or the system integrator does a selection of the system's component.  

From a quality and best practice stand point the supplier the SI is supposed


In addition some supporting documents like UL listing and FM approval along with AHJ approvals may be required. 

Due to repeatedly changing nature of the compiled (submittal) document it helps to  build a database [(SQLite)](http://sqlite.org/) that stores the map of these individual files details. And a simple script [(PowerShell)](http://technet.microsoft.com/en-us/scriptcenter/dd742419.aspx) that compiles [Pdftk](http://www.pdflabs.com/tools/pdftk-the-pdf-toolkit/) multiple pdf's in shell mode.

### Definition:

