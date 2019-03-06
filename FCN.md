**Fully Convolutional Networks** (FCNs) owe their name to their architecture, which is built only from locally connected layers, such as convolution, pooling and upsampling. Note that no dense layer is used in this kind of architecture. This reduces the number of parameters and computation time. Also, the network can work regardless of the original image size, without requiring any fixed number of units at any stage, given that all connections are local. 

![](https://github.com/dsp-uga/team-hasay/blob/master/images/fcn.png)

**Figure :** The FCN end-to-end dense prediction pipeline.

To obtain a segmentation map (output), segmentation networks usually have 2 parts:

•	**Downsampling path:** capture semantic/contextual information\
•	**Upsampling path:** recover spatial information

The **downsampling path** is used to extract and interpret the context (what), while the upsampling path is used to enable precise localization (where). Furthermore, to fully recover the fine-grained spatial information lost in the pooling or downsampling layers, we often use skip connections.

A **skip connection** is a connection that bypasses at least one layer. Here, it is often used to transfer local information by concatenating or summing feature maps from the downsampling path with feature maps from the upsampling path. Merging features from various resolution levels helps combining context information with spatial information.

**References** 

http://deeplearning.net/tutorial/fcn_2D_segm.html

https://meetshah1995.github.io/semantic-segmentation/deep-learning/pytorch/visdom/2017/06/01/semantic-segmentation-over-the-years.html#sec_datasets