# Literature Review 
    Merve Talakacı
    Elif Başak Koç
    İlayda Selin Türk
    Deniz Çınar
    Çankaya University, Turkey



## Abstract
Skin cancers account for more than 40% of all malignancies all over the world, and the incidence continues to rise. Melanoma is considered the most dangerous type of skin cancer. There is a necessity to make decision support systems to detect it while it is still in early phases. Nevertheless, growing such kind of systems are challenging and complicated subject for researchers. Many Computer Aided- Diagnosis (CAD) systems have been recommended in the past two ten years to increment the correctness of melanoma finding. In this paper, we survey broad the Skin Cancer Detection literature. We identify more than 20 works determined by using PubMed, Google Scholar search tool, IEEE Xplore Digital Library conferences and journals.

 **Keywords**: **Skin Cancer, Mobile Aplication**

## Introduction 
   According to the American Cancer Society [7], the rates of melanoma have been increasing during the last 30 years. For years, different projects and applications have been developed for early detection of skin cancer. Some projects developed as mobile application and some projects are just machine learning algorithms to classify the type of lesion as melanoma or non-melanoma. But no studies done in this field in Turkey. We will develop a mobile application that users can follow up themselves when they think there is a risk of skin cancer.The application will scan the lesion and tell the user if the situation is risky. At the same time, users can create their own archives in the application so, application will tell the difference between the present and the past, it will make comparisons. It won’t make any diagnosis. 
	We have made researches covering the last five years for the steps we will follow while developing our application. We have examined many data sets and tried to find the most useful one. In the rest of this article, we explained which methods work better and which algorithms we should use. Five fundamental steps were mentioned; image acquisition, image pre-processing, image segmentation, feature extraction and image classification.

## Pre-processing
## Segmentation 
Image segmentation aims to remove region of interest from image. Therefore, segmentation simplify description of an image so it makes easier to analyze. 
In 2017, Ansari et al. [1], used gray level of image and calculated histogram of image by using maximum entropy thresholding. After that they obtained binary image. The authors used 20 sample images. Alquran et al. [2], used Otsu thresholding for segmentation. After that they applied image filling, image opening, converting extracted region to gray level, and histogram equalization. Image filling is used for removing background pixels from inside the detected object. Image opening removed the extra background pixels and extracted region converted to a gray level image and image of histogram is calculated. According to Jana et al. [5] compared 2 methods for segmentation, k-Means Clustering and ROI (Region of Interest) Clustering. The comparison shows that segmentation algorithm enhance performance of classification part. In the literature, Dubal et al. [3] and Victor et al. [4], used Otsu thresholding on dataset. Image segmentation is the operation of partition or gathering an image into several pieces. In N. Durga Rao et al.[13] NOS technique  is particularly used to discrete the foreground from the background. The filtered image is standardized using Local–global Block Analysis to extract factor illumination It is then segmented using Otsu’s Segmentation. The pixels with density rate larger than the fixed threshold are changed by 1 and the remainders are changed with 0.The region-growing algorithm searches for set of pixels that have alike densities.The primary benefit of the region-growing algorithm is that it is capable of right segmenting regions that have the similar features and are spatially separated. the purpose of the skin lesion segmentation, pick one seed that is placed within the left corner, on the healthy skin. It gives  the accuracy which  will discrete the homogeneous background from the skin mole. The area is iteratively expanded by comparing all unallocated neighboring pixels to the region.The region-growing process be formed of selecting a seed from the group, investigating all 4- bonded neighbors of this seed, andmerging suitable neighbors to the seed. The seed is then extracted and all merged neighbors are join together to the seed group. The region-growing operation proceeds till the seed set is blank.Nidhalet al.  The recommended approach is using Wiener filter to extract noise like hair off the original image afterwards, used thresholding to segment the skin cancer region off the total image. Testing this process is ensured by comparing the outcome of segmentation of this approximation by the one completed with specialist in medical field and measures the breadth among these two outcome by using HM and TDR gives great accuracy with 96.32%.
In 2015,   Omar Abuzaghleh et aI used gray scale image for converting the RGB dermoscopy image . Then, they created a two dimensional filter of the Gaussian low pass filter type for filtering the image . A global threshold was computed that can be used to convert an intensity image to a binary image with Otsu's method.
Shivangi Jain et aI used proposed automatic thresholding and masking operation in R,G and B planes for image segmentation. Otsu12 used for automatic thresholding proposed. Binary masks for each plane are obtained and then combined to produce a final lesion mask. There are used 3-plane masking procedure to increase segmentation accuracy. Then edge detection is applied to further segmentation. The segmented image which includes biggest blob obtained contains only the skin lesion.
Miss Pooja Koli et aI used K-means clustering algorithm for the segmentation of the image.
SANTOSH ACHAKANALLI et al define Image segmentation as the process of partitioning a digital image into multiple segments (sets of pixels). The goal of segmentation is to simplify and/or change the representation of an image into something that is more meaningful and easier to analyze.[15][16]. Image segmentation is the process of assigning a label to every pixel in an image such that pixels with the same label share certain visual characteristics, using thresholding method for segmentation.
In 2018, Neda Zamani Tajeddin et al. , used two main steps: construction of an initial mask and propagating the initial mask toward lesion boundary. For the second step Otsu’s method applied.

## Feature Extraction 
## Classification 
After the feature extraction step, finally, we will use image classification to decide the lesion is cancerous or noncancerous. Last five years, most of the resarches showed machine learning and deep learning algorithms are the best way to detect skin cancer. After researching, classification algorithms with the highest accuracy value will be used in our mobile application.
* #### Convolutional Neural Networks (CNNs):
There are different CNN Models and they all have different results. AlexNet, GoogLeNet, VGG, ResNet are the most popular ones. 


  
## Conclusion
## References

   **[1]** Uzma Bano Ansari, Tanuja Sarode “Skin Cancer Detection Using Image Processing”,
International Research Journal of Engineering and Technology , Vol. 4, Issue 4, April 2017.

   **[2]** Hiam Alquran, Isam Abu Qasmieh , et al. “The Melanoma Skin Cancer Detection and
Classification using Support Vector Machine”, 2017 IEEE Jordan Conference on Applied
Electrical Engineering and Computing Technologies, 2017

   **[3]** Pratik Dubal, Sankirtan Bhatt, Chaitanya Joglekar and Dr. Sonali Patil “Skin Cancer
Detection and Classification”, 2017 6th International Conference on Electrical Engineering
Informatics, 2017

   **[4]** Akila Victor and Muhammad Rukunuddin Ghalib “Automatic Detection and Classification
of Skin Cancer”,International Journal of Intelligent Engineering and Systems, June 2017

   **[5]** Enakshi Jana, Dr.Ravi Subban , S. Saraswathi “Research on Skin Cancer Cell
Detection using Image Processing”, 2017 IEEE International Conference on
Computational Intelligence and Computing Research (ICCIC), 2017

   **[6]** Abeer Mohamed, Wael A.Mohamed, and Abdel Halim Zekry “Deep Learning Can
Improve Early Skin Cancer Detection”, INTL JOURNAL OF ELECTRONICS AND
TELECOMMUNICATIONS, 2019, VOL. 65, NO. 3, PP. 507-512

   **[7]** “American Cancer Society,” 2018. [Online]. Available: https://www.cancer.org/cancer/ melanoma-skin-cancer/about/key-statistics.html 