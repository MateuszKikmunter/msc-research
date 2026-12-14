LATEXMK ?= latexmk

.PHONY: all
all: poster.pdf

poster.pdf: poster.tex assets/tu-dublin-logo.png
	mkdir -p .build
	$(LATEXMK) -xelatex -interaction=nonstopmode -halt-on-error -outdir=.build poster.tex
	cp .build/poster.pdf poster.pdf
