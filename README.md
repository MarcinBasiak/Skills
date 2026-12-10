# Agent Skills — C++ Coverage (`gcov`/`lcov`) & Code Review

Zbiór **13 skilli** w standardzie [Agent Skills](https://agentskills.io) / [skills.sh](https://skills.sh) do pracy agentów AI nad projektami **C/C++**:
- podnoszenie pokrycia **linii, funkcji i gałęzi (branches)** z `gcov` / `lcov` / `gcovr` / `llvm-cov` oraz GoogleTest,
- **code review kodu C++** (C++ Core Guidelines, Modern C++20/23/26, bezpieczeństwo pamięci, `clang-tidy` / `cppcheck`).

## Szybka instalacja (`skills.sh`)

Instalacja wszystkich skilli naraz do projektu:

```bash
npx skills add MarcinBasiak/Skills --skill '*'
```

Instalacja wybranych skilli (np. zestaw startowy pod pokrycie + review C++):

```bash
npx skills add MarcinBasiak/Skills \
  --skill lcov-analysis \
  --skill cpp-testing \
  --skill test-gap-audit \
  --skill cpp-coding-standards \
  --skill modern-cpp \
  --skill code-review-cpp \
  --skill static-analysis
```

---

## 1. `gcov` / `lcov` oraz pokrycie linii, funkcji i gałęzi

| Skill | Ścieżka | Źródło upstream | Zastosowanie | Uwagi |
|---|---|---|---|---|
| `lcov-analysis` | [`skills/lcov-analysis`](skills/lcov-analysis/SKILL.md) | `testland/qa` | Parsowanie LCOV `.info` (`LF`/`LH` linie, `FNF`/`FNH` funkcje, `BRF`/`BRH` gałęzie) i Cobertura XML, skrypty Python + bramki per-plik | Najlepszy punkt startowy do analizy linii, funkcji i gałęzi. |
| `code-coverage-with-gcov` | [`skills/code-coverage-with-gcov`](skills/code-coverage-with-gcov/SKILL.md) | `gadievron/raptor` | Flagi `--coverage` w Makefile/CMake, `gcov`, raporty HTML `gcovr` | W przykładach używa wrappera `libexec/raptor-run-sandboxed` — w swoim projekcie zamień na bezpośrednie wywołania `g++`/`make`/`gcov`/`gcovr` (lub własny sandbox). |
| `line-execution-checker` | [`skills/line-execution-checker`](skills/line-execution-checker/SKILL.md) | `gadievron/raptor` | Narzędzie C++17 `line_checker.cpp` sprawdzające w `.gcda`/gcov wykonanie konkretnych `plik.cpp:linia` | Samodzielny kod C++17. |
| `coverage-diff-reporter` | [`skills/coverage-diff-reporter`](skills/coverage-diff-reporter/SKILL.md) | `testland/qa` | Porównanie pokrycia linii i gałęzi PR vs `main` per-plik | Współpracuje z `lcov-analysis`. |
| `coverage-analysis` | [`skills/coverage-analysis`](skills/coverage-analysis/SKILL.md) | `trailofbits/skills` | Analiza niepokrytych regionów i blokerów gałęzi (`gcov`/`gcovr`/`llvm-cov`) | Silny nacisk na fuzzing, ale sekcje `gcov`/`llvm-cov` są bardzo przydatne też dla testów jednostkowych. |
| `test-gap-audit` | [`skills/test-gap-audit`](skills/test-gap-audit/SKILL.md) | `github/awesome-copilot` | Audyt luk testowych (brakujące ścieżki, słabe asercje, obsługa błędów) + `scripts/coverage_map.py` | Pomaga dopisywać sensowne testy zamiast sztucznego nabijania procentów. |
| `cpp-testing` | [`skills/cpp-testing`](skills/cpp-testing/SKILL.md) | `affaan-m/ecc` | Workflow testowania C++17/20: GoogleTest / GoogleMock, CMake/CTest, TDD, coverage i sanitizery | Samodzielny skill wykonawczy do pisania testów C++. |

---

## 2. Code review kodu C++

| Skill | Ścieżka | Źródło upstream | Zastosowanie | Uwagi |
|---|---|---|---|---|
| `cpp-core-guidelines-review` | [`skills/cpp-core-guidelines-review`](skills/cpp-core-guidelines-review/SKILL.md) | `openharmonyinsight/openharmony-skills` | Równoległe review C++ według pełnych **C++ Core Guidelines** (17 sekcji referencyjnych + szablon subagenta) | W pełni samodzielny (19 plików). |
| `cpp-coding-standards` | [`skills/cpp-coding-standards`](skills/cpp-coding-standards/SKILL.md) | `affaan-m/ecc` | Standardy C++17/20/23 (RAII, immutability, type safety, value semantics, przykłady DO/DON'T) | Lekki i samodzielny. |
| `modern-cpp` | [`skills/modern-cpp`](skills/modern-cpp/SKILL.md) | `trailofbits/skills` | Idiomy C++20/23/26, 30+ antywzorców, hardening kompilatora i bezpieczeństwo pamięci | Samodzielny (7 plików). |
| `code-review-cpp` | [`skills/code-review-cpp`](skills/code-review-cpp/SKILL.md) | `noorqureshi/security-skills` | Zwięzła checklista security review C/C++ (buffer overflow, UAF, integer overflow, format strings, dangling references, ASan) | Krótki i konkretny. |
| `static-analysis` | [`skills/static-analysis`](skills/static-analysis/SKILL.md) | `mohitmishra786/low-level-dev-skills` | Konfiguracja i triage `clang-tidy`, `cppcheck`, `scan-build` oraz `compile_commands.json` | Deterministyczne wsparcie dla review C++. |
| `c-review` | [`skills/c-review`](skills/c-review/SKILL.md) | `trailofbits/skills` | Głębokie security review C/C++ (memory corruption, integer overflows, race conditions) | Uwaga: `SKILL.md` odwołuje się do skryptów z nadrzędnego pluginu `trailofbits/skills` (`../../workflows/c-review.js`); tutaj działa jako referencja (pełna wersja: `npx skills add trailofbits/skills --skill c-review`). |
