# Semantic-segmentation-tasks-on-the-multispectral-images
In this I will be working on the multispectral images which contains satellite images with corresponding labels for semantic segmentation tasks.

**Data Description**

In this project, there are three set of files presented:

1. x_train: The main training data comprising of 1713 multispectral images.
2. y_train: The corresponding masked images; ground truth for the above training data samples.
3. x_test: The test data of 183 multispectral images. The objective is to be come up with a semantic segmentation model where the corresponding pixel is classified based on the label of interest. In short, the input is a multispectral image, and the output is a segmented mask corresponding to the particular label.

Each example in the dataset contains the following: 
• image: Multi-spectral satellite image as a 3D array with shape [16, H, W] – 16 spectral channels for a given image. – Values are float32 type, in the range [-3, 3] – Height and width of the corresponding image. 
• label: Corresponding label/mask as a 2D array with shape [H, W] – Values are uint8 type, typically binary (0 or 1) 
• i: Spatial coordinate i (int32) 
• j: Spatial coordinate j (int32) 
• start time: Start time of the satellite observation (string) 
• end time: End time of the satellite observation (string) 
• ind: Index within the original data array (int32) 
• size: Resolution size of the image (int32)

**Evaluation**

The metric used for evaluation is the mean Intersection over Union (mIoU).   

## 📓 View Complete Jupyter Notebook

GitHub may not render the notebook directly due to an unverified reason.

👉 [Click Here to View Notebook with Outputs](https://nbviewer.org/github/aniketpanda13/Semantic-segmentation-tasks-on-the-multispectral-images/blob/main/code.ipynb)
