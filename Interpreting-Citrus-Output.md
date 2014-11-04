This page describes how to interpret output from a Citrus analysis. At the moment, it is only partially complete. 

=Overview=
The following describes a typical Citrus analysis: 
# A hierarchy of phenotypically-similar cellular subsets is identified using hierarchical clustering
# Properties of identified clusters are calculated on a per-sample basis
# One or more statistical models is used to detect associations between calculated cluster properties and an experimental endpoint. 

The output of a Citrus analysis is a record of cluster properties that are associated (to some degree of certainty) with the experiment endpoint and plots that allow you to determine the phenotype of the stratifying cluster. 

Interpretation the output of a Citrus analysis generally consists of 3 steps. Specifically, the user must:
# Determine if the associations detected between cluster properties and experimental endpoints meet desired statistical significance requirements. 
# View the relationship between significant cluster properties and the experimental endpoint.
# Determine the phenotype of the clusters from which significant cluster properties were calculated. 

In words, Citrus uses one or more statistical models to determine associations between cluster properties and the experimental endpoint. The user must decide if the strength of detected associations is acceptable for their purposes. If not, no further inspection of the results is needed. See Determining model significance for details on assessing the significance of results. If the model meets minimum  significance requirements, the user should then inspect the feature plots produced by Citrus that show the relationship between significant cluster properties and the experimental endpoint. Finally, the user should look at plots of the clustering hierarchy and cluster marker expression to determine 1) the phenotype of significant clusters and 2) the relationship between significant clusters. 
----
For the remainder of this document, we will use the output of Example 1 for illustrative purposes. 

=Description of output structure=
==The Citrus Output Directory==
When the Citrus analysis has finished running, navigate to the directory that contain the source FCS files and open the 'citrusOuptut' directory. In this directory you will find the following files: 
;citrusClustering.rData 
: A saved version of the clustered data that was computed during this analysis. 
;runCitrus.R
: A file with R code that was run for this analysis. If you wish to re-run the analysis without the GUI, you may open and run this file directly.
;citrusOutput.log
: A file that contains R output from the analysis. Helpful for debugging. 
;Condition result directory
: A data directory that contains results of an analyzed condition. There will be one condition result directory for each analyzed experimental condition. Directories are named with the convention {condition name}Condition. If you did not specify any experimental conditions in the analysis, you will see a directory called "defaultCondition".
	
==Condition Result Directories==
Navigate to a condition result directory. Within a condition result directory you will find: 
;MarkerPlots.pdf
: Plots of the clustering hierarchy, one marker per pdf. Helpful for determining the phenotype of identified clusters. See discussion of interpreting clustering hierarchy plots for details. 
;MarkerPlotsAll.pdf
: Same content as MarkerPlots.pdf in a single PDF instead of many. 
;Model result directory
: A directory containing results from model analysis. There will be one result for each model used to analyze the data. All models operate on the same clustering result.
	
==Model Result Directories==
Navigate to a model result directory. Within a mode result directory you will find:
;clusters-{threshold}.pdf
: Shows phenotype of stratifying clusters at specified significance threshold. 
;features-{threshold}.pdf
: Plot showing values stratifying features at specified significance threshold.
;features-{threshold}.csv
: Raw values of stratifying features at specified significance threshold.
;featurePlots-{thresholds.pdf}
: Shows the the location and relatedness of stratifying clusters in the clustering hierarchy.
;ModelErrorRate.pdf
: Used to determine the accuracy of the constructed model. For predictive models only (PAMR and GLMNET). See discussion of determining model significance for further details. 

=Determining model significance=
''To be written.''
=Interpreting clustering hierarchy=
''To be written.''