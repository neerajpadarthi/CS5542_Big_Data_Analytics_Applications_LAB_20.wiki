### ``Basic NLP and Swift Feature Extraction.``
### ``Name : Neeraj Padarthi``
### ``Class ID: 20``
### ``LAB: 1``

# Objective

* Download the Dataset as listed in Project Dataset as provided in Project Sheet(SBU Data Set)
* Perform Basic NLP (Tokenization, Lemmatization) on top of image captions
* Report the Image Statistics based on each word after the processing
* Sample images based on words in the project theme and perform SIFT Feature Extraction.

# Downloading the Data Set

* Downloaded the SBU DataSet.
* Merging the two Input files into Pandas Data Frame columns(Captions Name, Image Links)
* Each Column data is respective to the 2 text files from the SBU Dataset.
* Performed using strip at new line and append to a list.
* Pandas Data Frame is created on the top the two lists respectively.  

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/SBU%20Data%20Set.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/Import%20Statements.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/TextToPandas.png)

# Tokenization and Lemmatization are performed on the image captions

* Now the DataFrame is created with columns respective to the Caption and Link
* Created a new Column called tokenized_sents, the column contains the tokenized words of the image captions
* Once the tokenized words are created, then a new column is created on it called text_lemmatized where it performers the basic Lemmatize
* Tokenization and Lemmatization is performed on the row level using Lambda Functions
* Created Function called lemmatize_text which performs the Lemmatization of the words
* Each operation has its own column, which we can be referred at each iteration

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/Tokenization%20%26%20Lemmintize.png)

# Keywords Search

* Search is performed to get the corresponding Image data.
* Logic implemented was created a DF with WRT keywords and finally all the Search DF's are merged into a new DF
* Below are the search words.
  * * Stop, Road, Parking, Speed, Turn, Horn, Exit, Sign, Signal, Limit, Mile, Route
* Removed the Duplicate images as we will have the repetitive images for few of the searched Keywords.
* Search operation is performed on the column Text_Lemmatization using Lambda functions at the row level.
* Finally Concat is performed on the respective searched DF's to form a new DF called Final_DF

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/SearchWords.png)
  
![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/DataFrame.png)

# Image Statistics Code and Visualizations of the Search Words (Bar Chart & Pie Chart)

* matplotlib is used for visualization of the code.
* Each graph says the count of the searched words respectively.

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/Bar%20Visualization%20Code.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/Bar%20Visualization.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/Pie%20Visulization%20Code.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/Pie%20Visulaization.png)

# Performing Swift Feature Extraction 

* It is mainly used for Image feature extractions.
* Modified the code to take the traffic-related images to perform the Swift Extraction.
* Below are the Referred image screenshot, code screenshots, and the respective output screenshots.
* We can see that Road and Sign has the major contribution of images 

# Image Used

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/SwiftImage.jpeg)

# Code

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/SwiftCode.png)

# Outputs

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/Swift1.jpeg) 

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/Swift2.jpeg)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/Swift3.jpeg)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/Swift4.jpeg)