Welcome to the annotation guidelines of grobid-dictionaries!

## TEI & Annotation 

The annotated data used for training and the final TEI ouput are slightly different.



## Different Element Boundaries 
The CRF models that GROBID uses, are very sensitive for each token that belongs to the labeled sequence. The following example illustrates how the raw text of lexical entry should be annotated:

>pacte [pakt] n. m. (lat.pactum; d e pacisci, faire un pacte). Accord, convention entre Etats ou entre particuliers :
>faire, rompre un pacte.
>• Pacte fédéral, 
>Constitution de la Suisse.


For this input, the following annotation should be respected. Note the position of the separators after the end of each field: 

![Example Pacte](pictures/pacte.xml.png)

"Why every separators can be untagged? Because it is the purpose and strength of the CRF model to learn that different separator tokens are transitions between two fields. There is no need to tell the CRF that something is a separator, because it is apparent from the actual data. It is also more efficient to label all the separator with a neutral label" *Patrice Lopez*

In the case of grobid-dictionaries, these separators could be just not annotated and then they will be automatically considered as tagged with \<pc> element. In case, of automatically generated annotated data, these seperators are annotated with <pc> element. 
A \<pc> tag should be removed, if the seperator (dot, coma, pipes,..) doe not represent a transition between two fields. 

## Cascading annotation

Grobid does not support the sequence annotation of nested structures. This implies the need to have annotated data that do not contain nested TEI elements (the root element of the level and \<lb/> do not count).
In the follwing sections, an example of annotation of raw document and raw text could be followed for each level:

### Dictionary Segmentation
Four TEI elements could be used in this level:
* \<header>
* \<body>
* \<footer>
* \<other>

*N:B:* sdef

### Dictionary Body Segmentation
Two TEI elements could be used in this level:
* \<entry>
* \<other>
### Lexical Entry
Four TEI elements could be used in this level:
* \<form>
* \<etym>
* \<sense>
* \<re>
* \<other>

![Example LE](pictures/aloneBasicEnglish.png)

becomes 


![Example LE](pictures/LE.png)
