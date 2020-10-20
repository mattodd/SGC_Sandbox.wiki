# Background

A background slide deck for this project is [available](https://github.com/mattodd/SGC_Sandbox/blob/master/Initial%20Files%20David%20Drewry/PFE-PKIS5%20background%20and%20opportunity.pptx).

The project arises from research carried out by Pfizer and by Professor David Drewry of the University of North Carolina, Chapel Hill. A high throughput screen was performed for probes that target the kinase [IRAK4](https://en.wikipedia.org/wiki/IRAK4), which is a promising target for the treatment of inflammation. [Pfizer discovered an indoloquinoline class of compounds exhibiting great promise](https://pubmed.ncbi.nlm.nih.gov/24726805/), with the general structures shown below.

Compounds in this class were thought to interact with IRAK4 in the following way:

* Quinoline N forms H-bond with NH of kinase hinge region
* Nitrile in 9-position interacts with conserved catalytic lysine
* Ether substituents point towards solvent
* 7-, 8-Positions nestled against gatekeeper Tyr

Interestingly only IRAKs have the Tyr gatekeeper, and only about 15% of kinases have an aromatic gatekeeper. To judge the selectivity of these compounds, several members of this series have been evaluated in a kinome scan to determine their S10 values, i.e. what % of the human non-mutant kinases are inhibited at >90% at a given concentration (here, 1 uM). For example, PFE-PKIS 5 (not in the original [Pfizer paper](https://pubmed.ncbi.nlm.nih.gov/24726805/)) was found to inhibit 8% of the kinases evaluated. ([Raw data](https://github.com/mattodd/SGC_Sandbox/blob/master/Initial%20Files%20David%20Drewry/PFE-PKIS%205%20and%20analogues%20Kinome%20scan%20data.xlsx))

<a href="url"><img src="https://github.com/mattodd/SGC_Sandbox/blob/master/PKIS5%20Original%20Pfizer%20Kinome%20Scans.png?raw=true" align="centre" height="450" ></a>

# Opportunity

* PFE-PKIS 5 is inhibiting several kinases that are understudied, according to the [Illuminating the Druggable Genome (IDG) Project](https://druggablegenome.net/IDGProteinList). These include (numbers are "percent of control"):

STK17B = 0.3  
MKNK2 = 0.6  
PHKG2 = 0.8  
STK17A = 1.3  
PHKG1 = 4.5  
HIPK1 = 5.6  
HIPK3 = 5.8  

* Some targets of PFE-PKIS 5 are not covered by compounds in the [KCGS](https://www.sgc-unc.org/kcgs), an openly available set of kinase inhibitors that covers about half of the human kinome. These include IRAK4 (PoC 0.1), ULK2 (0.8), MYLK4 (1) and BUB1 (5.7). Inclusion in the KCGS requires potency < 100 nM on the kinase of interest and S10 (1 𝜇M) < 0.04. 
* New medicinal chemistry efforts around this scaffold should identify useful tools for some of these understudies targets as well as future compounds for the KCGS that will benefit future researchers.
* Although quinoline is a well-known kinase hinge binding group, the indoloquinoline ring system has not been vigorously explored.
* There are robust synthetic schemes in place. Substitution at different positions will facilitate exploration of the kinase active sites and modulation of potency and selectivity.

# Project Aims

Synthetic chemistry given in kind by the community (that means you!). Biological evaluation given in kind by the SGC:

* kinase panel evaluation via thermal shift assay ("differential scanning fluorimetry" or DSF) by Stefan Knapp in Frankfurt and using kinomescan (both these?)
* Nanobret assays on hits by David Drewry in Chapel Hill.

