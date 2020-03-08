# Introduction

The Dataset controller contains all the methods related to the dataset. Dataset is

**Class name** : DatasetController

**Package name** : edu.uga.ccrc.controller

## Methods

1. getAllDatasets: <br /> 
Input: NA <br /> 
Implementation Details <br /> 
The method contains the implementation of getting the information of the dataset(not the m-n tables information).
If the user is logged in, then all the public and private datasets are returned
else only public datasets are returned

2. deleteDataset
Input: Dataset_id <br /> 
Implementation Details: <br /> 
Deletes the dataset by id. If id is not present, throws SQL Exception


3. getDatasetDetail: <br /> 
Input: Dataset_id <br /> 
Implementation Details: <br /> 
The method returns all the information about the dataset (including m-n tables information).
Checks if the authorization token is present, then shows detail of the public as well as private dataset
else if the authorization token is null, then shows detail of public dataset only

4. populateDatasetDetailBean (Helper method) <br /> 
The method builds the bean necessary for the getDatasetDetail method. It collects all the information from m-n table for a particular dataset, builds the bean and returns the result

5. createDataset <br /> 
Creating a dataset includes many things as all the information regarding dataset is given as input <br /> 
Input: It includes the information for tables dataset, dataset-fundinggrant, dataset-to-keywords, dataset-to-paper, dataset-to-experimentType <br /> 
Implementation Details:
The steps include
   * Save the dataset information : We need to save the dataset first, as for making an entry on m-n tables, we need first to have this new dataset in out database
   * Save the dataset-funding grant information
   * Save the dataset-to-experimentType
   * Save the dataset-to-keyWords
   * Save the dataset-to-paper

6. updateDataset <br /> 
Same as createDataset, except, in input we also get dataset_id

7. uploadFile <br /> 
Input: FileName, ChunkSize, ChunkNumber, TotalChunks<br /> 
Implementation Details: Accepts file in parts. Checks chunk number, if it's the last chunk then save the file on the server. Please take note, uploadFile service **only stores the file on the server and saves filename in database**  Till this point of time we are not knowing the file belongs to which dataset.<br /> 
The information like dataset_id, description, etc are called as meta-information of the file in our project's perspective. We have another web service, which stores the meta-information about file.<br />

Invokes saveUploadedFile helper method to get fileId, then rename the file with file_id and then saves on the server.

8. saveUploadedFile (Helper method) <br /> 
Invoked by uploadFile method, for storing the file information in database and returns the file_id. 

9. saveMetaInformation
Saves meta-information about file: Dataset_id, data_type_id and description


 


