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

## Image Acquisition
Image acquisition can be defined as the action of retrieving an image from some source,
generally it can be a camera picture, so it can be passed through whatever processes need to
occur afterward. Performing image acquisition in image processing is always the first step in
the workflow sequence because, without an image, no processing is possible.

## Pre-processing
The main purpose of image pre-processing is to increase readability of images and decrease
undesirable distortions such as hair and artifacts. Also pre-processing is used to improve
visibility of feature of interest. Therefore, various algorithms enhanced so as to improve
performance.
In the literature, according to Jana et al. [5] one of the most prefered techniques is Median
Filter. Median Filter is used to remove hair and noise from an image. Also sharpening filter
and Dull Razor Software is used at pre-processing step.
In 2017, Ansari et al. [1] proposed steps for image pre-processing. Pre-processing consists of
three essential part such as gray scale conversion, noise removal and image enhancement.
Gray Scale conversion converts RGB image to grayscale image because gray scale images are
convenient to process than RGB images. In their proposed system, Median Filter is used for
hair removal. Contrast enhancement used to get better quality for image enhancement part.
Following the same idea Alquran et al. [2] proposed to convert RGB to gray image and some
images are not homogeneous so contrast enhancement and histogram modification are
proposed. The Authors used Median Filter for noise filtering.
In 2017, Dubal et al. [3] proposed a different technique which is called Homographic Filter
after the image converted grayscale. After that image is passed through a median filter to
remove noise. Hat Filter is used to remove any existence of hair. Authors applied on a set of
463 images.
Victor et al. [4] used median filter and histogram equalization for improve contrast in
images.
Recently, in 2019, Mohamed et al. [6] used 600 dermoscopic images. Pre-processing step
involves three part. Mean subtraction, image normalization and image cropping &amp; resizing
sothe images are enlarged using a convolutional neural network with 14 layers. The authors
obtained 97.8% of accuracy.
In 2015, Shivangi Jain et aI used gamma correction for image processing technique. The
inputs can be camera or mobile camera photos. So it needs to be pre-processed. The pre-
processing includes the image resizing and contrast and brightness adjustment. This is used
for in order to compensate the non-uniform illumination in the image.
In 2014, Santosh Achakanalli and G. Sadashivappa proposed using improvement of the
image data that suppresses unwanted distortions or enhances some image features
important for further processing. First, image resizing to adjust images to Fixed scale
(512*512). After that, converting images from RGB to grey level where the features are
based on grey level co-occurrence matrix.
In 2019, Miss Pooja Koli et aI proposed modifying the brightness and contrast for
enhancement of the image in the first step of pre-processing.The changing behaviour in the
luminance or color that pointed the object makes this is unique and distinct is nothing but
the contrast in the image pixel. The sensitivity of the image pixel produced as a result of

luminance on the visual mark can be described as brightness.[4] In the process of the image
pre-processing a bright pixel is marked by the higher value.[ilayda 4]
In 2016 N. Durga Rao et al.[13] using color space transformation, contrast enhancement,
artifact removal.The resulting RGB (red-green-blue) color image is often turned to a scalar
image.For color space transformation there are some methods thtüe can be done like,
keeping only the blue channel (lesions are more certain in this channel),implementing the
luminance transformation,implementing the Karhunen-Loéve (KL) transformation and
holding the channel with maximum variance.
The CLAHE [14] preprocessing method recommended by, is an improvised method of
Adaptive Histogram Equalization (AHE), especially intended to preprocess the medical
images. It is performed on the image to take a contrast improved image, from that full
features can be reproduced. It processes each tile of the image and improves the contrast of
each tile of the image.Therefore, the output will be more exact than increasing the contrast
of whole image.
It is consisting black frame removal, fixing of the air bubbles, and black hair inpainting. The
black frame is perceived on the base of the lightness ingredient value in the HSL color area.
For the fixing of air bubbles and light hairs it is using the Gaussian filter. The taking of thick
black hair, dermoscopic RGB image is being transformed to grayscale with the NTSC 1953
standard.[15]
In 2018, Joanna Jaworek-Korjakowska first removed the black frame and second removed
the hair. Second step is hair removal algorithm which comprises two parts: hair detection
and inpainting . Neda Zamani Tajeddin et al. , divide preprocessing 4 different tasks: channel
selection, hair and ruler marker (hair removal), eliminating dark corner effect (corner
detection), and image uneven illumination correction. DullRazor filter was used for detection
and inpainting of hair. Balazs Harangi et al. [basak3], added a data augmentation step to
preprocessing. Data augmentation consists different transformations: cropping random
samples from images, horizontal flipping, rotating images with different angles. Using these
transformations, they generated 14.300 images from the originally provided 2000 training
ones[basak3]. Pedro Pedrosa Rebouças Filho et al. , applied lesion mask to images. Also, they
said that different skin tones has a negative influence on the result. So, they also applied
normalization. Skin normalization steps shown as: noise detection, noise removal, mask
crop, skin suavization.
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

   **[8]** Uzma Bano Ansari, Tanuja Sarode “Skin Cancer Detection Using Image Processing”,
International Research Journal of Engineering and Technology , Vol. 4, Issue 4, April 2017.

   **[9]** Hiam Alquran, Isam Abu Qasmieh , et al. “The Melanoma Skin Cancer Detection and
Classification using Support Vector Machine”, 2017 IEEE Jordan Conference on Applied
Electrical Engineering and Computing Technologies, 2017

   **[10]** Pratik Dubal, Sankirtan Bhatt, Chaitanya Joglekar and Dr. Sonali Patil “Skin Cancer
Detection and Classification”, 2017 6th International Conference on Electrical Engineering
Informatics, 2017

   **[11]** Akila Victor and Muhammad Rukunuddin Ghalib “Automatic Detection and Classification
of Skin Cancer”,International Journal of Intelligent Engineering and Systems, June 2017

   **[12]** Enakshi Jana, Dr.Ravi Subban , S. Saraswathi “Research on Skin Cancer Cell
Detection using Image Processing”, 2017 IEEE International Conference on
Computational Intelligence and Computing Research (ICCIC), 2017

   **[13]** Abeer Mohamed, Wael A.Mohamed, and Abdel Halim Zekry “Deep Learning Can
Improve Early Skin Cancer Detection”, INTL JOURNAL OF ELECTRONICS AND
TELECOMMUNICATIONS, 2019, VOL. 65, NO. 3, PP. 507-512

   **[14]** Santosh Achakanallı, G. Sadashivappa “Statistical Analysis Of Skin Cancer Image”
International Journal of Electronics and Communication Engineering (IJECE), Vol. 3,
Issue 3, 2014

   **[15]** Shivangi Jain, Vandana jagtap, Nitin Pise “Computer Aided Melanoma Skin Cancer
Detection Using Image Processing”, International Conference on Intelligent Computing,
Communication &amp; Convergence (ICCC), 2015

   **[16]** Omar Abuzaghleh, Buket D. Barkana and Miad Faezipour “Automated Skin Lesion
Analysis Based on Color and Shape Geometry Feature Set for Melanoma Early
Detection and Prevention”, IEEE, 2014

   **[17]** Miss Pooja Koli, Prof. S. S. Ingaleshwar, Nagraj V. Dharwadkar ”Computer Aided
Melanoma Detection Using GLCM matrix Analysis”, International Conference on
Advancements in Computing &amp; Management (ICACM) ,2019

   **[18]** A.P. Kassianos, J.D. Emery, P. Murchie and F.M. Walter “Smartphone Applications
For Melanoma Detection By Community, Patient And Generalist Clinician Users: A
Review”, British Journal of Dermatology (2015) 172, 2015

   **[19]** T. Maier, D. Kulichova, K. Schotten, R. Astrid, T. Ruzicka, C. Berking, A. Udrea
“Accuracy of a Smartphone Application Using Fractal Image Analysis of Pigmented
Moles Compared to Clinical Diagnosis and Histological Result”,European Academy of
Dermatology and Venereology(JEADV), 2014

   **[20]** N. Durga Rao et al. Int. Journal of Engineering Research and Application,’’Skin
Cancer Detection’’ 2016

   **[21]** Novel Approaches for Diagnosing Melanoma Skin Lesions Through Supervised and
Deep Learning Algorithms (J. Premaladha &amp; K. S. Ravichandran), 2016

   **[22]** Computer-Aided Diagnosis of Micro-Malignant Melanoma Lesions Applying Support
Vector Machines (Joanna Jaworek-Korjakowska), 2016