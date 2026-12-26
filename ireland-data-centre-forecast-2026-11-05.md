# Ireland's data-centre electricity: a forecast registered by digest

This work was produced through an AI-assisted workflow directed and reviewed by the author.

This file registers a forecast by its SHA-256 digests. The forecast's vintage date is 2026-11-05. The forecast file itself is not published, because it carries figures from EirGrid and SONI's All-Island Resource Adequacy Assessment 2026–2035 data workbook, and EirGrid has not given permission to reproduce them. This page stays as the record that the forecast was made on that day. Until 26 December 2026 it said that the forecast would be published once the terms of reuse were settled.

## What is forecast

The forecast covers data centres' metered electricity consumption in Ireland for each year from 2026 to 2030, in GWh, as the Central Statistics Office (CSO) publishes it in table MEC02. That is mains-metered use as the CSO classifies it, not all data-centre electricity in Ireland. Each year has a range, and the range carries no probability. It was to be scored against the CSO's releases by the method the protocol fixed before the forecast existed. No score will be published, because readers could not check it without the numbers.

## Digests (SHA-256)

| File | SHA-256 | What it is |
|---|---|---|
| `FORECAST.json` | `a22fb92cd00cad4068d77c256ef24d01ff06af69b676fc75666bf62307b77ea9` | The forecast as the scoring step reads it. The scoring step refuses any file with another digest. |
| `FORECAST.md` | `7c06cd494706058ba7703a46e05bc0c029087bf22d833e90ec7549d12f53ec8b` | The same forecast, as tables. |
| `PROTOCOL.md` | `a9aa63346f48e81ecd8388d486873a335400eeef6fd5f8b6173183fab7e72e0e` | The method, frozen on 2026-11-04, before the forecast existed. |
| `AMENDMENT_1.md` | `6723cec8b9613a7ed84b135f907bc96a93b817e66a079829af55922aa2284f65` | The protocol's first amendment. |
| `AMENDMENT_2.md` | `9f4716648607d8022d5aebbc883af69d629f158eb17dc899cd323405915aa62c` | Its second. |
| `AMENDMENT_3.md` | `dcc5f45b9350e832b6c15996ae22437dd2359c2aa9ce88f6bdfff948e70aa723` | Its third. |
| `irish_forecast.py` | `f64513af222f3f56ece99359cbb55fad65f21759a632c56e25718223bb913e69` | The code that made the forecast. |
| `CSO_SERIES.json` | `1b35cd2c446c20a28dc12cc296e956ee7c781bcdfda9671f174ee0ab7817e29e` | The CSO series the code read. |
| `FORECAST_LAYOUT.json` | `bb7ce7ba69075cb5aeff0e0a05859099a25c2574ae013bbaffc2726b732a1c84` | The workbook cells the code read. |
| `FREEZE.txt` | `dc7f14f9379f33f1893abba1777844ebc8382254e01ccb1be20d2f1cf2de54aa` | The freeze record. |
| `AIRAA-2026-2035_DataWorkbook.xlsx` | `dd01b76a329728739cb256316cb975df619c28863f38f234d3966aced1b7e8d1` | EirGrid and SONI's data workbook, as published at https://cms.eirgrid.ie/sites/default/files/publications/AIRAA-2026-2035_DataWorkbook.xlsx. |
| `AMENDMENT_4.md` | `1f5b827f22a6e52cb56daa5c03415777a553f22f3d5e9a1637789edaee04f29b` | Its fourth, which sets this registration by digest. |

## Sources

- Central Statistics Office, Ireland. Data Centres Metered Electricity Consumption, table MEC02 (https://ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/MEC02/CSV/1.0/en), licensed under CC BY 4.0. No CSO figure is reproduced in this file.
- EirGrid and SONI. All-Island Resource Adequacy Assessment 2026–2035, Data Workbook (https://cms.eirgrid.ie/sites/default/files/publications/AIRAA-2026-2035_DataWorkbook.xlsx). No EirGrid figure is reproduced in this file.

## AI assistance, conflicts and limitations

This registration and the forecast it fixes were produced through an AI-assisted workflow directed and reviewed by the author. AI systems supported tasks such as research, drafting, coding and review. The systems used are recorded in this commit's Co-Authored-By and Assisted-by trailers. They are disclosed contributors to the workflow; responsibility for the released work remains with the author.

Anthropic, OpenAI and Moonshot AI, whose models assisted, all run AI workloads in data centres, whose electricity use is the subject. An assisting system may be supplied by an organisation discussed in the work, and model review may cover material produced elsewhere in the same workflow. Model review is therefore supporting evidence, not independent assurance unless the release record explicitly establishes that separation.

AI-generated errors may survive human and automated checks. Deterministic gates and cross-provider review reduce, but do not eliminate, that risk. The author remains responsible for the released work, and corrections are logged when identified.
