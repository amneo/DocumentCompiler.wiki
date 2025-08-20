# Document Compiler

## Definition

1. **System** = A combination of electrical or mechanical components incorporated with feedback to achieve a certain automated functionality.
1. **SI** = System integrator , Contractor , Supplier
1. **AHJ** = Authority having Jurisdiction Like Electricity , Water , Municipality, Fire (Civil Defense), Environmental , Defense , Customs   Department.
1. **Project** = Temporary endeavor undertaken to create a unique product or service (Source: [PMI](http://pmi.org))
1. **Part Numbers** = Component/s of a system that has been selected by the SI to complete the functionality of system.
1. **Datasheet / Cut-sheet** = A document that summarizes the performance and other technical characteristics of a product, machine, component (e.g., an electronic component), material, a subsystem (e.g., a power supply) or software in sufficient detail to be used by a design engineer to integrate the component into a system.(Source [Wikipedia](https://en.wikipedia.org/wiki/Datasheet))
1. **Third Party** = Testing or Listing organisation that test the component for certain world wide acknowledged performance standard. Like [UL](http://www.ul.com) , [FM](http://www.fmglobal.com) , EN , BS , [VDS](http://vds-global.com/en/) etc.
1. **Technical Bid** = Combination of documents that demonstrates and substantiates the suitability of proposed system to achieve what is being asked by the project & AHJ requirements. 
1. **Stakeholders** = An individual, group, or organization, who may affect, be affected by, or perceive itself to be affected by a decision, activity, or outcome of a project' (Source: [PMI](http://pmi.org))
1. **Submittal** = See Technical Bid.

## History
* **2015 :** LaTeX capability with metadata compliance updated. 👍 
* **2012 :** A Powershell script that would read part numbers from a text file and compile their datasheets in given order. 👍 
* **2013 :** SQLite was introduced in client server module over [smb](https://en.wikipedia.org/wiki/Server_Message_Block)  path to automate the mapping of the part numbers to third part and AHJ documents.
* **2013-Q2 :** Stable version released and the script was tested to produce Technical bid of 350 part numbers under 40 seconds. 🥇 
* **2014 :** C# front end created to update the document mapping in SQLite. 👍 
* **2017 :** C# Front end enhanced and being updated as per milestones [listed](https://github.com/amneo/DocumentCompiler/milestones).

## Scope

A electronic / mechanical system in construction industry is made of different components. The components are selected based on 

1. What is being Build (Project).
1. Statutory Requirements like (AHJ Approvals)
1. Technically what complies to the above two.

On the basis of above basic and most important factors the supplier , contractor or the system integrator does a selection of the system's component.  

From a quality and best practice stand point the supplier is supposed to present a document to stakeholders

## Why ? 
Each project has its own challenge and documentation requirement, due to repeatedly changing nature of the compiled (submittal) document. The tool is to automate this repetitive task, of document compilation.

## How !

Built a database [(SQLite)](http://sqlite.org/) that stores the relation of datasheet --> third party --> AHJ approval. A shell script [(PowerShell)](http://technet.microsoft.com/en-us/scriptcenter/dd742419.aspx) as a [UI](https://en.wikipedia.org/wiki/User_interface) that collects the input and as output compiles pdf datasheets with SQL query from SQLite and passes on the relation to [Pdftk](http://www.pdflabs.com/tools/pdftk-the-pdf-toolkit/) with a single file output.
The Final technical document comes with LaTeX preamble defining formatting and metadata of the single file.

### Limitation
1. Can Compile maximum of 350 part numbers. (PDFtk crashes after that)
1. AHJ --> part number --> Third party is one to one relation.