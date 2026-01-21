
SHELL :=/bin/bash
PROJECT := $(shell basename `pwd`)

PROJECT=l4

TEX=xelatex --shell-escape
BIBTEX=biber --bibencoding=UTF8 -f
#BIBTEX=bibtex8 
BUILDBIB=$(BIBTEX) $(PROJECT)
BUILDTEX=$(TEX) $(PROJECT).tex
CUR=current

all:
	$(BUILDTEX)
#	$(BUILDBIB)
#	sed -i.back -f subst $(PROJECT).bbl
#	$(BUILDTEX)
	$(BUILDTEX)
#	cp $(PROJECT).pdf $(OUT).pdf

clean:
	rm -f *.log *.aux *.dvi *.blg *.ilg *.toc *.lof *.lot *.idx *.ind *.nav *.out *.snm *.vrb *.gnuplot *.table
semiclean:
	rm -f *.log *.aux *.dvi *.blg *.ilg *.toc *.lof *.lot *.idx *.ind *.nav *.out *.snm *.vrb *.gnuplot *.table

current:
	sed 's/cont/curr/' $(PROJECT).tex > $(CUR).tex
	$(TEX) $(CUR).tex
	$(TEX) $(CUR).tex



