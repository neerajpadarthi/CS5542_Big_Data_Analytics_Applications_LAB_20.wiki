### ``Image Caption Generator.``
### ``Name : Neeraj Padarthi``
### ``Class ID: 20``
### ``LAB: 2``

# Objective

* Generate captions for your own dataset using the show and Tellmodel.
* Generate 4 captions for each image. (Beam Search k=4)
* Report your accuracy in BLEU, CIDER, METEOR and ROGUE measures. 

# Data Set Collection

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

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/SBU%20Data%20Set.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/Import%20Statements.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/TextToPandas.png)

![](https://github.com/neerajpadarthi/CS5542_Big_Data_Analytics_Applications_LAB_20/blob/master/Lab1/documentation/Tokenization%20%26%20Lemmintize.png)

