SANTA ?= santa
PROGRAMS := $(wildcard *.santa)

.PHONY: test test-slow fmt check

test-slow: SANTA_FLAGS = -s
test test-slow:
	@set -e; test -n "$(PROGRAMS)"; \
	for program in $(PROGRAMS); do \
		printf '\n%s\n' "$$program"; \
		"$(SANTA)" -t $(SANTA_FLAGS) "$$program"; \
	done

fmt:
	"$(SANTA)" fmt --check .

check:
	"$(SANTA)" check $(PROGRAMS)
