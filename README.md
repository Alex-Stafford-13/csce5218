This repository constitutes my final project submission for CSCE 5218 - Deep Learning.
Within this repository contains all code needed to run the experiment.

Stafford_projectcode.ipynb is a Python Notebook that contains the source code for the project as well as the live-demo.

The dataset used for this project is too large to be uploaded to GitHub. It is the TFRecord shard catalog
of AstroNet. This can be found in a public, open-source Google Drive. Link:
https://drive.google.com/drive/folders/1Gw-o7sgWC1Y_mlaehN85qH5XC161EHSE

Code was executed in a standard Google Colab environment using Python 3 CPU runtime. 

Necessary modules:
* glob
* os
* sys
* time
* Matplotlib
* NumPy
* Pandas
* Seaborn
* sklearn
* TensorFlow (Keras)

HOW TO RUN:
1. Upload Stafford_projectcode.ipynb to a Google Colab Python 3 environment.
2. Download all 10 record shards from the shared Google Drive (https://drive.google.com/drive/folders/1Gw-o7sgWC1Y_mlaehN85qH5XC161EHSE):
  * train-00000-of-00008
  * train-00001-of-00008
  * train-00002-of-00008
  * train-00003-of-00008
  * train-00004-of-00008
  * train-00005-of-00008
  * train-00006-of-00008
  * train-00007-of-00008
  * val-00000-of-00001
  * test-00000-of-00001
  * NOTE: DO NOT CHANGE THE NAMES OF THESE FILES
3. Upload ALL files to the Google Colab environment.
4. Run all cells.

This concludes the information necessary to reproduce the study.
