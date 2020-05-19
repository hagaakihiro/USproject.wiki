Welcome to the USproject wiki!

1. Put the directories including image data at the same directory.
Default directories are shown below,
###
list_foldername = ["pickup10_2018_N/","pickup10_2018_LAD/","pickup10_2018_LCX/","pickup10_2018_RCA/"]
list_foldername2 = ["pickup10_2018Data2_N/","pickup10_2018Data2_LAD/","pickup10_2018Data2_LCX/","pickup10_2018Data2_RCA/"]
list_foldername3 = ["pickup10_AI-AMED/"]
###
2. Run python3 wallmotion_3DCNN_2classes_short_checked.py 

For data loading, you can use "loading_usimage"
In this program, three databases (Data, Data2, Data_AI-AMED) are loaded.
"Data" is split by train, validation and test datasets.
"Data2" is used as train dataset.
"Data_AI-AMED" is split by train and test datasets.
Then, 5-fold cross validation is performed. 



 