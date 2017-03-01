### Embedding fonts
The command `ps2pdf` will probably help embed most fonts into the document, but it might not get them all, in which case, the solution here: http://tex.stackexchange.com/a/246781, solved it for me.

### Provide a short caption for figures and tables
Keeps the list of figures and tables (needed by Imperial), concise and more relevant.
```tex
\caption[short summary to go in list]{Full caption that appears next to image}
```

### Hepthesis bugs:
#### Whitespace inserted when a table environment created.
In my version of the hepthesis class, the table environment was redefined as:
```
\let\@oldtable\table                                                            
\let\@oldendtable\endtable                                                      
\renewenvironment{table}[1][tbp]{%                                              
  \vspace{0.4cm}%                                                               
  \@oldtable[#1]%                                                               
  \begin{center}%                                                               
}{%                                                                             
  \end{center}%                                                                 
  \@oldendtable%                                                                
  \ignorespacesafterend%                                                        
} 
```
See that random `\vspace` inserted above the oldtable environment?  It won't float with the table, but appears in the text itself.

Redefining tje table environment again in my thesis.cls removed the issue:
```
\renewenvironment{table}[1][tbp]{%                                                 
  \@oldtable[#1]%                                                                  
  \begin{center}%                                                                  
}{%                                                                                
  \end{center}%                                                                    
  \@oldendtable%                                                                   
  \ignorespacesafterend%                                                           
} 
```
#### Additional full-stops added after figure / table / section numbers when working with appendix.
Add the following in your thesis.cls file:
```
\KOMAoptions{numbers=noenddot}                                                     
```

### Tip: Insert floats by encasing the float contents in a newcommand and putting that into the text
For each chapter, set up two tex files, one for the text (eg. theory.tex) and one to declare the floats (figs/theory.tex).  `\input` the one for floats at the start of the text file.
In the float file prepare the floats as new commands, eg:
```latex
\newcommand{\FigTheoryMuonDecayCloudChamber}{                                      
\begin{figure}[tb]                                                                 
\centering                                                                          
\includegraphics[width=0.95\textwidth]{figs/theory/EarlyCloudChamberMuonDecay.pdf}
\caption[One of the earliest cloud chamber photographs of a muon, taken in 1940~\cite{Williams1940102}.]{
One of the earliest cloud chamber photographs of a muon, taken in 1940~\cite{Williams1940102}.
In the left-most image the muon enters the chamber at point A and travels to point F, where it eventually decays to an electron which can be seen faintly leaving the image at point G.
\label{fig:theory:muonCloudChamber}}                                                
\end{figure}                                                                       
} 
```
and now you can move the images around within the text with less chance of creating bugs as you do:
```latex
\FigTheorMuonDecayCloudChamber
As can be seen in Fig.~\ref{fig:theory:muonCloudChamber}.....
```
It's often necessary to change where the float is inserted to help placement on the final page.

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