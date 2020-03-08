# Controller : Dataset

The Dataset controller contains all the methods related to the dataset. Dataset is

**Class name** : DatasetController

**Package name** : edu.uga.ccrc.controller

## Methods

1. getAllDatasets: <br /> 
Input: NA <br /> 
Output <br /> 
The method contains the implementation of getting the information of the dataset(not the m-n tables information).
If the user is logged in, then all the public and private datasets are returned
else only public datasets are returned

2. deleteDataset
Input: Dataset_id <br /> 
Output: <br /> 
Deletes the dataset by id. If id is not present, throws SQL Exception


3. getDatasetDetail: <br /> 
Input: Dataset_id <br /> 
Output: <br /> 
The method returns all the information about the dataset (including m-n tables information).
Checks if the authorization token is present, then shows detail of the public as well as private dataset
else if the authorization token is null, then shows detail of public dataset only

4. populateDatasetDetailBean (Helper method) <br /> 
The method builds the bean necessary for the getDatasetDetail method. It collects all the information from m-n table for a particular dataset, builds the bean and returns the result

5. createDataset <br /> 
Creating a dataset includes many things as all the information regarding dataset is given as input
Input: dataset name, funding grant, keyword, sample
The steps include
   * Save the dataset information
   * Save the dataset-funding grant information
   * Save the dataset-to-experimentType
   * Save the dataset-to-keyWords
   * Save the dataset-to-paper



