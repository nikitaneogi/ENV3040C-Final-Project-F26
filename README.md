# ENV3040C-Final-Project-F26
Effects of Ocean Acidification on Larval Shell Development in Chilean Mussels Data Analysis

Project Overview:  Develop and test a hypothesis relevant to a problem in Environmental Engineering. To test the hypothesis you will to write python code to describe your raw data, and perform statistical analyses to assess the relationship between variables.

 

Topic Selection: 

Select a general topic in Environmental Engineering that you are interested in.
Search publications by the Nature Publishing Group to identify a 3 primary literature studies published within the last 10 years that are relevant to your topic.
Develop a hypothesis that you can test with the data from 1 of the papers. Your data should include at least 4 measured variables per sample.
 

Programming Tasks (50 points):

Write python scripts to complete the following tasks. You will need to submit these scripts on github.

Data Description
Characterize the mean, meadian and standard deviation of all variables in your dataset relevant to your hypothesis.
Create Histograms of each relevant variable.
Correlation
Calculate Pearson and Spearman Correlation Coefficients between key variables relevant to your hypothesis.
Conduct Linear regression on the above variable sets.
Generate scatter plots of real data with linear regression lines overlaid
Dimensionality reduction and clustering
Conduct Principle Components Analysis using all quantitative variables in your data set for across all samples.
Extract principle component weights and plot using a bar chart.
Conduct k-means clustering. Select the most appropriate k and plot support for k values using a bar chart. (Excused as we were unable to cover this due to Dr. Cahill's unexpected illness).
Visualize your data on PC1 and PC2. Color code data points by relevant categories.
Either the Correlation or Dimensionality reduction analysis may be  with another analysis more appropriate to testing your hypothesis with written approval from Dr. Cahill.

Paper (100 points):

3 pages maximum, not including bibliography or supplemental figures. Arial 11 pt font. 1 inch margins. Do not undersize figures. Sections will be graded according to the ABET rubric pasted below. Each section will be graded on 1 or 2 of the rows in the ABET Rubric indicated in the description below.

 

Required Sections

(10 points ABET 1) 1 paragraph topic description and hypothesis. See in class lecture diagraming an introductory paragraph.
Literature Review. (10 points ABET 2) 1 paragraph describing other studies relevant to the question you’re asking.
Data Description. (10 points ABET 3/4) 1 paragraph, describe the data, what was measured, how was it measured, were there replicates, are there things about the data that we should know to help us interpret any results?
Figure 1. (10 points) Two side by side histograms of the distribution of the two most important variables.
Results A. (5 points ABET 3/4) 1 paragraph Correlation, Explain briefly the why you tested these correlations that you made and highlight key results, for example high correlations or correlations relevant to your hypothesis.
Figure 2. (5 points) Scatter plot with regression line and correlation coeffieicnts for the most important comparison of variables.
Results B. (20 points ABET 3/4) 2 paragraph PCA and k-means clustering. Briefly introduce PCA and clustering. Conduct a PCA and do k-means clustering on your dataset. Graph results with color determined by a known feature of the data and shape determined by cluster type. 
Figure 3. (10 points) The PCA plot
(10 points ABET 5) 1 paragraph. What did you learn? Is your hypothesis supported or rejected, which results show you this? In either case how strongly? What wider trends can you infer from your findings?
Limitations and Future Work. (10 points ABET 6) 1 paragraph. What aspects of the study limit your conclusions, are there missing factors that could confound the results. How would you address them in a future study?
Bibliography ( 10 point deduction if absent)
Supplementary Figures. All other figures generated during the Analytical tasks but not included in the main text. Examples: optimizing k, PC weights. ( 10 point deduction if absent)
Rules and Guidance: Please upload your completed assignment as a .docx file with your name Last_First at the beginning of the filename.
This project is to be completed entirely independently. You may not work with any other students. AI tools may not be used to write or edit code. AI tools may not be used to write the manuscript. AI tools may be used to identify spelling and grammar errors (but not to rewrite errors). 

Research question:
Does exposure to elevated larval pCO₂ reduce the shell length of Chilean mussel larvae?
Hypothesis (H₁) - Mussel larvae exposed to elevated pCO₂ conditions of 1,200 µatm will have a lower mean shell length than larvae exposed to 550 µatm.
Null hypothesis (H₀) - There is no difference in mean larval shell length between the two pCO₂ treatment groups.

Variable
Role
Day
Development time
Temperature (°C)
Environmental stressor
Cadmium (µg/L)
Environmental pollutant
Larval pCO₂ (µatm)
Primary independent variable
Broodstock pCO₂ (µatm)
Parental exposure condition
Shell length (µm)
Dependent variable

