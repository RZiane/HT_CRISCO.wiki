[Script 2_parsing.py](https://github.com/RZiane/HT_CRISCO/blob/main/workflow_HT/1_segTok_macos.py)

For Phase 2, you will need to have [HOPS parser](https://github.com/hopsparser/hopsparser) installed on your computer and download the model developed for Old French using the [SRCMF corpus](https://universal.grew.fr/?corpus=UD_Old_French-SRCMF@2.12) or another model.

Input: XML file resulting from Phase 1, manually checked if needed
Requirements: HOPS installed, model for parsing downloaded

HOPS parses and tags files in [CONLLU](https://universaldependencies.org/format.html) format. The script 2_parsing.py renumbers tokens and sentences in the XML file (as those may have been changed during the checking after Phase 1), converts the XML file into CONLLU, calls HOPS to PoS tag and parse the file that it later converts back into XML and synchronises with the original XML file (to preserve the file structure, e.g. division into books, chapters and sections, the contents of the <head> tags). There will also be an option to save the temporary CONLLU and XML files if required.

Running 2_parsing.py will open an interface that will ask you upload the input file, indicate the name and location for the output file, load the model you wish to use (the Workflow was developed for [UD_Old_French-SRCMF@2.12](mailto:UD_Old_French-SRCMF@2.12) and whether and where you wish to save the temporary files (see figure 1).

![](https://github.com/RZiane/HT_CRISCO/blob/main/img/Phase2_interface.png)

_Figure 1: Interface for Phase 2 (Parsing and tagging)._

From the output XML file, you can produce a table of PoS tags and forms encountered in the file using the script make_table_from_XML-Copy2.ipynb from the [tools](https://github.com/RZiane/HT_CRISCO/tree/main/workflow_HT/tools) folder. The table can facilitate the checking and correction of the PoS annotation. At this stage we suggest that only the PoS tags (attribute udpos) be checked as the tokenisation and sentence segmentation may change over the course of the work through the workflow.