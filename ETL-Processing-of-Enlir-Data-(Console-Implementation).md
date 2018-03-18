## ETL Processing of Enlir Data (Console App) ##

### Overview ###
Since the Enlir spreadsheet data is tabular, and the data the api exposes is hierarchical, I needed to create an Extraction / Transform / Load (ETL) process to convert Enlir's data to the form needed for the api. The project that does this is **Manager.EnlirETL**. This ETL process is implemented as a .Net Core 2.0 C# console app, so anyone who wants to can download the code and run the process for themselves. Although I am using the shrothand ETL to refer to the process here because the concept is familiar to most people by that name, for the actual code I used the slightly more accurate terms Import, Transform and Merge. These steps are described below.

### Application Executable - Manager.EnlirETL ###

This Console app project has the responsibility of setting up the infrastructure for the ETL process, and then calling the business logic in the proper order. The tasks and ordering that Manager.EnlirETL uses are:

#### Infrastructure #### 

- Setup the Dependency Injection container with the concrete dependencies to be used for a given run.
- Load Configuration from config files, and from environment variables for the sensitive values denoted by "Placeholder" in the config files

#### Validation #### 

- Use GoogleSheetsDataValidator from the Logic.Validation project to check that the Enlir spreadsheet has the expected number of sheets and columns on each sheet. Stop with an error if that condition is violated.
- Use ImportValidator from the Logic.Validation project to check that the hand-coded TypeLists are not missing any values that exist on the spreadsheet. Stop with an error if that condition is violated.

#### Import #### 

- Uses the Logic.EnlirImport project to connect to the Enlir spreadsheet and load each sheet into a corresponding data class from the Model.EnlirImport project. 
- Each data class in Model.EnlirImport have the same structure as the corresponding Enlir sheet, and even the names are kept similar to make it easy to see which sheet column goes into which data class property. All properties are strings to allow maximum flexibility for import
- For easier handling, all of the data classes are packaged up into a single ImportResultsContainer object.

#### Import Storage #### 

- The ImportResultsContainer object is serialized into a large string and stored in the configured location of the configured storage medium.
- Provided storage types (which one is used is set by the Dependency injection container) are local file system and Azure Blob Storage)

#### Transform #### 

- Uses the Logic.EnlirTransform project and passes it an ImportResultsContainer instance. 
- Logic.EnlirTransform is where most of the hard work is done to convert the incoming ImportResultsContainer (which really is not much different in structure from the original spreadsheet) into data classes from the Model.EnlirTransform project. These data classes are very close in structure to what the api uses to pass back to callers.  Transformation tasks include:
-- Generating integer ids for each import data class, which each correspond to a row in the Enlir data. 
-- Converting data from strings to the proper native format. Example: convert a Character's HP from "3460" to the integer 3460 for use in a Model.EnlirTransform Character class's property.
-- Convert strings to TypeList values. Example: convert the string 

- Each data class in Model.EnlirTransform have the same structure as the corresponding Enlir sheet, and even the names are kept similar to make it easy to see which sheet column goes into which data class property. All properties are strings to allow maximum flexibility for import
- For easier handling, all of the data classes are packaged up into a single ImportResultsContainer object.


