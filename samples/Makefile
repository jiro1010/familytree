
Dir ?= /tmp/familytree
Tgt = ${Dir}/Crawley.pdf ${Dir}/Victoria.pdf

include ../cmd.mk

all: ${Tgt}
	for i in Asai Tokugawa; \
	do ${MAKE} -C ${CURDIR}/$${i} $@; done

clean:
	${RM} *~ ${Tgt}
	for i in Asai Tokugawa; \
	do ${MAKE} -C ${CURDIR}/$${i} $@; done

install: all
	install -m 444 -pD -t ${InstallDir}/source/latex/${Name} ${Tgt}
	for i in Asai Tokugawa; \
	do ${MAKE} -C ${CURDIR}/$${i} $@; done

${Tgt}: ${Dir}/%.pdf: %.tex ${Dir}/familytree.sty
	$(call Latex, $<)
	$(call Latex, $<)
	cd ${Dir}; ${DVIPDFMX} $(basename $<).dvi
