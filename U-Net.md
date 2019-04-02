The **U-Net architecture** is built upon the Fully Convolutional Network and modified in a way that it yields better segmentation in medical imaging. U-net is symmetric and the skip connections between the downsampling path and the upsampling path apply a concatenation operator. These skip connections intend to provide local information to the global information while upsampling. Because of its symmetry, the network has a large number of feature maps in the upsampling path, which allows to transfer information. 

The U-Net owes its name to its symmetric shape, which is different from other FCN variants.

**U-Net architecture is separated in 3 parts:**

•	1. The contracting/downsampling path\
•	2. Bottleneck\
•	3. The expanding/upsampling path

![](https://raw.githubusercontent.com/dsp-uga/team-hasay/master/images/unet.jpg)

**Contracting/downsampling path**

The contracting path is composed of 4 blocks. Each block is composed of

•	3x3 Convolution Layer + activation function (with batch normalization)\
•	3x3 Convolution Layer + activation function (with batch normalization)\
•	2x2 Max Pooling

Note that the number of feature maps doubles at each pooling, starting with 64 feature maps for the first block, 128 for the second, and so on. The purpose of this contracting path is to capture the context of the input image in order to be able to do segmentation. This coarse contextual information will then be transferred to the upsampling path by means of skip connections.

**Bottleneck**

This part of the network is between the contracting and expanding paths. The bottleneck is built from simply 2 convolutional layers (with batch normalization), with dropout.

**Expanding/upsampling path**

The expanding path is also composed of 4 blocks. Each of these blocks is composed of

•	Deconvolution layer with stride 2\
•	Concatenation with the corresponding cropped feature map from the contracting path\
•	3x3 Convolution layer + activation function (with batch normalization)\
•	3x3 Convolution layer + activation function (with batch normalization)

The purpose of this expanding path is to enable precise localization combined with contextual information from the contracting path.

**References**
 
http://deeplearning.net/tutorial/unet.html 



