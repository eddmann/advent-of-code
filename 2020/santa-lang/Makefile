SANTA ?= santa
# Day 25 still uses Santa 1.x.
PROGRAMS := $(filter-out aoc2020_day25.santa,$(wildcard *.santa))

.PHONY: test test-slow fmt check

test-slow: SANTA_FLAGS = -s
test test-slow:
	@set -e; test -n "$(PROGRAMS)"; \
	for program in $(PROGRAMS); do \
		printf '\n%s\n' "$$program"; \
		"$(SANTA)" -t $(SANTA_FLAGS) "$$program"; \
	done

fmt:
	@set -e; for program in $(PROGRAMS); do \
		"$(SANTA)" fmt --check "$$program"; \
	done

check:
	"$(SANTA)" check $(PROGRAMS)
