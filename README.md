# Koudai Aono — Python · Developer Tools · OSS

I'm looking for a full-time role building developer tools, such as code generation, static analysis, language tooling, SDKs, or AI coding tools. The tools don't have to be for Python.
Contact: [koxudaxi.dev](https://koxudaxi.dev) · [koxudaxi@gmail.com](mailto:koxudaxi@gmail.com) · [LinkedIn](https://www.linkedin.com/in/koxudaxi/)

## 🛠️ [datamodel-code-generator](https://github.com/datamodel-code-generator/datamodel-code-generator) [![PyPI downloads](https://img.shields.io/pypi/dm/datamodel-code-generator?label=PyPI%20downloads)](https://pypistats.org/packages/datamodel-code-generator)
- I created it in [2019](https://github.com/datamodel-code-generator/datamodel-code-generator/commit/153b5672ee1f52a766a4a433507fcd02aae0f2d8) and have been its lead maintainer since
- Generates Pydantic v2 `BaseModel`, Pydantic v2 `dataclass`, `dataclasses`, `TypedDict`, and `msgspec.Struct` from OpenAPI, JSON Schema, GraphQL, and other schemas
- Since 0.84, also generates FastAPI server and HTTP client packages
- Also documented for AI coding agents: [llms.txt](https://datamodel-code-generator.koxudaxi.dev/llms.txt) and a [coding-agent skill](https://github.com/datamodel-code-generator/datamodel-code-generator/blob/main/docs/coding-agent-skill.md)
- Used by [openai/codex](https://github.com/openai/codex/blob/205d37a20f742b0bf8e191622bd07c43f567ea49/sdk/python/scripts/update_sdk_artifacts.py#L558-L590) (Codex SDK), [kirodotdev/KiroCrew](https://github.com/kirodotdev/KiroCrew/blob/7715d9af5042b888169026f731f84ccecc665d5b/packages/crew-sdk/tools/regenerate.sh#L64-L70) (by AWS), [pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai/blob/82802747e680a6faadf6cacecd64e658efd5efca/src/pydantic_ai_harness/pydantic_ai_harness/dynamic_output/_codegen.py#L580-L627), [modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk/blob/c9356a2a8fb805ac2202e44c05371cf005edc923/scripts/gen_surface_types.py), [apache/airflow](https://github.com/apache/airflow/blob/f1ac27af8b53e7d3ca7ff710c4f4413599bd1535/airflow-ctl/pyproject.toml#L148-L172), [DataDog/integrations-core](https://github.com/DataDog/integrations-core/blob/master/docs/developer/meta/config-models.md), and [more](https://github.com/datamodel-code-generator/datamodel-code-generator#-projects-that-use-datamodel-code-generator)

## 🔭 Currently Building
- [`heki`](https://github.com/koxudaxi/heki) — static checker for Python, written in Rust. It follows calls across files to find side effects and checks the architecture rules you declare. Runs in datamodel-code-generator's CI
- [`satyrn-agent`](https://github.com/satyrn-ai/satyrn-agent) — coding agent from the Satyrn AI community that runs open models locally. I lead its implementation, working on the Python package, CLI, and tests

## 🐍 PEP 750 Co-author
Co-author of **[PEP 750 – Template Strings (t-strings)](https://peps.python.org/pep-0750/)**.
t-strings shipped with **Python 3.14**.

## 🗓️ Talks (Selected)
- 🇵🇱 **[EuroPython 2026](https://ep2026.europython.eu/session/beyond-optional-in-real-world-projects-missing-none-and-unset/)** — Kraków · Jul 2026
- 🇺🇸 **[PyCon US 2026](https://us.pycon.org/2026/schedule/presentation/28/)** — Long Beach · May 2026
- 🇯🇵 **[PyCon JP 2025 — Invited Talk](https://2025.pycon.jp/en/timetable/talk/TSUPAD)** — Hiroshima · Sep 2025
- 🇺🇸 **[PyCon US 2025](https://us.pycon.org/2025/schedule/presentation/13/)** — Pittsburgh · May 2025
- 🇨🇿 **[EuroPython 2025](https://ep2025.europython.eu/session/type-hints-in-real-world-projects-maintenance-improvement)** — Prague · Jul 2025
- _Past:_ "Enhancing Decorators with Type Annotations" ([PyCon US 2024](https://us.pycon.org/2024/schedule/presentation/42/) · [EuroPython 2024](https://ep2024.europython.eu/session/enhancing-decorators-with-type-annotations-techniques-and-best-practices/))

## 🧰 Other OSS
- [`fastapi-code-generator`](https://github.com/koxudaxi/fastapi-code-generator) — FastAPI server scaffold from an OpenAPI spec (archived, superseded by datamodel-code-generator)
- [`pydantic-pycharm-plugin`](https://github.com/koxudaxi/pydantic-pycharm-plugin) — featured on the JetBrains PyCharm Blog
- [`poetry-pycharm-plugin`](https://github.com/koxudaxi/poetry-pycharm-plugin) — bundled with PyCharm since 2021.3
- [`ruff-pycharm-plugin`](https://github.com/koxudaxi/ruff-pycharm-plugin) — first-class Ruff workflow in PyCharm
- [`t-linter`](https://github.com/koxudaxi/t-linter) · [`tstring-html`](https://github.com/koxudaxi/tstring-html) — t-strings tooling in Rust

## 🤝 Sponsoring
If your team relies on any of the projects above, sponsoring is the most direct way to support long-term maintenance, compatibility updates, releases, and documentation.

[![Sponsor](https://img.shields.io/badge/Sponsor-blue?style=for-the-badge)](https://github.com/sponsors/koxudaxi)
