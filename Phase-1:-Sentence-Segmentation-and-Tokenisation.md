Script 1_segTok.py

This script converts a TXT file into XML, while structuring it into divisions (books, chapters and sections) and segmenting it into sentences and tokens.
Input file: TXT file containing the digitised text you would like to enrich with syntactic annotation and lemmatisation
Headers can be placed between the opening and closing <head> tags, in a separate paragraph.

Any editorial interventions may be indicated by the XML-TEI correction sequence (these tags will be taken into account during conversion to XML):
<choice><sic>a</sic><corr>à</corr></choice>

Paragraphs can be indicated by two line breaks (the script will automatically create a <p> element).
If you would like to indicate original pagination in the TXT file, you can do so by placing the page/folio number between two sets of four hash signs (the pagination will not, however, be preserved in the XML file). If the paragraph continues on the new page, the text should be separated from the line number by two line breaks; if, however, a new paragraph starts, three line breaks should be used. See figures 1 and 2.

