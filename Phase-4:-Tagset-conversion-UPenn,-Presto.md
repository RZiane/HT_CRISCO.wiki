[4_convTagsets.py](https://github.com/Corpus-Diachroniques-CRISCO/HT-CRISCO/blob/main/workflow_HT/4_convTagsets.py)

This scripts adds attributes for UPenn and Presto PoS tagsets (uppos and udpos) to offer a more refined analysis. 

Requirements: Dictionary ([original](https://unicloud.unicaen.fr/index.php/s/NSkPrcaZ3Rx2t9P) or [revised](https://unicloud.unicaen.fr/index.php/s/YgfYJenQMKD8bEC) versions) and [tagset conversion table](https://unicloud.unicaen.fr/index.php/s/CAdFCbGgGKFHrai) downloaded.

Running the script will open an interface that will ask you to upload the input file, the dictionary and the conversion table and to indicate the name and the location of the output file.
For some PoS (such as verbs, pronouns, determiners) the script refers to the dictionary; some PoS (nouns, adverbs, prepositions) are converted automatically. If several options are available and disambiguation (see below) was not possible, the options are listed in the attribute separated by three slashes (///). If the conversion  was not possible, an underscore will be added to the value of the PoS attribute (see figure 1).

![](https://github.com/Corpus-Diachroniques-CRISCO/HT-CRISCO/blob/main/img/tagset-conversion.PNG)

_Figure 1: Potential problems during tagset conversion_

Additionally, the script disambiguates some verb forms between past participles and conjugated forms based on the syntactic function and the relationship to other words in the sentence (attribute ambiguite is added in this case and we recommend checking tokens containing this attribute manually). UPenn system requires to distinguish between singular and plural common and personal nouns, and the script annotates plurals in (attribute annot_PL is added to the token in this case) based on some rules. To finetune the analysis of the nouns, the annotator can go over them manually.
