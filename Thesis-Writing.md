### Embedding fonts
The command `ps2pdf` will probably help embed most fonts into the document, but it might not get them all, in which case, the solution here: http://tex.stackexchange.com/a/246781, solved it for me.

### Provide a short caption for figures and tables
Keeps the list of figures and tables (needed by Imperial), concise and more relevant.
```tex
\caption[short summary to go in list]{Full caption that appears next to image}
```

### Hepthesis bugs:
- Whitespace inserted when a table environment created.
- Additional full-stops added after figure / table / section numbers when working with appendix

### Tip: Insert floats by encasing the float contents in a newcommand and putting that into the text

### Use the acronym package

### Don't use bibtex, use biblatex
It's better in so many ways and easier to customise

### Save the TCanvas for all root plots in a root file. 
It's much easier to change the axis title, zoom in on some region, etc, etc later on this way.