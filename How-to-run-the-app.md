# App, How To!

1- First of all you need to install the app. Please find installation instructions [here](https://github.com/strpaths/release/wiki#quick-start---demo).

2- After running Cytoscape 3.X, you can find the StrongestPaths app in submenu **Apps->Strongest Path**.

3- In the first step, you should select either your own datasets or default datasets provided along with the app for using in the further steps. 
* If you select the **Internal Database** option, you should choose one species, _Human_ or _Mouse_, that you want to work on it with the app. 

![DatabaseSelection](https://cloud.githubusercontent.com/assets/6417359/8391667/98bb619e-1cdf-11e5-8157-6c87564f5b8b.png)
* After the first run of plugin using the **Internal Database** option, the built-in PPI and nomenclature databases would be downloaded for the selected species. 

* If you select the **User Provided Database** option, you should import your own files including annotation and PPI network into the app at the next step.

![UserProvidedDatabase](https://cloud.githubusercontent.com/assets/6417359/8390900/f32e5052-1cbf-11e5-87b0-d7e23281452a.png)

* The annotation file should be imported as a _Tab-delimited_ text files which contains at least one column: gene_identifier_1. More types of gene identifiers are optional in this format. Therefore, an annotation table with two columns looks like the following: 
    
    `gene_identifier_1	gene_identifier_2`
   
 `wnt3a	89780`

 `bcl9	607`

* The PPI network file should be imported as a _Tab-delimited_ text files which contains three columns: source, target and confidence_score. The value of confidence_score represents the probability of interaction between source and target which is multiplied by 100. Therefore, a network table looks like the following: 
   
     `source	target	confidence_score`

     `wnt3a	bcl9	100`

* One row in an annotation table file represents a gene by various types of identifiers. All genes of PPI network should be introduced in rows of this file and each type of gene identifiers can be used for representing genes in PPI network file.

4- This app has two tabs **Strongest Path** and **Expand**.

## Strongest Path

In this section, app finds and illustrates the strongest path from the **source genes** to the **destination genes**.

![StrongestPath1](https://cloud.githubusercontent.com/assets/6417359/8390915/910185f6-1cc0-11e5-99ea-47203d8fdf68.png)

1- Enter your source and destination genes in first two panels. You could either submit your gene list in the text box or upload a text file that contains list of genes (one gene per line). The later option is proposed if you want to enter too many genes for analysis.

2- Then select the databases in the third panel. Note that if you selected your own database at the first step, this section would be disabled. 

3- Use the sliding bar in the last panel to accept more paths based the differences between their confidence and the strongest path confidence. If you set the sliding bar to 0 then only the strongest path (the path with the maximum confidence product will be found and shown). If you set the sliding bar to a greater value, you allow the paths with lower confidences than the strongest path's confidence, to be shown. Basically, the greater the value of the sliding bar, the more paths will be found.

4- Click on `View results` to see the graph that illustrates the most confident paths from source genes to destination genes in the PPI networks of the selected databases.

Sample output:

![OutputStrongestPath1](https://cloud.githubusercontent.com/assets/6417359/8390923/e752901c-1cc0-11e5-9114-9bfded3eaf45.png)

In the current setting, if you change the sliding bar from 0 to a greater value for example 0.06 as shown below:

![StrongestPath2](https://cloud.githubusercontent.com/assets/6417359/8390931/c4824874-1cc1-11e5-91a9-c9d245fc40f1.png)

More paths will be found as follows:
  
![OutputStrongestPath2](https://cloud.githubusercontent.com/assets/6417359/8391732/90d7671e-1ce1-11e5-807c-d9221c047366.png)

## Expand

In this section you are able to view the subnetwork of specific genes in the selected databases. Moreover, you could expand the network and add new genes to the network based on the confidence of their connections with the current genes in the network.

### Step 1: Show network

1- Enter genes in the first panel. You could either submit your gene list in the text box or upload a text file that contains list of genes (one gene per line). The later option is proposed if you want to enter too many genes for analysis.

2- Then select the databases in the second panel. Note that if you selected your own database at the first step, this section would be disabled.

3- Click on `Show network`.

![ShowNetwork](https://cloud.githubusercontent.com/assets/6417359/8390941/27d54a16-1cc2-11e5-94f0-33efd579c260.png)

Sample output:

![OutputShowNetwork](https://cloud.githubusercontent.com/assets/6417359/8390945/752ef208-1cc2-11e5-88e9-c47dbcca94c6.png)

### Step 2: Expand network

1- In the third panel, enter the number of new genes that you want to be added to the network.

2- Click on `Expand by confidences`.

![ExpandNetwork](https://cloud.githubusercontent.com/assets/6417359/8391709/0a6a57b8-1ce1-11e5-9b8d-776f5d4a5635.png)

Sample output:

![OutputExpandNetwork](https://cloud.githubusercontent.com/assets/6417359/8391718/3640cc64-1ce1-11e5-9f96-9df381a8cc8a.png)