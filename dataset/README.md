# UNSW-NB15 Dataset

Official dataset source:
https://research.unsw.edu.au/projects/unsw-nb15-dataset

This folder contains the prepared training and testing CSV files, taken
unchanged from the official source:

- UNSW_NB15_training-set.csv (175,341 rows, about 32 MB)
- UNSW_NB15_testing-set.csv (82,332 rows, about 15 MB)

The files are committed to the repository so the notebooks can run in
Google Colab or Kaggle without a separate download. When a notebook does
not find this folder locally, it reads the same files from GitHub:

https://raw.githubusercontent.com/Jap-Sidhu/NetThreat/main/dataset/UNSW_NB15_training-set.csv
https://raw.githubusercontent.com/Jap-Sidhu/NetThreat/main/dataset/UNSW_NB15_testing-set.csv

Preserve the original files without modifying them. Keep the training
and testing partitions separate.
