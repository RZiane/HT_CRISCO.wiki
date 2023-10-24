[Script 1_segTok.py](https://github.com/RZiane/HT_CRISCO/blob/main/workflow_HT/1_segTok.py)

This script converts a TXT file into XML, while structuring it into divisions (books, chapters and sections) and segmenting it into sentences and tokens.

Input file: TXT file containing the digitised text you would like to enrich with syntactic annotation and lemmatisation

Headers can be placed between the opening and closing head tags, in a separate paragraph.

Any editorial interventions may be indicated by the XML-TEI correction sequence (these tags will be taken into account during conversion to XML):

![choice](https://github.com/RZiane/HT_CRISCO/blob/main/img/choice.PNG)


Paragraphs can be indicated by two line breaks (the script will automatically create a p element).

If you would like to indicate original pagination in the TXT file, you can do so by placing the page/folio number between two sets of four hash signs (the pagination will not, however, be preserved in the XML file). If the paragraph continues on the new page, the text should be separated from the line number by two line breaks; if, however, a new paragraph starts, three line breaks should be used. See figures 1 and 2.

![txt-input](https://github.com/RZiane/HT_CRISCO/blob/main/img/TXT-input.png)

_Figure 1: Example of paginated input text_


![xml-output](https://github.com/RZiane/HT_CRISCO/blob/main/img/XML-output.png)

_Figure 2: XML output file (Phase 1)_

Running 1_segTok.py will open an interface that will ask you to upload the input file, indicate the name and path for the output file and also indicate strong punctuation for sentence segmentation (see figure 3). It will further provide options for identifying sentences that are too long and may need to be segmented manually during verification.

Please note that sentence segmentation is key to the parsing and tagging operations using HOPS parser in Phase 2. The parser uses the token as the minimal unit of analysis and the sentence as the maximum unit. It is best, as far as possible, to segment the text into as short sentences as possible.
Please note that the content of the head elements will not be tokenised and will be taken out of the syntactic analysis/lemmatisation further down the line in the Workflow.

![Phase1-interface](https://github.com/RZiane/HT_CRISCO/blob/main/img/Phase1_interface.png)

_Figure 3: Phase 1 interface._

We recommend that the tokenisation and sentence segmentation be checked as much as possible at this stage. For example, you may spot errors in tokenisation or decide to make certain word divisions more uniform as you are working through your file, e.g. you may have the word “bonheur” spelled as two words and as one word in your text and may want to make sure that they are lemmatised and treated in the same way:

![bonheur](https://github.com/RZiane/HT_CRISCO/blob/main/img/bonheur.PNG)

There will, however, be a possibility to amend tokenisation and sentence segmentation during manual verification after each Phase of the Workflow.

