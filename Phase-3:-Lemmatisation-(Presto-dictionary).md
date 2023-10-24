### [Script 3_lemma.py](https://github.com/RZiane/HT_CRISCO/blob/main/workflow_HT/3_lemma.py)

This script uses Presto dictionary (or another dictionary file structured in the same way) to lemmatise the UD tagged XML file produced at the end of Phase 2.

Input file: corrected XML file resulting from Phase 2.

Requirements: Dictionary and conversion table downloaded.

When you run the script 3_lemma.py, an interface will open that will ask you to upload the input file, the dictionary and the conversion table and to indicate the name and location of the output file.

The script matches the form and the UD PoS of each token with the form, PoS and lemma or lemmata in the dictionary. In the output file, some tokens will not be lemmatised if the form and UD PoS do not correspond to a lemma in the dictionary. The attribute NoMatchingPresto="Word" will be added if the form does not feature in the dictionary; if the form is present but with a different PoS, the attribute will be NoMatchingPresto="PoS". In these cases, lemma will need to be supplied manually; to identify unlemmatized tokens, you will need to search for lemma=“_”. If more than one lemma is possible for a form, the lemmata will be listed in the attribute separated by three slashes (///). See figure 1 for examples.

![](https://github.com/RZiane/HT_CRISCO/blob/main/img/lemmatisation.PNG)

_Figure 1: Potential lemmatisation problems_

It is essential to resolve ambiguities and supply missing lemmata manually in order to progress with the Workflow. This stage of the correction often permits to spot further errors in transcription and/or UD PoS annotation of the text that may have been missed during verification after Phases 1 and 2. 

