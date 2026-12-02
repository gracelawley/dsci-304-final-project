# Draft \#2

A compressed R Project folder (.zip) that contains the following:


1. `00_process-data.R`
    - Put all of the code you have for reading in and doing the initial processing of your data into this R script.
    - You should already have most of this code in your `01_eda.qmd` file. You can leave that file as is. Just copy-paste and organize the portions related to processing your data into this new script.
    - Your R script should save your processed data as either a CSV or an RDS file inside of the `data/processed` folder in your project. You can have more than one processed data file if that makes sense for your project. 
1. `02_analysis.qmd`
    - A Quarto document containing your statistical analysis.
    - At a minimum, this should include:
       - A data frame of summary statistics describing your sample and columns you will be using
       - At least x1 visualization as part of your EDA
       - At least x2 simple regression models + interpretation
       - At least x2 multivariate regression models + interpretation
    - Consider saving the output of your models as RDS objects, especially if the models take a long time to fit.
1. `02_analysis.html`
    - Rendered html version of `02_analysis.qmd`
    - Make sure to include the html document option `embed-resources: true` in your YAML header so there is not an accompanying `*_files` folder.
1. Please also include the following files:
    - `data/`
    - `01_eda.qmd`
    - `01_eda.html`
    - **All other files inside of your project folder, such as the actual `.Rproj` file**
    - Note: If your data files are very large, you can omit the raw files and only upload the processed ones.
