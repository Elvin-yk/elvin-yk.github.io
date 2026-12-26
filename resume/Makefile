LATEX ?= pdflatex
TARGET = ../assets/Kye_s_Resume.pdf

.PHONY: all pdf sync clean

all: pdf

pdf: main.tex
	$(LATEX) -interaction=nonstopmode -halt-on-error main.tex
	$(LATEX) -interaction=nonstopmode -halt-on-error main.tex

sync: pdf
	cp main.pdf $(TARGET)

clean:
	rm -f main.aux main.log main.out main.fls main.fdb_latexmk main.synctex.gz main.pdf
