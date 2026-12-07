FILES = banner.jpg \
	icon.png \
	Loc.csv \
	modinfo.json \
	thefont.asset \
	Ukrainian_Language.cs

.PHONY: all
all: Ukrainian_Language.rmod

.PHONY: package
package: Ukrainian_Language.rmod

Ukrainian_Language.rmod: ${FILES}
	zip -r -o $@ $^

.PHONY: clean
clean:
	rm Ukrainian_Language.rmod
