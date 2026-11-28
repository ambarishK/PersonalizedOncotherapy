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

### TP53 Peptide Scores & NetMHCpan Prediction Results (`HLA-A*30:01`)

| Pos | MHC | Peptide | ProbSumScore | Sequence length position | Score_EL | %Rank_EL | BindLevel |
| :---: | :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| 1 | HLA-A*30:01 | GSRAHSSHL | 0.504616 | 360 | 0.295448 | 0.636 | `<= WB` |
| 2 | HLA-A*30:01 | LAKTCPVQL | 0.487551 | 136 | 0.023778 | 7.194 | |
| 3 | HLA-A*30:01 | NRRPILTII | 0.450588 | 246 | 0.018851 | 8.325 | |
| 4 | HLA-A*30:01 | MNRRPILTI | 0.447353 | 245 | 0.213755 | 1.019 | `<= WB` |
| 5 | HLA-A*30:01 | GTRVRAMAI | 0.436219 | 153 | 0.450219 | 0.272 | `<= SB` |
| 6 | HLA-A*30:01 | MFRELNEAL | 0.426334 | 339 | 0.063996 | 3.422 | |
| 7 | HLA-A*30:01 | DRRTEEENL | 0.417173 | 280 | 0.000496 | 45.383 | |

*Summary: Number of strong binders: 1 (`<= SB`) | Number of weak binders: 2 (`<= WB`) | Number of peptides: 7*

![NetMHCpan TP53 HLA-A*30:01 Prediction Output](images/tp53_hla_a3001_predictions.png)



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


### EGFR Peptide Scores & NetMHCpan Prediction Results (`HLA-A*30:01`)

| Pos | MHC | Peptide | ProbSumScore | Sequence length position | Score_EL | %Rank_EL | BindLevel |
| :---: | :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| 1 | HLA-A*30:01 | GERLPQPPI | 0.605465 | 930 | 0.002080 | 26.596 | |
| 2 | HLA-A*30:01 | VPKRPAGSV | 0.593839 | 1097 | 0.001159 | 33.716 | |
| 3 | HLA-A*30:01 | DSRPKFREL | 0.533589 | 956 | 0.039343 | 4.979 | |
| 4 | HLA-A*30:01 | SPKANKEIL | 0.522489 | 752 | 0.001617 | 29.582 | |
| 5 | HLA-A*30:01 | CVKTCPAGV | 0.509524 | 591 | 0.003408 | 21.318 | |
| 6 | HLA-A*30:01 | ANKTGLKEL | 0.483712 | 127 | 0.042455 | 4.717 | |
| 7 | HLA-A*30:01 | QERELVEPL | 0.471684 | 684 | 0.000694 | 40.623 | |
| 8 | HLA-A*30:01 | TCKDTCPPL | 0.467824 | 259 | 0.002320 | 25.401 | |
| 9 | HLA-A*30:01 | MARDPQRYL | 0.465840 | 971 | 0.388901 | 0.375 | `<= SB` |
| 10 | HLA-A*30:01 | TVKEITGFL | 0.463365 | 397 | 0.201484 | 1.103 | `<= WB` |
| 11 | HLA-A*30:01 | VKKCPRNYV | 0.437529 | 292 | 0.012932 | 10.547 | |
| 12 | HLA-A*30:01 | RPKFRELII | 0.433453 | 958 | 0.004987 | 17.738 | |
| 13 | HLA-A*30:01 | HVKITDFGL | 0.433165 | 850 | 0.099854 | 2.350 | `<= WB` |
| 14 | HLA-A*30:01 | VERIPLENL | 0.413859 | 96 | 0.001798 | 28.250 | |
| 15 | HLA-A*30:01 | VRKRTLRRL | 0.408309 | 674 | 0.008344 | 13.510 | |
| 16 | HLA-A*30:01 | GPRESDCLV | 0.408063 | 242 | 0.000184 | 60.192 | |
| 17 | HLA-A*30:01 | RKRTLRRLL | 0.401724 | 675 | 0.010750 | 11.746 | |
| 18 | HLA-A*30:01 | TGRGPDNCI | 0.394745 | 572 | 0.002088 | 26.558 | |
| 19 | HLA-A*30:01 | YVREHKDNI | 0.375925 | 801 | 0.112547 | 2.085 | `<= WB` |
| 20 | HLA-A*30:01 | PMRNLQEIL | 0.348932 | 136 | 0.001032 | 35.205 | |
| 21 | HLA-A*30:01 | DRRLVHRDL | 0.337583 | 830 | 0.001079 | 34.634 | |
| 22 | HLA-A*30:01 | PCRKVCNGI | 0.329884 | 332 | 0.000022 | 86.514 | |
| 23 | HLA-A*30:01 | VCRLLGICL | 0.254929 | 774 | 0.000982 | 35.855 | |

*Summary: Number of strong binders: 1 (`<= SB`) | Number of weak binders: 3 (`<= WB`) | Number of peptides: 23*

![NetMHCpan EGFR HLA-A*30:01 Prediction Output](images/egfr_hla_a3001_predictions.png)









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

#### Transition matrix for HLA-B18*1 specific antigen

| AA | A | C | D | E | F | G | H | I | K | L | M | N | P | Q | R | S | T | V | W | Y |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 0.052885 | 0.000001 | 0.028847 | 0.259611 | 0.033654 | 0.019231 | 0.028847 | 0.048077 | 0.0625 | 0.072115 | 0.014424 | 0.014424 | 0.08173 | 0.072115 | 0.019231 | 0.038462 | 0.052885 | 0.086538 | 0.000001 | 0.014424 |
| C | 0.05 | 0.05 | 0.05 | 0.05 | 0.05 | 0.05 | 0.05 | 0.05 | 0.05 | 0.05 | 0.05 | 0.05 | 0.05 | 0.05 | 0.05 | 0.05 | 0.05 | 0.05 | 0.05 | 0.05 |
| D | 0.041322 | 0.000001 | 0.082644 | 0.223137 | 0.082644 | 0.024794 | 0.008265 | 0.049587 | 0.024794 | 0.107437 | 0.008265 | 0.041322 | 0.07438 | 0.033058 | 0.008265 | 0.008265 | 0.024794 | 0.07438 | 0.033058 | 0.049587 |
| E | 0.023095 | 0.000001 | 0.197457 | 0.140876 | 0.032333 | 0.018476 | 0.039261 | 0.032333 | 0.031178 | 0.06582 | 0.021941 | 0.099306 | 0.020786 | 0.042725 | 0.019631 | 0.054272 | 0.080831 | 0.049654 | 0.008084 | 0.021941 |
| F | 0.075757 | 0.000001 | 0.027778 | 0.277773 | 0.027778 | 0.042929 | 0.027778 | 0.037879 | 0.050505 | 0.042929 | 0.012627 | 0.030303 | 0.005051 | 0.042929 | 0.020203 | 0.075757 | 0.121211 | 0.075757 | 0.000001 | 0.005051 |
| G | 0.019868 | 0.000001 | 0.092714 | 0.178805 | 0.07947 | 0.066225 | 0.013246 | 0.066225 | 0.039735 | 0.072847 | 0.026491 | 0.046358 | 0.046358 | 0.059602 | 0.019868 | 0.039735 | 0.05298 | 0.059602 | 0.000001 | 0.019868 |
| H | 0.048387 | 0.000001 | 0.032258 | 0.25806 | 0.032258 | 0.040323 | 0.01613 | 0.07258 | 0.064516 | 0.104838 | 0.024194 | 0.056451 | 0.024194 | 0.040323 | 0.032258 | 0.032258 | 0.056451 | 0.048387 | 0.01613 | 0.000001 |
| I | 0.022625 | 0.000001 | 0.040724 | 0.239815 | 0.063348 | 0.045249 | 0.045249 | 0.045249 | 0.031675 | 0.113121 | 0.004526 | 0.049774 | 0.036199 | 0.0181 | 0.036199 | 0.031675 | 0.067873 | 0.076923 | 0.009051 | 0.022625 |
| K | 0.048673 | 0.000001 | 0.022124 | 0.221235 | 0.053097 | 0.057522 | 0.013275 | 0.075221 | 0.075221 | 0.08407 | 0.039823 | 0.026549 | 0.026549 | 0.070796 | 0.026549 | 0.0177 | 0.0177 | 0.061947 | 0.013275 | 0.048673 |
| L | 0.05 | 0.000001 | 0.052632 | 0.234207 | 0.068421 | 0.018422 | 0.023685 | 0.063158 | 0.057895 | 0.060526 | 0.01579 | 0.026316 | 0.055263 | 0.044737 | 0.023685 | 0.063158 | 0.055263 | 0.068421 | 0.005264 | 0.013159 |
| M | 0.113401 | 0.000001 | 0.01031 | 0.23711 | 0.041237 | 0.072165 | 0.000001 | 0.030928 | 0.103092 | 0.072165 | 0.01031 | 0.020619 | 0.01031 | 0.051546 | 0.020619 | 0.072165 | 0.041237 | 0.072165 | 0.000001 | 0.020619 |
| N | 0.055118 | 0.000001 | 0.023623 | 0.330703 | 0.023623 | 0.055118 | 0.047244 | 0.047244 | 0.062992 | 0.07874 | 0.015749 | 0.031496 | 0.031496 | 0.03937 | 0.031496 | 0.023623 | 0.03937 | 0.047244 | 0.007875 | 0.007875 |
| P | 0.078014 | 0.000001 | 0.028369 | 0.056737 | 0.141842 | 0.049645 | 0.014185 | 0.085106 | 0.042553 | 0.148934 | 0.014185 | 0.042553 | 0.028369 | 0.028369 | 0.035461 | 0.042553 | 0.035461 | 0.106382 | 0.000001 | 0.021277 |
| Q | 0.030457 | 0.000001 | 0.010153 | 0.223347 | 0.035533 | 0.035533 | 0.040609 | 0.045685 | 0.060913 | 0.11675 | 0.000001 | 0.035533 | 0.030457 | 0.081218 | 0.030457 | 0.040609 | 0.076142 | 0.060913 | 0.010153 | 0.035533 |
| R | 0.045872 | 0.000001 | 0.055046 | 0.201832 | 0.036698 | 0.009175 | 0.000001 | 0.091742 | 0.036698 | 0.110091 | 0.036698 | 0.009175 | 0.009175 | 0.073394 | 0.018349 | 0.018349 | 0.06422 | 0.100916 | 0.009175 | 0.073394 |
| S | 0.034483 | 0.000001 | 0.024631 | 0.251227 | 0.039409 | 0.034483 | 0.059113 | 0.059113 | 0.044335 | 0.083743 | 0.009853 | 0.034483 | 0.024631 | 0.049261 | 0.024631 | 0.034483 | 0.068965 | 0.103447 | 0.004927 | 0.014779 |
| T | 0.058333 | 0.000001 | 0.0375 | 0.204164 | 0.0375 | 0.045833 | 0.058333 | 0.0625 | 0.045833 | 0.070833 | 0.012501 | 0.012501 | 0.025001 | 0.054167 | 0.054167 | 0.029167 | 0.058333 | 0.095832 | 0.004168 | 0.033334 |
| V | 0.034701 | 0.000001 | 0.022083 | 0.211353 | 0.022083 | 0.050473 | 0.022083 | 0.04101 | 0.082018 | 0.0694 | 0.018928 | 0.044164 | 0.059937 | 0.047319 | 0.028392 | 0.088327 | 0.063091 | 0.082018 | 0.000001 | 0.012619 |
| W | 0.038462 | 0.000001 | 0.038462 | 0.46153 | 0.000001 | 0.000001 | 0.000001 | 0.115383 | 0.038462 | 0.153844 | 0.000001 | 0.000001 | 0.000001 | 0.000001 | 0.000001 | 0.038462 | 0.000001 | 0.115383 | 0.000001 | 0.000001 |
| Y | 0.062069 | 0.000001 | 0.027587 | 0.199997 | 0.034483 | 0.034483 | 0.017242 | 0.044828 | 0.065517 | 0.044828 | 0.013794 | 0.034483 | 0.02069 | 0.044828 | 0.027587 | 0.11724 | 0.075862 | 0.096551 | 0.000001 | 0.037931 |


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

### Synthetic peptides


### NetMHCpan Prediction Results (`HLA-B*18:01`)

| Pos | MHC | Peptide | Score_EL | %Rank_EL | BindLevel |
| :---: | :--- | :--- | ---: | ---: | :--- |
| 1 | HLA-B*18:01 | FEEEEELEE | 0.005100 | 6.531 | |
| 2 | HLA-B*18:01 | FEEEEEEEK | 0.007461 | 5.362 | |
| 3 | HLA-B*18:01 | FEEEEEEEV | 0.031137 | 2.349 | `<= WB` |
| 4 | HLA-B*18:01 | FEEEEEEEE | 0.001926 | 10.683 | |
| 5 | HLA-B*18:01 | FEEEEEEEL | 0.114734 | 1.000 | `<= WB` |
| 6 | HLA-B*18:01 | CEEEEELEE | 0.000163 | 30.797 | |
| 7 | HLA-B*18:01 | CEEEEEEEK | 0.000617 | 17.907 | |
| 8 | HLA-B*18:01 | CEEEEEEEV | 0.001481 | 12.122 | |
| 9 | HLA-B*18:01 | CEEEEEEEE | 0.000074 | 41.265 | |
| 10 | HLA-B*18:01 | CEEEEEEEL | 0.009284 | 4.743 | |
| 11 | HLA-B*18:01 | LEEEEELEE | 0.001404 | 12.451 | |
| 12 | HLA-B*18:01 | LEEEEEEEK | 0.002665 | 9.053 | |
| 13 | HLA-B*18:01 | LEEEEEEEV | 0.013192 | 3.894 | |
| 14 | HLA-B*18:01 | LEEEEEEEE | 0.000523 | 19.220 | |
| 15 | HLA-B*18:01 | LEEEEEEEL | 0.054712 | 1.665 | `<= WB` |
| 16 | HLA-B*18:01 | KEEEEELEE | 0.000491 | 19.733 | |
| 17 | HLA-B*18:01 | KEEEEEEEK | 0.001523 | 11.952 | |
| 18 | HLA-B*18:01 | KEEEEEEEV | 0.005753 | 6.156 | |
| 19 | HLA-B*18:01 | KEEEEEEEE | 0.000204 | 28.219 | |
| 20 | HLA-B*18:01 | KEEEEEEEL | 0.029276 | 2.423 | `<= WB` |
| 21 | HLA-B*18:01 | REEEEELEE | 0.000872 | 15.404 | |
| 22 | HLA-B*18:01 | REEEEEEEK | 0.001888 | 10.785 | |
| 23 | HLA-B*18:01 | REEEEEEEV | 0.008505 | 4.968 | |
| 24 | HLA-B*18:01 | REEEEEEEE | 0.000349 | 22.714 | |
| 25 | HLA-B*18:01 | REEEEEEEL | 0.039646 | 2.015 | `<= WB` |

*Summary: Number of strong binders: 0 | Number of weak binders: 5 | Number of peptides: 25*

![NetMHCpan HLA-B*18:01 Prediction Output](images/hla_b1801_predictions.png)



### NetMHCpan Prediction Results (`HLA-A*30:01`)

| Pos | MHC | Peptide | Score_EL | %Rank_EL | BindLevel |
| :---: | :--- | :--- | ---: | ---: | :--- |
| 1 | HLA-A*30:01 | DPPPPKPPK | 0.010092 | 12.172 | |
| 2 | HLA-A*30:01 | DPPPPPPSK | 0.009861 | 12.335 | |
| 3 | HLA-A*30:01 | DPPPPPSPK | 0.008299 | 13.550 | |
| 4 | HLA-A*30:01 | DPPPPSPPK | 0.010242 | 12.067 | |
| 5 | HLA-A*30:01 | DPPPPPPPK | 0.010303 | 12.023 | |
| 6 | HLA-A*30:01 | TPPPPKPPK | 0.050480 | 4.105 | |
| 7 | HLA-A*30:01 | TPPPPPPSK | 0.061406 | 3.528 | |
| 8 | HLA-A*30:01 | TPPPPPSPK | 0.048927 | 4.217 | |
| 9 | HLA-A*30:01 | TPPPPSPPK | 0.046827 | 4.369 | |
| 10 | HLA-A*30:01 | TPPPPPPPK | 0.054505 | 3.872 | |
| 11 | HLA-A*30:01 | HPPPPKPPK | 0.063420 | 3.444 | |
| 12 | HLA-A*30:01 | HPPPPPPSK | 0.078458 | 2.899 | `<= WB` |
| 13 | HLA-A*30:01 | HPPPPPSPK | 0.059492 | 3.624 | |
| 14 | HLA-A*30:01 | HPPPPSPPK | 0.059178 | 3.639 | |
| 15 | HLA-A*30:01 | HPPPPPPPK | 0.071642 | 3.125 | |
| 16 | HLA-A*30:01 | QPPPPKPPK | 0.038982 | 5.012 | |
| 17 | HLA-A*30:01 | QPPPPPPSK | 0.044603 | 4.535 | |
| 18 | HLA-A*30:01 | QPPPPPSPK | 0.033073 | 5.671 | |
| 19 | HLA-A*30:01 | QPPPPSPPK | 0.033103 | 5.667 | |
| 20 | HLA-A*30:01 | QPPPPPPPK | 0.039129 | 4.997 | |
| 21 | HLA-A*30:01 | MPPPPKPPK | 0.070353 | 3.175 | |
| 22 | HLA-A*30:01 | MPPPPPPSK | 0.077179 | 2.935 | `<= WB` |
| 23 | HLA-A*30:01 | MPPPPPSPK | 0.058110 | 3.692 | |
| 24 | HLA-A*30:01 | MPPPPSPPK | 0.058086 | 3.693 | |
| 25 | HLA-A*30:01 | MPPPPPPPK | 0.074028 | 3.032 | |

*Summary: Number of strong binders: 0 | Number of weak binders: 2 | Number of peptides: 25*

![NetMHCpan HLA-A*30:01 Prediction Output](images/hla_a3001_predictions.png)








The DT model produces lots of FP results for antigenic peptides. In the design of computational study the HMM model augments the DT model and mitigates false results. The current study design first order HMM model which accounts for the transition of amino acids given the occurrence of amino acids. Thus, transition matrix for antigen peptides follows first order markov rule and counts the occurence of amino acids given the presence of amino acids at previous position. Thus amino acids are considered as hidden states and their transition is counted across the entire antigen dataset to build transition matrix. 

The DT model provides decision boundary which infers the positional conservation of amino acids. Each distinct position is the observed state in the HMM computational model.   The probability of hidden state to emit the observed state is computed to build emission probability matrix.  

The derived positional rule and the preferred transition of the amino acids along the liner length of the antigen sequence makes the computational design effective in predicting the antigenic peptides which are likely to bind with specific given HLA molecules.
