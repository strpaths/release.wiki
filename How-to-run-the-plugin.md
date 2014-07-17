# Plugin, How To!

1- First of all you need to install the plugin. Please find installation instructions [here](https://github.com/strpaths/release/wiki#quick-start---demo).

2- After running Cytoscape 2.X, you can find the Strpaths plugin in submenu **plugins->Strongest Path**.

3- In the first step, you should select either your own datasets or default datasets that are provided along with the plugin for using in the further step. Now you can select the genes dataset that you want to work on with Strongest Plugin. 

![choose dataset](https://raw.githubusercontent.com/strpaths/release/master/wiki-files/choose-db.png)

This plugin has two tabs 'Strongest Path' and 'Expand'.

## Strongest Path

In this section, plugin finds and illustrates the strongest path from the **source genes** to the **destination genes**.

![Strongest Path Tab](https://raw.githubusercontent.com/strpaths/release/master/wiki-files/strongest-path.png)

1- Select source genes and destination genes in first two panels. You could either type names of the genes in the text box or use an external file that contains the gene names (use later option if you want to enter many genes).

2- Then select the databases in the third panel. Note that if you selected your own database at the first step, this section would be disabled. 

3- Use the sliding bar in the last panel to set a threshold on the distances between genes.

4- Hit 'view results' to see the graph that illustrates the strongest path from source genes to destination genes in the databases that you selected.

## Expand

In this section you're able to view the subnetwork of specific genes in the databases that you specify. Moreover, you could expand the network and add new genes to the network based on their relationship with the current genes in the network.

![Expand Tab](https://raw.githubusercontent.com/strpaths/release/master/wiki-files/expand.png)

### Step 1: Show network

1- Select genes in the first panel. You could either type names of the genes in the text box or use an external file that contains the gene names (use later option if you want to enter many genes).

2- Then select the databases in the third panel. Note that if you selected your own database at the first step, this section would be disabled.

3- Click on 'Show network'.

### Step 2: Expand network

1- In the third panel select the number of new genes that you want to be added to the network.

2- Click on 'Expand by confidences'.