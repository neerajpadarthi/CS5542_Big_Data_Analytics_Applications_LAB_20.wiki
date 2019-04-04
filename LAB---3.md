### ``Image Caption Generator.``
### ``Name : Neeraj Padarthi``
### ``Class ID: 20``
### ``LAB: 3``

# Objective

# Image Caption Generator

* Create your own Show and Tell Model using your dataset. (Describe why did you choose the dataset for creating the model) 
* Generate captions for your own dataset using the show and Tell model.
* Report your accuracy in BLEU, CIDER, METEOR and ROGUE measures. 

# Data Analytics based on Unsupervised Learning

* Perform analytics on your own dataset using a machine learning and Deep Learning based Unsupervised Learning

# Creating Show and Tell Model

## Extract Features 

* Dataset images are feed into this model(VGG MODEL) to extract the image features from it.
* Over here we have removed the last layer to capture the features. Hence to avoid the classification in the last layer.
* Once the features are extracted we have saved it as Features.pkl

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/featureExtraction.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/featureExtraction1.png)


## Preprocessing the data()

* Downloaded the SBU DataSet.
* Merging the two Input files into Pandas Data Frame columns(Captions Name, Image Links)
* Each Column data is respective to the 2 text files from the SBU Dataset.
* Performed using strip at new line and append to a list.
* Pandas Data Frame is created on the top the two lists respectively.
* Search is performed to get the corresponding Image data.
* Logic implemented was created a DF with WRT keywords and finally all the Search DF's are merged into a new DF
* Searched with Sign, Exit, Mile and Route keywords.
* Once the data is fetched, iterated the records and downloaded the images for the keys.
* Used counter for image names.
* Once the keywords are fetched, I have a created a new CSV which contains the respective counter ID and the caption. 
* Over here I have taken 720 images, splitted into train(600) and test(120)set. THe test and train set contains only the image names which is the ID column from the caption's csv. Also, Kmeans clustering also requires the captions, so iterated over the ID and captions togenerate the train, test and caption text files. 

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/Import%20Statements.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/TextToPandas.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/Tokenization%20%26%20Lemmintize.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab2/Documentation/downloading_images.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab2/Documentation/SBTcaptions.png)
) 

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/generateFiles.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/description.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/train.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/test.png)
