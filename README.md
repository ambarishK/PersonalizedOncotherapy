# Title: Personalized oncotherapy  


### Hypothesis: 
There is requirement of efficient computational tool to identify immunogenic neoantigens in the given tumor microenvironment. The proposed hypothesis is that position specific as well as overall physicochemical characteristics of amino acids stretch provide a basis to identify neoantigen as a target for personalized oncotherapy. The same basis can be used to optimize the affinity of antibody and T-cell towards the neoantigens.

### Methodology:  

The first part of the methodological development is a computational model to infer position specific preference of amino acids across the length of the antigens. For the selected physicochemical descriptor like hydrophobicity and molecular weight, DT ML model provides a decision rule for the amino acids to occur at each position of the validated antigen class.      

Step 1.1: Compile a set of peptides which are validated antigens. This set is treated as a positive class. Compile another set of peptides as a negative class which are not antigens. 

Step 1.2: Assign numerical physicochemical characteristics values to amino acid at each position of the peptide. This generates feature values for each position of the peptide. If there are three physicochemical characteristics, then each position of the peptide is assigned three separate feature values.  

Step 1.3: Train the decision tree machine learning model. 

The second part of the methodological development is to design HMM computational model. 

Step 2.1: Count the probability of transition of amino acids and that of emitting to positional states in the class 1 antigen dataset.   

Step 2.2: Derive synthetic peptides which follows the position specific decision rule as well as transition probability of amino acids along the length of the antigen peptides.

In the context of personalized oncotherapy, the methodological development has merit to predict neoantigens of varied lengths and address the issues of genetic diversity of HLA alleles. Following the analytics as per the proposed methodology address all these varied issues and tailor-made the application for the real-time personalized oncotherapy at clinical setting.    

### Materials:
1. HLA-B18*1 antigen for lung cancer
2. HLA-A30*1 antigen for lung cancer
   

| Hydrophobicity | AminoacidL |
| ---: | :--- |
| 0.81 | F |
| 1.00 | I |
| 0.97 | V |
| 0.36 | Y |
| 0.71 | M |
| 0.40 | W |
| 0.78 | C |
| 0.41 | S |
| 0.11 | N |
| 0.11 | Q |
| 0.46 | G |
| 0.92 | L |
| 0.42 | T |
| 0.14 | H |
| 0.70 | A |
| 0.00 | R |
| 0.11 | E |
| 0.32 | P |
| 0.11 | D |
| 0.07 | K |


**Table 01: Used hydrophobicity value of amino acids.**

### Results:

#### HLA-A30*1: 

Class1 DT model 1: 

Position 3<=0.09 R K 

Position2>0.34 F I V Y M W C S G L T A 


Class1 DT model 2: 

Position 3<=0.09 RK 

Position9>0.865 I V L 

Predicted peptides corresponding the position specificity inferred by model 2: 
