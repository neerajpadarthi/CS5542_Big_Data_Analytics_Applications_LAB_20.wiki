### ``Image segmentation and Caption Generator.``
### ``Name : Neeraj Padarthi``
### ``Class ID: 20``
### ``LAB: 4``

# Objective

* Creating image segmentation using clustering.  
* Create your own Show and Tell Model using your dataset. (Describe why did you choose the dataset for creating the model)
* Generate captions for your own dataset using the show and Tell model.
* Report your accuracy in BLEU and ROGUE measures.
* Checking the accuracy before and the image segmentation 

# Image Segmentation 

* We have performed the image segmentation based on the clustering.
* Basically, clustering is a concept of dividing the data groups from the data set into similar groups of data, so that the data points are similar to the data points in that group than those in the other group.
* K-Means clustering is used on the images.
* Firstly, we will assign k initial clusters.
* Next we will randomly assign each data point to each of the k clusters.
* Now we would be calculating the centers of these clusters.
* We need to calculate the distance from the center of each cluster.
* Based on this distance, the points are re-assigned to the nearest cluster.
* Finally, we would be calculating the center from the newly formed clusters.

# Image Segmentation - approach 

* Importing the necessary libraries such as sklearn(for instantiating the K-Means clustering), glob(for file name pattern matching - reading the images from directories) and matplotlib(for reading and saving the images).
* We would be dividing the images by 255 to bring the pixel values to between 0 and 1
* As it is 3-dimensional images, for K-Means clustering we would be converting the images into a 2-dimensional array whose shape will be in (length*width, channel)
* Once it is converted into 2-dimensional images we would fit k-means algorithm on the reshaped array of elements.
* we have used 2 functions with K-Means clustering which are cluster_centers_function, and labels_function.
* The cluster_centers_function of k-means is used to return the cluster centers
* labels_ function will return the label for each pixel.  
      
![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab4/Documentation/segmwntation.png)

# Image1 
![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab4/Documentation/711.jpg)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab4/Documentation/711.png)

# Image2

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab4/Documentation/715.jpg) 

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab4/Documentation/715.png)

# Image3

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab4/Documentation/cars.jpg)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab4/Documentation/cars.png)


# Creating Show and tell Model(Lab3 Continuation) 

## Extract Features 

* Dataset images are feed into this model(VGG MODEL) to extract the image features from it.
* Over here we have removed the last layer to capture the features. Hence to avoid the classification in the last layer.
* Once the features are extracted we have saved it as Features.pkl

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/featureExtraction.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/featureExtraction1.png)


## Preprocessing the data

* Downloaded the SBU DataSet.
* Merging the two Input files into Pandas Data Frame columns(Captions Name, Image Links)
* Each Column data is respective to the 2 text files from the SBU Dataset.
* Performed using strip at the new line and append to a list.
* Pandas Data Frame is created on the top the two lists respectively.
* Search is performed to get the corresponding Image data.
* Logic implemented was created a DF with WRT keywords and finally all the Search DF's are merged into a new DF
* Searched with Sign, Exit, Mile and Route keywords.
* Once the data is fetched, iterated the records and downloaded the images for the keys.
* Used counter for image names.
* Once the keywords are fetched, I have a created a new CSV which contains the respective counter ID and the caption. 
* Over here I have taken 720 images, split into the train(600) and test(120)set. THe test and train set contains only the image names which are the ID column from the caption's CSV. Also, K-means clustering also requires the captions, so iterated over the ID and captions to generate the train, test, and caption text files. 

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab2/Documentation/SBTcaptions.png)
) 

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/Import%20Statements.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/TextToPandas.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/Tokenization%20%26%20Lemmintize.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab2/Documentation/downloading_images.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/generateFiles.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/description.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/train.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/test.png)

## Model

* It mainly consists of 3 steps which are:-
1. Preprocessing Model.
2. Defining the Model.
3. Fitting the Model.

* Preprocessing Data
1. Firstly, we will load the descritption.txt, train images, and features.pkl so that we can use it in fitting the model.
2. Now we will train the model on the training data set's images and the caption through which we would be deciding the best model to fit.
3. Basically, the generation of the words is based on the previous word that has generated. We will be using the strings startseq and endseq. These tokens between the start and end sequence are added to the loaded descriptions.
4. To_lines and tokenizer are used in converting the dictionary of descriptions into a list of strings.
5. Overall the training process is followed as splitting the description into words. The model is trained on one word and the photo and it generates the next word. Now, the first two words of the description will be provided to the model as input with the image to generate the next word. This is how the model will be trained. Generation of the words stops with the end sequence.
6. The model will now output a prediction as a probability distribution over other words in the dictionary. output data is encoded using one-hot

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/loadData.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/loadSet.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/sequence.png)


* Defining the Model

1. Basically, it requires the feature extractor model and sequence processor, model 
2. Feature extractor model requires input photo features of a vector of 4096 elements. 
2. Sequence processor model needs input sequences with a predefined length which is fed to embedding layer and next by an LSTM layer with 256 memory units.
3. Above 2 models produce 256 element vector and we have avoided the overfitting by giving 50% dropout layer. 
4. Finally, the decoded model combines both using an addition operation and fed to a dense 256 neuron layer that can predict the entire output vocabulary for the next word.

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/defineModel.png)

* Fitting the model

1. Now we would save the best-trained model by checking the accuracy of the trained model on the holdout development dataset.
2. Once the best model is selected we will fit the model for 20 epochs.

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/TrainTestFit.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/model1.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/model2.png)

## Model Evaluation 

* Reported the model's accuracy using the Pandas data frame.
* Created 2 DataFrames, one which contains the SBU caption Data Set and other one is Show and tell models prediction output data frame.
* I have performed tokenization on the caption and the caption prediction columns which are generated by the model.
* Used row level Lambda function applied Corpus Bleu scoring methods bypassing all the tokenized predicted columns and caption column as the parameter to the function and created a new column bleu_score which contains the accuracy for each of the caption generated.
* BLEU is a score for comparing a candidate translation to reference translations.
* Used row level Lambda function applied Rouge scoring methods bypassing all the tokenized predicted columns and caption column as the parameter to the function and created a new column called bleu_precision, blue_recall and blue_f1score which contains the Precision, Recall and F1Score for each of the caption generated.
* Rouge is a Metrics for evaluating automatic summarization of texts.

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/Evalimport.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/EvalSeqRemove.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/EvalMerging.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/EvalToken.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/EvalBleu.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/EvalRouge.png)

## Generate new captions

* We are passing the description text and tokenizer of the description file.
* We are giving a new image to generate the caption.

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/generateCaption.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab3/Documentation/generateCaptionOutput.png)

# Checking the Accuracy before the segmentation

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab4/Documentation/beforeSegScore.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab4/Documentation/beforePy.png)

# Checking the Accuracy after the segmentation

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab4/Documentation/afterSegScore.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab4/Documentation/afterPy.png)

# Conclusion

* We can see that using the clustering segmentation the accuracy has improved.   