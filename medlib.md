## Format
* Single blank line separating entries
* Encoding: UTF-8

%0 Reference Type (Journal Article, Generic, Report)
%A Author (Last, First OR First Last)
%D Year
%J Journal Name
%R DOI

## Resources
* [Creating a tagged EndNote import file](http://www.msg.ucsf.edu/agard/Software/EndNote%20X1/EndNote%20X1.app/Contents/Resources/EndNote%20X1%20Help/07Import/Creating_a_TaggedENImprtFl.htm)
* [DOI in pdf metadata](https://rowanmed.libguides.com/c.php?g=477699&p=3946742)
* [Extracting PDF metadata and text with python](https://www.blog.pythonlibrary.org/2018/04/10/extracting-pdf-metadata-and-text-with-python/)
* [Convert absolute attachment links to relative links](https://community.endnote.com/t5/EndNote-How-To/attached-pdf-issues-when-importing-ris-into-X6/td-p/44189)

## Code
* PyQt can display pdfs with Poppler ([StackOverflow](https://stackoverflow.com/questions/51945572/python-gui-to-display-pdf-file-with-options))
* wxPython-Phoenix has a pdfviewer class ([ref](https://github.com/rk700/PyMuPDF/wiki/GUI-scripts-to-display-a-PDF-using-wxPython-or-Tkinter))
* [PyMuPDF](https://github.com/rk700/PyMuPDF) is a robust pdf library with some dependencies
* [PySimpleGUI](https://github.com/MikeTheWatchGuy/PySimpleGUI) may have potential (unsure if supports PDF), and can be included with a single file (it's a wrapper for tkinter and qt)
* tkinter doesn't seem to have much that could display pdfs, though could certainly display pdf metadata