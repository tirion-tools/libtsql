# libtsql

C++ T-SQL lexer, SqlScriptDOM-compatible parser (`TSql130`–`TSql180`, `TSqlFabricDW`), and editor completion/syntax-classification layer. Maintained by [Tirion](https://tirion.tools) for [Calliper](https://github.com/tirion-tools/calliper).

## Components

- **`tsql::tsql`** (default): fast T-SQL lexer preserving exact byte offsets for identifier rewriting and anonymization (`tsql::tokenize`, `tsql::is_keyword`, `tsql::anonymize_identifiers`).
- **`tsql::ast` & `tsql::parser`** (`-DTSQL_BUILD_PARSER=ON`): ANTLR 4 parsers generated from SqlScriptDOM grammars returning a typed AST and parse errors (`tsql::parse`).
- **`tsql::editor`** (`-DTSQL_BUILD_PARSER=ON`): incremental `Document` buffer, grammar-aware autocompletion (`Complete`), syntax classification (`Classify`), and idle background parsing (`ParseAhead`).

## Usage

```cpp
#include <tsql/tsql.hpp>

auto tokens = tsql::tokenize("SELECT [Customer].name FROM Customer");
auto out = tsql::anonymize_identifiers(
    "SELECT [Customer].name FROM Customer",
    {{"customer", "Tbl_1"}, {"name", "Col_1"}});
```

```cmake
add_subdirectory(libtsql)
target_link_libraries(my_app PRIVATE tsql::tsql) # or tsql::parser / tsql::editor
```

## Build

```sh
cmake -B build
cmake --build build -j
ctest --test-dir build
```

Pass `-DTSQL_BUILD_PARSER=ON` to build the AST, parsers, and editor layer (requires CMake 3.28+, Python 3, and Java at build time; installed CMake packages carry pre-generated headers and the ANTLR 4 C++ runtime).

## Reference

See [`docs/reference.md`](docs/reference.md) for the parser and editor APIs, catalog conventions, measured completion latency benchmarks, and CMake build options.

## License

MIT ([`LICENSE`](LICENSE)).
