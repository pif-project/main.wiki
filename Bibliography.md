# PIF targets

## (2014) Insight into PreImplantation Factor (PIF*) Mechanism for Embryo Protection and Development: Target Oxidative Stress and Protein Misfolding (PDI and HSP) through essential RIKP binding  
https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0100263

- Synthetic PIF (MVRIKPGSANKPSDD)
- Scrambled PIF (GRVDPSNKSMPKDIA) 

***

### Microarray Assay
`But : l'analyse du contenu des fractions PIF-positives par LC/MS/MS donne une idée des partenaires potentiels + recherche par anticorps de IDE et Kv1.3b dans ces fractions`
- Embryo Lysate Fractionations (10 Day Old Murine): lysates were separated (using a ProteoSep HPRP HPLC column) and fractions collected
- Goat Anti-Human-IDE or Anti-Kv1.3b channel antibody
- Chicken Anti-Goat IgG Alexa 647 for the Anti-IDE and anti-Kv1.3b
- **Biotin labeled PIF** binding was determined by using streptavidin labeled Alexafluor-647 fluorescence dye  

_Results_:
- _Biotin-PIF was found to bind in a significant manner to only to a limited number of spots 6 out of 96_
- _Significant anti-IDE, while limited anti-Kv1.3b antibody-binding to Biotin-PIF positive lysates HPLC fractions were documented._

**Dans aucune des 6 fractions, on ne retrouve IDE ou Kv1.3b directement par LC/MS/MS : il faut passer par des anticorps (et ça ne permet pas du tout de conclure à une interaction directe PIF-IDE ou PIF-Kv1.3b)**

***



### PIF-resin Affinity Chromatography
`But : confirmer méthode avec biotine (ci-dessus)`
- A PIF-resin affinity column was specifically designed for this study, to replace the commonly used multistep method.

**IDE et Kv1.3b ne sont à nouveau pas retrouvées. Le recouvrement entre les deux méthodes est très faible : seulement 10 protéines (certainement le hasard du bruit de fond).**
***

### Alexa-PIF Interaction with Human Proteome Array
- ProtoArray Human Protein Microarrays v5.0
- 9000 possible targets

**Aucune mention de cette expérience dans les résultats !!! Seulement des renvois vers la ref. 23...**

***

**Les autres résultats correspondent à l'étude purement _in silico_ (docking) de la fixation de PIF et des résidus impliqués.**

***

## (2010) A genomic and proteomic investigation of the impact of preimplantation factor on human decidual cells

https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2867836/

***

### Microarray analysis
Affymetrix (Santa Clara, CA) U133 Plus 2.0 Array (18,400 human genes)


### Mass spectrometry analysis
nanoliquid chromatography/mass spectrometry on an LTQ-Orbitrap XL tandem mass spectrometer

`But : observer l'effet de l'ajout de PIF sur le protéome et le transcriptome de cellules HESC (human endometrial stromal cells) et FTDC (first-trimester decidua cultures).`


_Results_:
* Table 1. PIF effect on HESC genome
* Table 2. PIF effect on HESC proteins
* Table 3. PIF effect on FTDC genome

:warning: Erreur dans les Tables 1 et 3
Les valeurs de sous-expression sont négatives. Cela indiquerait l'utilisation d'un log(), e.g. Fold = log(0.01) = -2 pour 100 fois sous-exprimé. Or les valeurs vont de 60.7 à -33.1. Cela signifierait que IRAK1BP1 est 10^53 fois plus exprimée que dans le contrôle (ce qui est impossible).


#### Génomique différentielle (Table 1)
```
Surexpression du gène Down syndrome cell adhesion like 1 (DSCAML1) d'un facteur 16.
```

#### Protéomique différentielle (Table 2)
La protéine la plus surexprimée après ajout de PIF est la protéine ribosomale RPS23. Elle est surexprimée d'un facteur 10, devant la Calpain small subunit 1 (facteur 6).  
Sur les 31 protéines surexprimées d'un facteur >1.6 (Note 1), on compte pas moins de 9 protéines ribosomales.
Cela n'est discuté nulle part dans l'article.  

Aucune protéine ribosomale n'est retrouvée dans les analyses du transcriptome (Tables 1 et 3). Si ces expériences de transcriptomique sont valables, alors il s'agirait donc d'une régulation (post-)traductionnelle.  

L'article date de 2010.  
De nombreux articles plus récents indiquent que des variations dans l'expression des protéines ribosomales sont associées à l'immunité et à différents cancers.  
Exemples :  
https://doi.org/10.1093/jmcb/mjv014  
https://doi.org/10.1186/s13059-016-1104-z  
https://doi.org/10.1046/j.1432-0436.2000.660203.x  
https://doi.org/10.15252/embr.201846620  

Il est donc possible que PIF agisse sur cette voie.  

On note aussi (non discuté dans l'article) que la protéine avec la plus forte variation d'expression est ERLIN1 (ER Lipid Raft Associated 1), négativement régulée d'un facteur 100.  
_The protein encoded by this gene is part of a protein complex that mediates degradation of inositol 1,4,5-trisphosphate receptors in the endoplasmic reticulum. The encoded protein also binds cholesterol and regulates the SREBP signaling pathway, which promotes cellular cholesterol homeostasis. Defects in this gene have been associated with spastic paraplegia 62._  

Note 1 : https://www.researchgate.net/post/Do_you_know_what_is_the_threshold_for_up_and_down-regulation_in_proteomics


#### Autre remarques
Il n'y a aucun recouvrement entre les Tables 1 et 2 : la régulation au niveau transcriptionnel ne se répercute(rait) pas au niveau des protéines.  
Seuls IRAK1BP1 (_immune pathway_) et BCL2 (_apoptotic pathway_) sont communs aux Tables 1 et 3, i.e. transcriptomique dans les HESC et les FTDC, respectivement.  
De plus, IRAK1BP1 est le plus surexprimé de la Table 1, tandis que BCL2 est le plus réprimé de la Table 3.  

***

### Alexa-PIF interaction with human proteome array
`But : Trouver des cibles directes de PIF (ref. 23 dans l'article ci-dessus).`  

Sur les 9000 protéines de la ProtoArray, PIF n'interagirait directement qu'avec IDE (insulin-degrading enzyme) et KCNAB1 (K+ voltage-gated channel, shaker-subfamily).  
:warning: Comment PIF pourrait-il alors réguler les _immune_ et _apoptotic pathways_ ?

***


### Expression of Toll-like receptor-2 in FTDC
`But : To confirm PIF’s effects on TLR 2, we demonstrated by Western blot analysis that PIF increased TLR2 protein expression by ~90%`  

_"TLR6 was increased 2.1-fold, which interacts with TLR 2 to mediate cellular response to bacterial lipoproteins."_  
Sauf que cet effet (faible) sur TLR6 n'est rapporté nulle part ailleurs dans l'article !! L'expérience ci-dessus est donc inutile.  
De plus, il n'y a aucun barre d'erreur sur le barplot : le Western blot n'a même pas été répliqué !!


