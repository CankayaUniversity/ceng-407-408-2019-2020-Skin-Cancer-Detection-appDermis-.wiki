# Literature Review 
    Merve Talakacı
    Elif Başak Koç
    İlayda Selin Türk
    Deniz Çınar
    Çankaya University, Turkey



## Abstract
Skin cancers account for more than 40% of all malignancies all over the world, and the incidence continues to rise. Melanoma is considered the most dangerous type of skin cancer. There is a necessity to make decision support systems to detect it while it is still in early phases. Nevertheless, growing such kind of systems are challenging and complicated subject for researchers. Many Computer Aided- Diagnosis (CAD) systems have been recommended in the past two ten years to increment the correctness of melanoma finding. In this paper, we survey broad the Skin Cancer Detection literature. We identify more than 15 works determined by using PubMed, Google Scholar search tool, IEEE Xplore Digital Library conferences and journals.

 **Keywords**: **Skin Cancer, Mobile Aplication, Classification, Melanoma, Feature Extracion, Segmentation**

## Introduction 
   According to the American Cancer Society [7], the rates of melanoma have been increasing during the last 30 years. For years, different projects and applications have been developed for early detection of skin cancer. Some projects developed as mobile application and some projects are just machine learning algorithms to classify the type of lesion as melanoma or non-melanoma. But no studies done in this field in Turkey. We will develop a mobile application that users can follow up themselves when they think there is a risk of skin cancer.The application will scan the lesion and tell the user if the situation is risky. At the same time, users can create their own archives in the application so, application will tell the difference between the present and the past, it will make comparisons. It won’t make any diagnosis. 
	We have made researches covering the last five years for the steps we will follow while developing our application. We have examined many data sets and tried to find the most useful one. In the rest of this article, we explained which methods work better and which algorithms we should use. Five fundamental steps were mentioned; image acquisition, image pre-processing, image segmentation, feature extraction and image classification.

## Image Acquisition
Image acquisition can be defined as the action of retrieving an image from some source,
generally it can be a camera picture, so it can be passed through whatever processes need to
occur afterward. Performing image acquisition in image processing is always the first step in
the workflow sequence because, without an image, no processing is possible.

## Pre-processing
The main purpose of image pre-processing is to increase readability of images and decrease undesirable distortions such as hair and artifacts. Also pre-processing is used to improve visibility of feature of interest. Therefore, various algorithms enhanced so as to improve performance. 

**Grayscale Conversion**
     
   Grayscale image is 8 bit image and each pixel includes 256 shades of gray combination. Grayscale  images  are more  easy and more faster to process than coloured images[1]. Due to this reason, entire pre-procesing methods are applied on grayscale images. 

**Hair Removal Methods**

* **Median Filter**

     In the literature[1] [4] [5] [14], Median Filter is used to remove hair and noise from an image. One of the non-linear digital filtering technique is median filter. The esential aim is used to improve results of afterward processing tecniques. Median filters works like this; entire image pixels are considered by median filter. It specifies whether or not it is representative of its region and it is replaced region's pixel values with median value. Median filter is the most proper technique for medical images. 

* **DullRazor Software** 

     In the literature[5][16], DullRazor is used by authors. The software uses to aim remove unwanted noise from an image. DullRazor Software consists of 3 steps. 

    1. Noise such as hair is defined by grayscale morphological closing operations. 
    2. It confirms shape of noise pixels and replaced confirmed pixels. Bilinear interpolation is used for this step.
    3. The DullRazor Software smooths replaced noise pixels by adaptive median filter.

**Contrast Enhancement**

   Contrast enhancement is a technique to improve the visualization of images[5]. Original image with low contrast does not give better results so image visibility is increased by contrast enhancement. One of the contrast enhancement algorithm is Contrast Limited Adaptive Histogram Equalization (CLAHE). Contrast Limited Adaptive Histogram Equalization is applied on the image to get a contrast enhanced image, from which accurate features can be derived [14]. Every pixel of image is processed and the image contrast is improved. The output image is highly suitable for other process precisely.

**Other Image Enhancement Methods**

   Gaussian filter [15], is used to reduce noise from an image. Also it used to smooth and blur images. Karhunen-loeve Transformation, Corner Space Transformation and Luminance Transformation [13] and Image Uneven Illumination Correction [16],Corner Detection[16] are used for increase quality of image. 

## Image Segmentation
Segmentation is the process of parting an image into significant specks, like the needed zone is segmented, from that can infer the essential information for upward processing.It simplifies description of an image so it makes easier to analyze.Image segmentation is the operation of partition or gathering an image into several pieces.
* #### Otsu's Method
OTSU algorithm is an automatic threshold election region-based segmentation technique. It is commonly used because of its simplicity and effect and expected in finding the optimum value for the universal threshold.It is based principally over the image histogram, looking at the values of pixel and the zones to segment out, fairly than the image edges. It tries segmenting it by exercising the variance on each of the least classes. The process suits fine with images with two pixels classes, following a bi-modal histogram distribution.[2][4][3][14][9]





## Feature Extraction
The feature extraction phase might be noted as data compression that  extracts extra and disinterested information while protecting suitable information. Features selected in order to the calculation of detected skin moles are based on the information and experimentation regarding to the properties and variations in look among the benign and malignant skin lesions. However, to discover the most necessary and efficent features, it extracts a large number of initial features.
* ####   Gray level co-occurrence matrix (GLCM)
The GLCM is a tabulation of how frequently several combinations of pixel luminance values (grey levels) be formed in a certain pixel pairing of image. Using a two-dimensional gray-level co-occurrence matrix is mostly and widely used in the area of texture analysis for finding the locative dependence of brightness (gray-level) values, that helps to find worthy information about the neighboring pixels in an image. The features extracted based on GLCM are: contrast, energy, homogeneity, correlation along with other statistical parameters such as mean, skewness, and kurtosis[7][10][15][16].

* #### ABCD scale
The ABCD (Asymmetry, Border irregularities, Color variation and Diameter) criteria is used by medical doctors for diagnosing.Every criterias are multiplied with a dedicated weight factor to product Total Dermoscopy Score (TDS). TDS values smaller than 4.75 shows benign melanocytic lesion, values between 4.8 and 5.45 shows a doubtful lesion, and values of 5.45 or larger are extremely possible of melanoma.Formula for TDS: [(A score x 1.3) + (B score x 0.1) + (C score x 0.5) + (D score x 0.5)].


## Classification 
After the feature extraction step, finally, we will use image classification to decide the lesion is cancerous or noncancerous. Last five years, most of the research showed machine learning and deep learning algorithms are the best way to detect skin cancer. After researching, classification algorithms with the highest accuracy value will be used in our mobile application. Every research has a different number of and type of classes. 

* #### Convolutional Neural Networks (CNNs):
Deep learning, particularly the convolutional neural network (CNN), has been widely applied to unravel several issues in computer vision [6]. There are different CNN architectures and they all have different results. AlexNet, GoogLeNet, VGG, ResNet are the most popular ones. Some of these architectures (e.g. GoogLeNet, ResNet) are available as pre-trained models also which were initially trained on approximately 1.28 million natural images from the dataset ImageNet. Thus, architectures can use the weights and biases from these pre-trained models. That is, if we fine-tune all the layers of these models by going on with the backpropagation using our data, they can be applied to our specific classification task, as well. Other architectures as AlexNet and VGGNet are initialized so that their weights and biases are not influenced by visual information which may differ from skin images [17].

* #### Support Vector Machine (SVM): 
SVM is a supervised learning model. SVM is also a binary classification algorithm. Which means, the result can only belong to one of the two classes. In our case, classes will be cancerous and noncancerous.  The purpose of  SVM  is to create hyperplane that separates two classes with a maximum gap between them [1]. Support Vector Machine requires training data in the form of instances called feature vectors and data output instances called labels [2]. Like the other algorithms, data is divided into two parts: training and test. The SVM algorithm is useful for noisy data and big data sets. For better CPU performance with large data sets, we can also use Linear SVM. In some cases, SVM is biased toward the class with a greater population [16]. 


  
## Conclusion

   We identify more than 15 works in this literature review and we selected "top papers" as shown in table. According to the table, these algorithms and methods are highly convenient to use for detection of skin cancer.    

| **Reference** | **Pre-Processing Methods** | **Feature Extraction** | **Classification** | **Accuracy**|
| --- | --- | --- | --- | --- |
|[1]|Median Filter|GLCM|SVM| 95%|
[14]|Clahe&Median Filter|GLCM|SVM| 90.44%|
[7] |Resizing|GLCM|ANN|88%|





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

   **[7]** Santosh Achakanallı, G. Sadashivappa “Statistical Analysis Of Skin Cancer Image”
International Journal of Electronics and Communication Engineering (IJECE), Vol. 3,
Issue 3, 2014

   **[8]** Shivangi Jain, Vandana jagtap, Nitin Pise “Computer Aided Melanoma Skin Cancer
Detection Using Image Processing”, International Conference on Intelligent Computing,
Communication &amp; Convergence (ICCC), 2015

   **[9]** Omar Abuzaghleh, Buket D. Barkana and Miad Faezipour “Automated Skin Lesion
Analysis Based on Color and Shape Geometry Feature Set for Melanoma Early
Detection and Prevention”, IEEE, 2014

   **[10]** Miss Pooja Koli, Prof. S. S. Ingaleshwar, Nagraj V. Dharwadkar ”Computer Aided
Melanoma Detection Using GLCM matrix Analysis”, International Conference on
Advancements in Computing &amp; Management (ICACM) ,2019

   **[11]** A.P. Kassianos, J.D. Emery, P. Murchie and F.M. Walter “Smartphone Applications
For Melanoma Detection By Community, Patient And Generalist Clinician Users: A
Review”, British Journal of Dermatology (2015) 172, 2015

   **[12]** T. Maier, D. Kulichova, K. Schotten, R. Astrid, T. Ruzicka, C. Berking, A. Udrea
“Accuracy of a Smartphone Application Using Fractal Image Analysis of Pigmented
Moles Compared to Clinical Diagnosis and Histological Result”,European Academy of
Dermatology and Venereology(JEADV), 2014

   **[13]** N. Durga Rao et al. Int. Journal of Engineering Research and Application,’’Skin
Cancer Detection’’ 2016

   **[14]** Novel Approaches for Diagnosing Melanoma Skin Lesions Through Supervised and
Deep Learning Algorithms (J. Premaladha &amp; K. S. Ravichandran), 2016

   **[15]** Computer-Aided Diagnosis of Micro-Malignant Melanoma Lesions Applying Support
Vector Machines (Joanna Jaworek-Korjakowska), 2016

   **[16]** Melanoma Recognition in Dermoscopy Images Using Lesion’s Peripheral Region Information (Neda Zamani Tajeddin , Babak Mohammadzadeh Asl), 2018

   **[17]** Skin lesion classification with ensembles of deep convolutional neural networks (Balazs Harangi), 2018


