# TopEx Tutorials

This page contains tutorials for using the TopEx application at [topex.cctr.vcu.edu](topex.cctr.vcu.edu).  Additional usage instructions can be found in the TopEx README file on the [TopExApp GitHub page](https://github.com/VCUWrightCenter/TopExApp).

## Tutorial: Exploring COVID-19 Tweets

This tutorial uses a random sample of public Tweets about COVID-19 from March-December 2020 to identify shifts in topics over the course of the pandemic.  Upon completion of this tutorial you will be able to:

 * Import data via a set of text files.

 * Set clustering parameters and run an analysis.

 * Use the re-cluster functionality.

 * Be able to download results in a variety of formats.

 * Create and use a stopwords file to obtain more relevant results.

 * Use a background corpus for your analysis.

 * Identify main topic shifts in COVID-19 Tweets between months.
 
### Input Files

A sample of Tweets from 2020 are provided in the TopEx GitHub repository under the "Tutorial Data" folder.  Tweets are divided into individual months, along with a folder containing all Tweets.

Before starting the tutorial, download the Tweets to a folder of your choice on your local machine.  Be sure you can navigate to this folder.

### Starting TopEx

Go to [topex.cctr.vcu.edu](topex.cctr.vcu.edu) to initial TopEx.  You may open TopEx in multiple browser windows as well if you want to run and compare multiple text corpora, such as different months of Tweets.  For this tutorial, open TopEx in 2 browser windows so we can compare Tweets from March and December.

Once loaded, you should see a window similar to the following:


### Loading Data

To start uploading data, click on "Get Started", then click on the hamburger menu in the upper left corner of the TopEx window.

<image here>

You should see a pop-out menu as shown below.

<image here>

Under the "Documents to Cluster" section click on the "upload docs to cluster" button.

<image here>

Navigate to the folder containing the March 2020 COVID-19 Tweets.

<image here>

Select the "March 2020" folder, then click "Upload".  It will ask you if you want to upload 1,657 files - select "upload" again to import the data.  Once imported you will see the list of files appear in your menu bar.

<image here>

You can also upload a background corpus and a stopwords file from this tab.  We will use these features later in the tutorial.

### Clustering Sentences

Once your files have been imported, click on the "Clustering" tab in the left side menu bar.

<image here>

This tab provides you many options for tuning the various stages of transforming each sentence into a numerical vector.  For a detailed explanation of each option, please read the [TopExApp README file](https://github.com/VCUWrightCenter/TopExApp).  For this tutorial, set the options as shown below:

<image here>





