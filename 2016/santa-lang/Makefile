SANTA ?= santa
PROGRAMS := $(wildcard *.santa)

.PHONY: test test-slow fmt check

test-slow: SANTA_FLAGS = -s
test test-slow:
	@if [ -z "$(SANTA_FLAGS)" ]; then echo 'Days 05 and 14 only have @slow tests. Run make test-slow to include them.'; fi
	@set -e; test -n "$(PROGRAMS)"; \
	for program in $(PROGRAMS); do \
		printf '\n%s\n' "$$program"; \
		"$(SANTA)" -t $(SANTA_FLAGS) "$$program"; \
	done

fmt:
	"$(SANTA)" fmt --check .

check:
	"$(SANTA)" check $(PROGRAMS)
