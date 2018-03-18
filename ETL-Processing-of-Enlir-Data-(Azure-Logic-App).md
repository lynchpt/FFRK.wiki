## ETL Processing of Enlir Data (Azure Logic App) ##

### Overview ###
Since the Enlir spreadsheet data is tabular, and the data the api exposes is hierarchical, I needed to create an Extraction / Transform / Load (ETL) process to convert Enlir's data to the form needed for the api. The process that carries this out is described in detail in the page: ETL Processing of Enlir Data (Console App). Please familiarize yourself with that logic so this page can focus on the differences entailed by implementing that process in an Azure Logic App using Azure Functions.  

### Application Executable - FFRKLogicApp ###

This Azure Logic App implementation actually uses all the same Logic.Validation, Model.Enlir* and Logic.Enlir* projects as used in the Console App implementation.  The difference comes in the hosting model, which is that the Azure Logic App takes the place of the Manager.Enlir project and its Application class, and Azure Functions host the execution of the various Logic.Enlir* projects.

FFRKLogicApp is invoked by calling an api hosted by Azure. This App has the responsibility of setting up the infrastructure for the ETL process, and then calling the business logic contained in Azure Functions in the proper order. 

The Azure Functions are all contained in the FunctionApp.ETL project. This project is responsible for setting up a Dependency Injection container and loading configuration values to meet the needs for the contained Azure Functions, each of which declares its own dependencies, including Configuration Options objects.

If there are any errors, the Logic App will email the owner details of the failure. Of course, these errors and any processing information in general are also logged in Azure Application Insights. The tasks and ordering that FFRKLogicApp  manages are as follows:

### Infrastructure ###

- Setup the Dependency Injection container with the concrete dependencies to be used for a given run.
- Load Configuration from config files, and from Azure App Settings variables for the sensitive values denoted by "Placeholder" in the config files

### Get Consistent Result File Names ###

- So that the three main output files for Import, Transform and Merge can be tied together as part of the same run and so that the time the run was executed can be easily determined, the FFRKLogicApp calls the GetFormattedData Azure Function and stores the return value in the Logic App pipeline. 

### Validation ### 

- Calls the ValidateSourceData Azure Function and aborts if the data is invalid

### Import ###

- Calls the ExecuteImport Azure Function and stores the return value (ImportResultsContainer) in the Logic App pipeline.

### Import Storage ###

-- Calls the StoreImport Azure Function, passing in the ImportResultsContainer from the pipeline.

### Transform ###

-- Calls the ExecuteTransform Azure Function, passing in the ImportResultsContainer from the pipeline, and stores the return value (TransformResultsContainer) in the pipeline.

### Transform Storage ###

-- Calls the StoreTransform Azure Function, passing in the TransformResultsContainerfrom the pipeline.

### Merge ###

-- Calls the ExecuteMerge Azure Function, passing in the TransformResultsContainerfrom from the pipeline, and stores the return value (MergeResultsContainer) in the pipeline.

### Merge Storage ###

-- Calls the StoreMerge Azure Function, passing in the MergeResultsContainerthe pipeline.

### Prompt REST Api to Fetch Updated Data ###

-- Calls a special endpoint on the REST api that tells it to fetch the latest updated merge data from the configured storage location.