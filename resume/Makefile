PDFLATEX ?= pdflatex
XELATEX ?= xelatex
TARGET_EN = ../assets/Kye_s_Resume.pdf
TARGET_ZH = ../assets/Kye_s_Resume_zh.pdf

.PHONY: all en zh sync sync-zh clean

all: en zh

en: main.tex
	$(PDFLATEX) -interaction=nonstopmode -halt-on-error main.tex
	$(PDFLATEX) -interaction=nonstopmode -halt-on-error main.tex

zh: main_zh.tex
	$(XELATEX) -interaction=nonstopmode -halt-on-error main_zh.tex
	$(XELATEX) -interaction=nonstopmode -halt-on-error main_zh.tex

sync: en
	cp main.pdf $(TARGET_EN)

sync-zh: zh
	cp main_zh.pdf $(TARGET_ZH)

clean:
	rm -f main.aux main.log main.out main.fls main.fdb_latexmk main.synctex.gz main.pdf \
	      main_zh.aux main_zh.log main_zh.out main_zh.fls main_zh.fdb_latexmk main_zh.synctex.gz main_zh.pdf
