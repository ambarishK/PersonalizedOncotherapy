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


| Figure 1 | Figure 2 |
| :---: | :---: |
| ![First Image](https://github.com/ambarishK/PersonalizedOncotherapy/blob/main/HLAa301DTmodel.png) | ![Second Image](https://github.com/ambarishK/PersonalizedOncotherapy/blob/main/HLAA301DTmodel1.png) |
| *Positional decision boundary for pos3 and pos9* | *Positional decision boundary for pos2 and pos3* |


Class1 DT model 1: 

Position 3<=0.09 R K 

Position2>0.34 F I V Y M W C S G L T A 


Class1 DT model 2: 

Position 3<=0.09 RK 

Position9>0.865 I V L 

Predicted peptides corresponding the position specificity inferred by model 2: 

**Table 01: Peptides from TP53 for HLA-A30*1.**

| Peptide | ProbSumScore | Sequence length position |
| :--- | ---: | ---: |
| GSRAHSSHL | 0.504616 | 360 |
| LAKTCPVQL | 0.487551 | 136 |
| NRRPILTII | 0.450588 | 246 |
| MNRRPILTI | 0.447353 | 245 |
| GTRVRAMAI | 0.436219 | 153 |
| MFRELNEAL | 0.426334 | 339 |
| DRRTEEENL | 0.417173 | 280 |


**Table 02: Peptides from EGFR for HLA-A30*1.**

| Peptide | ProbSumScore | Sequence length position |
| :--- | ---: | ---: |
| GERLPQPPI | 0.605465 | 930 |
| VPKRPAGSV | 0.593839 | 1097 |
| DSRPKFREL | 0.533589 | 956 |
| SPKANKEIL | 0.522489 | 752 |
| CVKTCPAGV | 0.509524 | 591 |
| ANKTGLKEL | 0.483712 | 127 |
| QERELVEPL | 0.471684 | 684 |
| TCKDTCPPL | 0.467824 | 259 |
| MARDPQRYL | 0.465840 | 971 |
| TVKEITGFL | 0.463365 | 397 |
| VKKCPRNYV | 0.437529 | 292 |
| RPKFRELII | 0.433453 | 958 |
| HVKITDFGL | 0.433165 | 850 |
| VERIPLENL | 0.413859 | 96 |
| VRKRTLRRL | 0.408309 | 674 |
| GPRESDCLV | 0.408063 | 242 |
| RKRTLRRLL | 0.401724 | 675 |
| TGRGPDNCI | 0.394745 | 572 |
| YVREHKDNI | 0.375925 | 801 |
| PMRNLQEIL | 0.348932 | 136 |
| DRRLVHRDL | 0.337583 | 830 |
| PCRKVCNGI | 0.329884 | 332 |
| VCRLLGICL | 0.254929 | 774 |


#### HLA-B18*01: 

 ![DT model](https://github.com/ambarishK/PersonalizedOncotherapy/blob/main/HLA-B1801DTmodel.png)

DT model class 1:  

Position 1: H>0.09 

['F', 'I', 'V', 'Y', 'M', 'W', 'C', 'S', 'N', 'Q', 'G', 'L', 'T', 'H', 'A', 'E', 'P', 'D'] 

Position 2: H>0.09 and H<=0.125 

['N', 'Q', 'E', 'D'] 

Position 9: H>0.125 

['F', 'I', 'V', 'Y', 'M', 'W', 'C', 'S', 'G', 'L', 'T', 'H', 'A', 'P'] 

The DT ML and HMM model deciphers 48 peptides along the length of TP53 protein sequence. All of them follows the inferred positional specificity of amino acids. Their ranking is as per the probability sum score assigned by designed HMM based model. 


| Peptide | ProbSumScore | Sequence Length Position |
| :--- | ---: | ---: |
| TEDPGPDEA | 1.237717 | 55 |
| VEPPLSQET | 1.224904 | 10 |
| NEALELKDA | 1.200384 | 345 |
| LEDSSGNLL | 1.198793 | 257 |
| PENNVLSPL | 1.176281 | 27 |
| GEPHHELPP | 1.171075 | 293 |
| IEQWFTEDP | 1.160066 | 50 |
| VEGNLRVEY | 1.153976 | 197 |
| MEEPQSDPS | 1.151768 | 1 |
| PEVGSDCTT | 1.067382 | 223 |
| EEPQSDPSV | 1.055945 | 2 |
| PEAAPPVAP | 1.055823 | 67 |
| DEAPRMPEA | 1.053602 | 61 |
| VEYLDDRNT | 1.050021 | 203 |
| LELKDAQAG | 1.033239 | 348 |
| EEENLRKKG | 1.008458 | 285 |
| HERCSDSDG | 0.968532 | 179 |
| FEVRVCACP | 0.941184 | 270 |
| TEVVRRCPH | 0.927036 | 170 |
| PQSDPSVEP | 0.719170 | 4 |
| SDPSVEPPL | 0.717704 | 6 |
| PDDIEQWFT | 0.717208 | 47 |
| PQHLIRVEG | 0.709416 | 191 |
| SQETFSDLW | 0.701618 | 15 |
| EQWFTEDPG | 0.651812 | 51 |
| ENNVLSPLP | 0.630027 | 28 |
| VQLWVDSTP | 0.624453 | 143 |
| EDPGPDEAP | 0.619746 | 56 |
| NNVLSPLPS | 0.602631 | 29 |
| EDSSGNLLG | 0.587373 | 258 |
| AQAGKEPGG | 0.580253 | 353 |
| SDSDGLAPP | 0.564989 | 183 |
| SQAMDDLML | 0.564159 | 37 |
| VDSTPPPGT | 0.549086 | 147 |
| CQLAKTCPV | 0.544666 | 135 |
| GNLLGRNSF | 0.540725 | 262 |
| SDGLAPPQH | 0.523602 | 185 |
| NNTSSSPQP | 0.519725 | 310 |
| LQIRGRERF | 0.514397 | 330 |
| LDDRNTFRH | 0.507238 | 206 |
| ENLRKKGEP | 0.497628 | 287 |
| YQGSYGFRL | 0.489537 | 103 |
| MNRRPILTI | 0.485356 | 246 |
| SQKTYQGSY | 0.452463 | 99 |
| DDRNTFRHS | 0.426299 | 207 |
| LNKMFCQLA | 0.407528 | 130 |
| CNSSCMGGM | 0.379666 | 238 |
| YNYMCNSSC | 0.357950 | 234 |

Table : Predicted HLA-B18*01 specific antigenic 9-mer peptides along the length of TP53 protein sequence. 


| Peptide | ProbSumScore | Sequence Length Position |
| :--- | ---: | ---: |
| EEKEYHAEG | 1.205419 | 865 |
| PENRTDLHA | 1.078862 | 411 |
| DEAYVMASV | 1.041553 | 761 |
| GERLPQPPI | 1.021164 | 930 |
| DERMHLPSP | 0.976189 | 984 |
| LEGCPTNGP | 0.968667 | 633 |
| GNPEYLNTV | 0.693564 | 1134 |
| VQLITQLMP | 0.624039 | 786 |
| ENAEYLRVA | 0.618193 | 1193 |
| MNYLEDRRL | 0.608394 | 825 |
| GDERMHLPS | 0.586248 | 983 |
| MDVNPEGKY | 0.573753 | 277 |
| QQGFFSSPS | 0.542470 | 1020 |
| MDFQNHLGS | 0.534406 | 178 |
| ENSECIQCH | 0.511813 | 551 |
| LQRYSSDPT | 0.510670 | 1066 |
| CQKLTKIIC | 0.492430 | 207 |
| TNGPKIPSI | 0.447580 | 638 |
| NQCAAGCTG | 0.443113 | 234 |
| PDNCIQCAH | 0.430707 | 576 |
| CQKCDPSCP | 0.394333 | 187 |

Table : Predicted HLA-B18*01 specific antigenic 9-mer peptides along the length of EGFR protein sequence. 

#### Transition matrix for HLA-A30*1 specific antigen

| AA | A | C | D | E | F | G | H | I | K | L | M | N | P | Q | R | S | T | V | W | Y |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 0.0625 | 0.000001 | 0.014424 | 0.0625 | 0.043269 | 0.038462 | 0.014424 | 0.028847 | 0.158652 | 0.076923 | 0.014424 | 0.024039 | 0.134614 | 0.067307 | 0.067307 | 0.052885 | 0.052885 | 0.057692 | 0.014424 | 0.014424 |
| C | 0.000002 | 0.000002 | 0.000002 | 0.000002 | 0.000002 | 0.000002 | 0.000002 | 0.000002 | 0.000002 | 0.999962 | 0.000002 | 0.000002 | 0.000002 | 0.000002 | 0.000002 | 0.000002 | 0.000002 | 0.000002 | 0.000002 | 0.000002 |
| D | 0.02174 | 0.000001 | 0.000001 | 0.043478 | 0.032609 | 0.01087 | 0.02174 | 0.076086 | 0.445644 | 0.02174 | 0.000001 | 0.032609 | 0.01087 | 0.01087 | 0.18478 | 0.02174 | 0.02174 | 0.043478 | 0.000001 | 0.000001 |
| E | 0.027907 | 0.000001 | 0.009303 | 0.051163 | 0.032558 | 0.004652 | 0.023256 | 0.069767 | 0.362784 | 0.051163 | 0.000001 | 0.009303 | 0.069767 | 0.074418 | 0.093022 | 0.041861 | 0.018605 | 0.046512 | 0.000001 | 0.013954 |
| F | 0.07177 | 0.000001 | 0.028709 | 0.062201 | 0.057416 | 0.033493 | 0.019139 | 0.043062 | 0.148323 | 0.062201 | 0.019139 | 0.023924 | 0.038278 | 0.057416 | 0.052632 | 0.105262 | 0.052632 | 0.066985 | 0.004786 | 0.052632 |
| G | 0.019109 | 0.000001 | 0.031847 | 0.031847 | 0.038217 | 0.038217 | 0.050955 | 0.050955 | 0.159233 | 0.044586 | 0.01274 | 0.025478 | 0.19108 | 0.019109 | 0.09554 | 0.070063 | 0.025478 | 0.063694 | 0.00637 | 0.025478 |
| H | 0.0625 | 0.000001 | 0.025001 | 0.025001 | 0.012501 | 0.0625 | 0.012501 | 0.074999 | 0.0625 | 0.087499 | 0.012501 | 0.012501 | 0.025001 | 0.05 | 0.0625 | 0.099999 | 0.099999 | 0.149998 | 0.000001 | 0.0625 |
| I | 0.027344 | 0.000001 | 0.035157 | 0.039063 | 0.0625 | 0.023438 | 0.027344 | 0.054687 | 0.117186 | 0.082031 | 0.007813 | 0.042969 | 0.039063 | 0.046875 | 0.105468 | 0.058594 | 0.082031 | 0.089843 | 0.007813 | 0.050781 |
| K | 0.052154 | 0.000001 | 0.01474 | 0.073696 | 0.05102 | 0.027211 | 0.006804 | 0.047619 | 0.078231 | 0.096371 | 0.018141 | 0.038549 | 0.044218 | 0.081632 | 0.024944 | 0.068027 | 0.116779 | 0.114511 | 0.00567 | 0.039683 |
| L | 0.058823 | 0.000001 | 0.045455 | 0.032086 | 0.042781 | 0.061497 | 0.040107 | 0.048128 | 0.133688 | 0.050802 | 0.008022 | 0.040107 | 0.064171 | 0.03476 | 0.058823 | 0.080213 | 0.037433 | 0.104277 | 0.008022 | 0.050802 |
| M | 0.10909 | 0.000001 | 0.000001 | 0.036364 | 0.036364 | 0.10909 | 0.018182 | 0.090908 | 0.127271 | 0.090908 | 0.036364 | 0.018182 | 0.018182 | 0.036364 | 0.036364 | 0.054545 | 0.054545 | 0.072727 | 0.018182 | 0.036364 |
| N | 0.035461 | 0.000001 | 0.007093 | 0.06383 | 0.056737 | 0.021277 | 0.000001 | 0.106382 | 0.120566 | 0.056737 | 0.021277 | 0.035461 | 0.078014 | 0.028369 | 0.085106 | 0.028369 | 0.078014 | 0.092198 | 0.007093 | 0.078014 |
| P | 0.066066 | 0.003004 | 0.021022 | 0.018019 | 0.012013 | 0.072072 | 0.033033 | 0.024025 | 0.072072 | 0.042042 | 0.006007 | 0.027027 | 0.231228 | 0.042042 | 0.177175 | 0.069069 | 0.042042 | 0.021022 | 0.00901 | 0.012013 |
| Q | 0.047826 | 0.000001 | 0.017392 | 0.02174 | 0.073913 | 0.030435 | 0.017392 | 0.099999 | 0.121738 | 0.082608 | 0.004349 | 0.026087 | 0.030435 | 0.065217 | 0.073913 | 0.069565 | 0.060869 | 0.130433 | 0.000001 | 0.026087 |
| R | 0.058366 | 0.000001 | 0.019456 | 0.023347 | 0.038911 | 0.023347 | 0.023347 | 0.081711 | 0.073929 | 0.058366 | 0.023347 | 0.027238 | 0.027238 | 0.070039 | 0.011674 | 0.085602 | 0.120621 | 0.171204 | 0.007783 | 0.054475 |
| S | 0.08856 | 0.000001 | 0.011071 | 0.025831 | 0.018451 | 0.06273 | 0.022141 | 0.07749 | 0.214019 | 0.07011 | 0.007381 | 0.025831 | 0.11808 | 0.022141 | 0.07011 | 0.06642 | 0.033211 | 0.040591 | 0.007381 | 0.018451 |
| T | 0.083044 | 0.000001 | 0.017302 | 0.027682 | 0.034602 | 0.083044 | 0.017302 | 0.055363 | 0.21799 | 0.055363 | 0.020762 | 0.010381 | 0.055363 | 0.024222 | 0.079584 | 0.107265 | 0.027682 | 0.051903 | 0.017302 | 0.013842 |
| V | 0.069544 | 0.000001 | 0.019185 | 0.052758 | 0.06235 | 0.043166 | 0.021583 | 0.052758 | 0.153475 | 0.055156 | 0.002399 | 0.043166 | 0.043166 | 0.052758 | 0.100718 | 0.09832 | 0.045564 | 0.05036 | 0.011991 | 0.021583 |
| W | 0.11111 | 0.000001 | 0.000001 | 0.055555 | 0.166664 | 0.083333 | 0.055555 | 0.000001 | 0.083333 | 0.000001 | 0.000001 | 0.027778 | 0.055555 | 0.000001 | 0.083333 | 0.000001 | 0.138887 | 0.000001 | 0.000001 | 0.138887 |
| Y | 0.065088 | 0.000001 | 0.011835 | 0.076923 | 0.04142 | 0.029586 | 0.029586 | 0.047337 | 0.171595 | 0.053254 | 0.011835 | 0.04142 | 0.035503 | 0.047337 | 0.100591 | 0.076923 | 0.023669 | 0.08284 | 0.011835 | 0.04142 |


#### Emission probability matrix for the position 3 and position 9 decision rule. For HLA-A30*1 specific antigen analysis.
| AA | I | I | D1 | I | I | I | I | I | D2 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 0.142857 | 0.142857 | 0.0 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.0 |
| C | 0.142857 | 0.142857 | 0.0 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.0 |
| D | 0.142857 | 0.142857 | 0.0 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.0 |
| E | 0.142857 | 0.142857 | 0.0 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.0 |
| F | 0.142857 | 0.142857 | 0.0 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.0 |
| G | 0.142857 | 0.142857 | 0.0 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.0 |
| H | 0.142857 | 0.142857 | 0.0 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.0 |
| I | 0.073171 | 0.073171 | 0.0 | 0.073171 | 0.073171 | 0.073171 | 0.073171 | 0.073171 | 0.487805 |
| K | 0.058824 | 0.058824 | 0.588235 | 0.058824 | 0.058824 | 0.058824 | 0.058824 | 0.058824 | 0.0 |
| L | 0.073171 | 0.073171 | 0.0 | 0.073171 | 0.073171 | 0.073171 | 0.073171 | 0.073171 | 0.487805 |
| M | 0.142857 | 0.142857 | 0.0 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.0 |
| N | 0.142857 | 0.142857 | 0.0 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.0 |
| P | 0.142857 | 0.142857 | 0.0 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.0 |
| Q | 0.142857 | 0.142857 | 0.0 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.0 |
| R | 0.058824 | 0.058824 | 0.588235 | 0.058824 | 0.058824 | 0.058824 | 0.058824 | 0.058824 | 0.0 |
| S | 0.142857 | 0.142857 | 0.0 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.0 |
| T | 0.142857 | 0.142857 | 0.0 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.0 |
| V | 0.073171 | 0.073171 | 0.0 | 0.073171 | 0.073171 | 0.073171 | 0.073171 | 0.073171 | 0.487805 |
| W | 0.142857 | 0.142857 | 0.0 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.0 |
| Y | 0.142857 | 0.142857 | 0.0 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.142857 | 0.0 |



#### Emission probability matrix for the position 1,2 and position 9 decision rule. For HLA-B18*1 specific antigen analysis.

| AA | D1 | D2 | I | I | I | I | I | I | D3 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 0.130112 | 0.0 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.167286 |
| C | 0.130112 | 0.0 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.167286 |
| D | 0.091743 | 0.412844 | 0.082569 | 0.082569 | 0.082569 | 0.082569 | 0.082569 | 0.082569 | 0.0 |
| E | 0.091743 | 0.412844 | 0.082569 | 0.082569 | 0.082569 | 0.082569 | 0.082569 | 0.082569 | 0.0 |
| F | 0.130112 | 0.0 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.167286 |
| G | 0.130112 | 0.0 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.167286 |
| H | 0.130112 | 0.0 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.167286 |
| I | 0.130112 | 0.0 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.167286 |
| K | 0.0 | 0.0 | 0.166667 | 0.166667 | 0.166667 | 0.166667 | 0.166667 | 0.166667 | 0.0 |
| L | 0.130112 | 0.0 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.167286 |
| M | 0.130112 | 0.0 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.167286 |
| N | 0.091743 | 0.412844 | 0.082569 | 0.082569 | 0.082569 | 0.082569 | 0.082569 | 0.082569 | 0.0 |
| P | 0.130112 | 0.0 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.167286 |
| Q | 0.091743 | 0.412844 | 0.082569 | 0.082569 | 0.082569 | 0.082569 | 0.082569 | 0.082569 | 0.0 |
| R | 0.0 | 0.0 | 0.166667 | 0.166667 | 0.166667 | 0.166667 | 0.166667 | 0.166667 | 0.0 |
| S | 0.130112 | 0.0 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.167286 |
| T | 0.130112 | 0.0 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.167286 |
| V | 0.130112 | 0.0 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.167286 |
| W | 0.130112 | 0.0 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.167286 |
| Y | 0.130112 | 0.0 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.1171 | 0.167286 |
