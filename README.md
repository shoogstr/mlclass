"""
Welcome to the GitHub repository for my ML class final project!

Included in this repo is apoeproject.ipynb, which is a Jupyter notebook written in python. 
You will have to have numpy, pandas, matplotlib, scikitlearn, and spicy installed on your device to successfully run this notebook.
You will also need to download this apoE genotype data package: https://lightbluetitan.github.io/neurodatasets/reference/AD_biomarkers_tbl_df.html?q=ad#ref-usage
Once you have downloaded this package, find the R data file and convert it to a csv file. 
The file loading in this Jupyter notebook requires the file is a csv file. 
I named mine AD_biomarkers.csv, but change the pd.read_csv() line to whatever name you choose for the csv data file.

The first section of the notebook loads in packages, loads in the data, and cleans the data. 
You will notice that subjects with genotypes other than 4 and 5 (E3E3 and E3E4) are dropped.
This is because these genotypes make up the vast majority of the dataset.
The following two sections split test/training data and train and test separate SGD softmax classification functions on amyloid-beta and then tau data.
The final section performs an ANOVA on the accuracy data throughout testing between the two models.

If you have any questions, please don't hesitate to contact me at shoogstr@iu.edu. Happy coding!


"""
