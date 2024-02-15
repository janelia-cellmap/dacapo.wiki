# What you need before you start using DaCapo
## Data
DaCapo trains machine learning models to identify objects in 2D and 3D images collected with light or electron microscopy. 

### File Types
The following file types are supported:

### Data Classes
In order to train and validate the model, you have to tell it what the "**ground truth**" (right answer) is for some fraction of the data. Thus, you have to begin by annotating small crops of the **raw data**.

Two pairings of raw and ground truth data are needed:
* **Training data**: used for initial training of the model
* **Validation data**: used to verity that your model has not simply memorized the training set

## Hardware Requirements
We recommend your hardware meets the following specifications:

## Software Requirements
We suggest you create a separate conda environment on your computer for using DaCapo. This helps ensure that you use the proper versions of software, etc.



**Python**: DaCapo is written in Python and you tell it what to do usingn Puthon scripts. This user guide aims to tell you what you need to do in Python, even if you have never used this programming language before.

**DaCapo**
[Installation and Setup Instructions](https://github.com/janelia-cellmap/dacapo/blob/main/README.md#installation-and-setup)

## Recommended but optional software
**Mongo**: We encourage you save the data created during your DaCapo run (e.g., loss and validation data) to a mongo database. This will allow you to quickly fetch specific scores from a range of experiments for comparison. 

Note: this option requires some set up: you need a mongodb accessible and you need to configure DaCapo to know where to find it. 

If you just want to get started quickly, you can saveall data to disk.
