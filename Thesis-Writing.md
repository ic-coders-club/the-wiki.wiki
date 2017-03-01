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

### Column alignment
The siunitx package provides some really fantastic column alignment options. dcolumn allows you to algin about decimal points, but siunitx allows alignment at decimal points, exponents and much more.

### Don't use bibtex, use biblatex
It's better in so many ways and easier to customise.
Here's an example set of biblatex options that produced nice references for my (Ben Krikler's) thesis:
```
\usepackage[backend=bibtex,sorting=none,backref=true,backrefstyle=two,date=year]{biblatex}
```
I used the bibtex backend so I could use my existing bibliography database file.

### Save the TCanvas for all root plots in a root file. 
It's much easier to change the axis title, zoom in on some region, etc, etc later on this way.