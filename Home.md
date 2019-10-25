# Challenge 1.2.005

## Team:  

* Alessandra Buso
* Gabriela Kimura
* Lazaro Domiciano
* Wana Batista

## Class getBiodiversity

[Install RUBIA](https://github.com/lazaropd/desafio-1-2-005/blob/master/RUBIA.py)

[RUBIA Caller](https://github.com/lazaropd/desafio-1-2-005/blob/master/RUBIA_Caller.py)

[See RUBIA on Notebook](https://github.com/lazaropd/desafio-1-2-005/blob/master/Lazaro%20-%20Vers%C3%A3o%20Final%20-%20Exerc%C3%ADcio%20Completo.ipynb)  


### Attributes:

**url:** CSV local file path or url  
**df_data:** pandas dataframe with csv content  
**data_info:** shape of raw data  
**df_columns:** columns of df_data  
**df_dataNAN:** pandas dataframe of 0/1's being 1 for missing data in df_data  
**df_data_missing:** summary of df_dataNAN in % of missing data  
**df_taxonomy_info:** summary of observations by available taxonomic level   
**df_taxonomy:** pandas subset of df_data containing only taxonomic info  
**df_filtered:** copy of pandas filtered by the method filterFields  
**filtered_info:** shape of filtered dataset  
**df_location_sample:** randomly sampled dataset from df_filtered  
**observations_map:** folium map object with position of each observation in the sampled dataset  

### Dependencies:

`import pandas as pd`  
`import numpy as np`  
`import folium`  

`from statistics import mean `  
`from IPython.display import Markdown`  
`from opencage.geocoder import OpenCageGeocode`  

`TAXONOMY_COLUMNS = ['Filo', 'Classe', 'Ordem', 'Familia', 'Genero', 'Especie']`  
`LOCATION_COORDINATES = ['Pais', 'Estado/Provincia', 'Municipio', 'Latitude', 'Longitude']`  

`key = '<your-opencagegeocode-key>'`  
`geocoder = OpenCageGeocode(key)`  

`from importlib import reload`  
`import RUBIA; reload(RUBIA)`  

`LOCATION_SAMPLING = 10 # number of locations to check and plot in the map`  

`url = "<your-csv-file-path>"`  


### Methods:

`class getBiodiversity():`

    `def __init__(self, url):`
        `self.url = url # string`
        `self.df_data # pandas dataframe`
        `self.data_info # string with df_data shape`
    
    `def getColumns(self):`
        `self.df_columns # list of strings`
    
    `def checkEmpty(self):`
        `self.df_dataNAN # pandas dataframe of True/False for each df_data`
        `self.df_data_missing # pandas dataframe of key/float_values`

    `def getLastFilled(self, columns):`
        `# return calculated taxonomic_level from TAXONOMY_COLUMN`
    
    `def addTaxonomicLevel(self, col_name):`
        `self.df_data # updated col_name using self.getLastFilled`
        `self.df_taxonomy_info # pandas dataframe of key/int_values`

    `def extractTaxonomy(self, columns):`
        `self.df_taxonomy # pandas subset from df_data`
    
    `def getTaxonomy(self, col_name='taxonomic_level'):`
        `# call self.addTaxonomicLevel`
        `# call self.extractTaxonomy`
    
    `def filterFields(self, columns, values):`
        `self.df_filtered # pandas subset from filtered {columns:values} in pd_data`
        `self.filtered_info # string with df_filtered shape`
    
    `def parseFloat(self, info):`
        `#return float of info`
    
    `def checkGeoInfo(self, components, reported):`
        `# return int number of unmatched geo info between reported and reversed lat/lon calculation`
    
    `def reverseGeocode(self, latlon):`
        `# return pandas series [string of reversed lat/lon calculated adress, int confidence]`
    
    `def setMapZoom(self, coords):`
        `# return int zoom`
    
    `def printMap(self):`
        `self.observations_map # folium map object`
        
    `def checkCoordinates(self, size):`
        `self.df_location_sample # pandas dataframe sampled from df_filtered`


### Callers:

**create a new instance of the class:**  
`biodiversity = RUBIA.getBiodiversity(url)`  

**check for and report statistics about missing data:**  
`biodiversity.checkEmpty()`  

**check for taxonomic available info and add it to the dataframe:**  
`biodiversity.getTaxonomy(col_name='Nível Taxonômico')`  

**apply filters and return a filtered dataframe:**  
`filter_columns = ['Municipio','Filo']`  
`filter_values = [['Vitoria','Niquelândia','Nova Friburgo','Vitoria','Natal'],`  
                `['Mollusca','Annelida','Magnoliophyta']]`  
`biodiversity.filterFields(filter_columns, filter_values)`  

**apply reverse geocode function and plot map of sampled observations:**  
`biodiversity.checkCoordinates(LOCATION_SAMPLING)`  

