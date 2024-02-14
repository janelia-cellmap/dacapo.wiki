# What is DaCapo?
DaCapo is a framework for toolset for easily accessing established machine learning approaches to help identify objects e.g., organelles) in large, multi-dimensional images. It's goal is to bring the power of machine learning tools to all biologists, regardless of how much (or little) experience they have using these techniques.

## How DaCapo works

DaCapo helps you configure and train established machine learning models to identify and label different objects in three-dimensional images. After a training run, DaCapo help you identify the best learningn model for your task, which you can then use to process your entire dataset.

![DaCapo map](https://github.com/janelia-cellmap/dacapo/blob/images/dacapo_git_map%20copy.png?raw=true)

For DaCapo to help you, you first need to: 
1. Configure Data Splits, to tell DaCapo where to find your data.
2. Configure the Architecture of the model you want to use, or tell DaCapo which pre-configured architecture to use.
3. Configure Tasks to tel DaCapo what you want your model to do, e.g., identify all the mitochondria in a 3D image.
4. Configure the Run, telling DaCapo how long you want to traing the model, how often you want to validate the model, etc.

The output of the run includes the loss and validation scores for each validation step, so you can choose which iteration to use for processing your entire set.









