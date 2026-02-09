run: test.pdf
	zathura test.pdf
test.pdf: test.qmd
	quarto render test.qmd
clean:
	rm test.pdf
