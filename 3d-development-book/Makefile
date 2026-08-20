# Makefile for 3D Development Masterclass

PDF = main.pdf
TEX = main.tex
PREAMBLE = preamble.tex
BIB = bibliography.bib

.PHONY: all clean purge view

all: $(PDF)

$(PDF): $(TEX) $(PREAMBLE) $(BIB)
	pdflatex -interaction=nonstopmode -halt-on-error main.tex
	makeglossaries main
	bibtex main
	makeindex main
	pdflatex -interaction=nonstopmode -halt-on-error main.tex
	pdflatex -interaction=nonstopmode -halt-on-error main.tex

clean:
	rm -f *.aux *.log *.toc *.out *.bbl *.bcf *.blg *.run.xml *.glg *.glo *.gls *.ist *.idx *.ilg *.ind *.acn *.acr *.alg *.idx *.fls *.fdb_latexmk

purge: clean
	rm -f $(PDF)

view: $(PDF)
	xdg-open $(PDF) &
