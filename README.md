# Management P&L Dashboard — XPBucks Controlling (Power BI)

*Versão em português: [README.pt-BR.md](README.pt-BR.md)*

A management **profit and loss (P&L / DRE)** report for the XPBucks board: revenue, expenses, margins, net income, a comparison between branches (São Paulo, Rio de Janeiro and Florianópolis) and variances against budget, forecast and prior year. The project is in **PBIP** format (PBIR report + TMDL model), so it is versioned as text, and every figure in the report was reconciled against the source workbook by automated tests.

| Executive overview | Management P&L |
|---|---|
| ![Executive overview](docs/img/pagina-1.png) | ![Management P&L](docs/img/pagina-2.png) |

| Revenue | Expenses | Branches |
|---|---|---|
| ![Revenue](docs/img/pagina-3.png) | ![Expenses](docs/img/pagina-4.png) | ![Branches](docs/img/pagina-5.png) |

The report itself is in Portuguese (pt-BR).

## Highlights

- **13-line P&L** with native subtotals, *Selection / Year to date / Full year* modes, vertical and horizontal analysis.
- **Like-for-like comparisons:** budget and prior year only use months that have Actuals. Actuals end in May 2023, so no KPI compares five months of Actuals with twelve months of budget, and missing data shows as blank, never as a 100% drop.
- **Net income waterfall** that closes exactly on net income, Top 8 variances by account and text insights generated in DAX.
- **Lean star schema:** 9 tables, 10 one-to-many single-direction relationships and a single Actuals fact table fed by 9 staging queries that are not loaded.

## Data model

| Table | Role | Grain |
|---|---|---|
| `fLancamentos` | Actuals (union of the 9 source sheets) | month × account × branch: 3,741 rows, Jan 2021 – May 2023 |
| `fOrcamento`, `fPrevisao` | Budget and Forecast | same grain: 4,644 rows each, Jan 2021 – Dec 2023 |
| `dPlanoConta` | Chart of accounts, sign (`tipoLancamento`) and P&L group | 129 accounts |
| `dEstruturaDRE` | Management P&L structure | 39 rows |
| `dFilial` | Branches | 3 |
| `dCalendario` | Calendar marked as date table, generated from the fact tables | 1,095 days (2021–2023) |
| `dDRE`, `dPeriodo` | Presentation selectors (no relationships) | 13 rows / 3 modes |

Values are signed by account nature (`valor × tipoLancamento`): revenue is positive and costs/expenses are negative, so a positive budget impact is always favourable. Full rules in [docs/regras-negocio.md](docs/regras-negocio.md) and the measure catalogue in [docs/medidas-executivas.md](docs/medidas-executivas.md) (Portuguese).

## How to open

1. Install a recent **Power BI Desktop** with PBIP support.
2. Clone the repository. If you clone it to `C:\Projetos\PowerBI\ProjetoBI`, the project opens and refreshes with no changes.
3. Anywhere else: open `DRE Moderno.pbip`, go to **Home → Transform data → Edit parameters**, set `pArquivoBase` to the **absolute** path of `data/processed/BaseDados_Tratada.xlsx` (Power Query does not accept relative paths) and click **Refresh**.

Every query reads the workbook only through the `pArquivoBase` parameter; there is no other hard-coded path in the model.

**Data source:** dataset of the P&L challenge from the **Xperiun** data analytics course, published with authorization. The XPBucks company and the business brief are part of the challenge. `scripts/prepare_workbook.py` builds the cleaned copy from the original workbook without changing it: it removes empty rows and unnamed columns and keeps account codes as text.

## Data validation & quality assurance

A dashboard is only useful if the numbers are right, so each layer was validated **independently of the implementation**: expected values are recomputed in Python (with `Decimal`) straight from the original workbook and compared with the model running in Power BI Desktop through read-only DAX queries.

| Layer | What is checked | Result |
|---|---|---|
| Source → cleaned copy | Every key, date and value of the 12 monthly tables | 188 table/month combinations identical; max difference R$ 0.0000000005 |
| Historical coverage | Whether missing Actuals after May 2023 come from the source or the model | Confirmed in the source for all 3 branches; not a load, relationship or filter issue |
| Financial aggregations | Actual, budget and forecast by P&L group × month × branch | **2,424 aggregations** reconciled; max difference R$ 0.00000001 (tolerance R$ 0.01) |
| P&L lines | The 13 lines and all subtotals, by month and branch | **2,535 results** reconciled |
| P&L in the three modes | Actual, comparable budget, prior year, impact, vertical and horizontal analysis | **29,484 checks** in 4,212 contexts |
| Executive KPIs | Prior-year and budget comparisons by year, month, branch and consolidated | **4,992 checks** in 156 contexts; max difference < R$ 0.00000005 |
| Accounts and insights | Impact of each of the 43 accounts, Top 8 ranking and worst expense variance | Reconciled to Excel |
| Edge cases | Month without Actuals, year without prior base, zero denominator | 324 checks in 108 contexts: blank, never −100% |
| Measures | All 144 measures in total, by year and by branch | Evaluate without errors |
| Model (TMDL) | Deserialisation with the official TOM, date table, cardinality, direction and relationship types | Passed: 9 tables, 10 relationships |
| Report (PBIR) | Official Microsoft schemas and each visual's references to the model | Passed |
| Rendering | 5 pages opened in Desktop, year and branch/month filters exercised | Visually inspected |

**Defects the tests caught and that were fixed:** *Crescimento Receita %*, *Variação YoY %* and *DRE AH %* returned −100% in months without Actuals; they now return blank. An early version of the M queries had types without the `type` prefix, fixed before the functional tests.

**Model simplification regression (2026-11-09):** the 9 intermediate tables became non-loaded staging queries and 8 legacy tables were removed (`scripts/simplify_model.py`). After a full refresh in Desktop, the P&L and calendar reconciliations and the evaluation of the 144 measures passed with no differences.

### Reproduce

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r tests/requirements.txt
.\.venv\Scripts\python.exe scripts/validate_project.py         # JSON, PBIR schemas and references
pwsh -File scripts/validate_tmdl.ps1                            # TMDL deserialisation via TOM (.NET 8)

# With the project open in Desktop (port and database of the local instance):
pwsh -File tests/check_dre_live.ps1      -Port <port> -Database <id>
pwsh -File tests/check_calendar_live.ps1 -Port <port> -Database <id>
pwsh -File tests/check_measures_live.ps1 -Port <port> -Database <id>
```

`scripts/setup_tom.py` downloads Microsoft's official TOM/ADOMD libraries for local use, without a global install. Tests that re-read the original workbook need the `DRE_SOURCE_XLSX` variable with its path. Details in [tests/README.md](tests/README.md) and [docs/auditoria-dax-cobertura.md](docs/auditoria-dax-cobertura.md).

**Stated limits:** the validation shows that the report faithfully reproduces the source data and the documented rules. It is not an accounting audit of the source. Publishing to the Power BI Service and the mobile app was not tested. The remote schema of `.pbi/localSettings.json` returns HTTP 404 on Microsoft's server, so that file has no schema validation.

## Repository structure

```text
├── DRE Moderno.pbip
├── DRE Moderno.Report/          # PBIR report: 5 pages
├── DRE Moderno.SemanticModel/   # TMDL model: tables, measures, relationships, Power Query
├── data/processed/              # cleaned workbook read through pArquivoBase
├── docs/                        # business rules, data dictionary, measures, audits and tests (Portuguese)
├── scripts/                     # data preparation, validations, migrations and export
└── tests/                       # independent reconciliations (Python and PowerShell)
```

Documentation (Portuguese): [business rules](docs/regras-negocio.md) · [data dictionary](docs/dicionario-dados.md) · [measure catalogue](docs/medidas-executivas.md) · [coverage and DAX audit](docs/auditoria-dax-cobertura.md).

## How it was built

I built this project with the help of AI assistants for generating PBIR/TMDL code, DAX and test scripts. I defined the business rules and modelling decisions, and I reviewed and validated the results in Power BI Desktop. The model is in PBIP format precisely so that every change can be traced as text.

## Author

**Isaias Oliveira** · [LinkedIn](https://www.linkedin.com/in/isaias-oliveira-a4086558/)

## License

Code, Power BI project definitions, scripts and documentation under the [MIT License](LICENSE). The data in `data/processed/` is **not** covered by the MIT License: it belongs to the Xperiun challenge and is published with authorization, for study and portfolio purposes only. See [DATA_NOTICE.md](DATA_NOTICE.md).
