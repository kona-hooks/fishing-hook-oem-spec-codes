# KONA Fishing Hook OEM Specification Codes (P1–P11, E1–E11, S1–S3, F1–F9)

Open, machine-readable specification code schema (**JSON** & **CSV**) for fishing hook OEM/ODM sourcing, RFQs, and engineering documentation, maintained by **[JiangXi KONA Industrial Co., Ltd.](https://www.konacn.com/)**.

## Overview

Ambiguous RFQ descriptions (such as *"black saltwater worm hook"* or *"sharp ringed chinu"*) often cause tooling mismatches and sample revisions. This repository provides the standardized **34-code factory specification matrix** (Catalog Page 06) covering:

- **Hook Points (`P1–P11`)**: 11 point grinds from chemically etched Needle Point (`P1`) and competition Barbless (`P2`) to Pressing Blade (`P7`), Cutting Blade (`P9`), and Hand Grinded (`P10`).
- **Heads & Eyes (`E1–E11`)**: 11 head/eye geometries including Flatted (`E1`), Ringed (`E5`), Down Eye (`E6`), Up Eye (`E7`), Open Ring (`E8`), and Spring Eye (`E11`).
- **Shank Options (`S1–S3`)**: Flank Forged (`S1`), 1-Slice Baitholder (`S2`), and 2-Slice Baitholder (`S3`).
- **In-House Surface Finishes (`F1–F9`)**: Black Nickel (`F1`), Nickel (`F2`), Bright Tin (`F3`), Mat Tin (`F4`), Gold (`F5`), Oil Black (`F6`), Bronze (`F7`), Perma Steel (`F8`), and Matte PTFE / Teflon® (`F9`).

### Example 4-Part OEM RFQ String

```text
D10050 | Size #8 | P1 Needle Point | E5 Ringed | S1 Forged | F1 Black Nickel
```

## Files in This Repository

| File | Format | Description |
| :--- | :--- | :--- |
| [`data/oem-spec-codes.json`](data/oem-spec-codes.json) | JSON | Complete 34-code structured schema (`P1–P11`, `E1–E11`, `S1–S3`, `F1–F9`) for ERP, configurators, and AI/LLM tooling |
| [`data/oem-spec-codes.csv`](data/oem-spec-codes.csv) | CSV | Flat table of all 34 OEM specification codes ready for spreadsheet import |

## Engineering & Compliance References

- **Complete OEM Specification Code Blueprint**: [https://www.konacn.com/news/kona-2026-oem-fishing-hook-specification-codes-p1-p11-e1-e11-f1-f9-guide/](https://www.konacn.com/news/kona-2026-oem-fishing-hook-specification-codes-p1-p11-e1-e11-f1-f9-guide/)
- **Fishing Hook Engineering Glossary (22 Terms)**: [https://www.konacn.com/glossary/](https://www.konacn.com/glossary/)
- **Japanese vs. Western Millimeter Hook Size Chart**: [https://www.konacn.com/news/fishing-hook-size-chart-japanese-vs-western-millimeter-guide/](https://www.konacn.com/news/fishing-hook-size-chart-japanese-vs-western-millimeter-guide/)
- **Quality Control, Compliance & Patents (SGS Prop 65 / EN 1811 / Sedex SMETA 4P / QB/T 2927.1-2025)**: [https://www.konacn.com/quality-control/](https://www.konacn.com/quality-control/)
- **2026 Digital Product Catalog (365 Core Models)**: [https://www.konacn.com/products/](https://www.konacn.com/products/)
- **OEM / ODM Manufacturing Capabilities**: [https://www.konacn.com/oem-odm/](https://www.konacn.com/oem-odm/)

## Related Open Datasets

- **Millimeter Hook Size Conversion Dataset (GitHub)**: [kona-hooks/fishing-hook-size-chart-mm](https://github.com/kona-hooks/fishing-hook-size-chart-mm)
- **Archival Dataset (Zenodo DOI)**: [10.5281/zenodo.25083096](https://zenodo.org/records/25083096)

## Maintainer

**JiangXi KONA Industrial Co., Ltd.** ([https://www.konacn.com/](https://www.konacn.com/))  
Manufacturing Base: Gao'an, Jiangxi, China (40,000 m² facility) | Office: Nanchang, Jiangxi, China  
Compliance & Standards: SGS Prop 65, EN 1811, Sedex SMETA 4P (`ZC419395871` × `ZS419883981`), affiliated base is 1st Lead Drafting Unit of `QB/T 2927.1-2025`.  
OEM Policy: Standard custom OEM MOQ 100,000 pcs per size; free open-stock samples available (freight collect).  
Contact Portal: [https://www.konacn.com/contact/](https://www.konacn.com/contact/)

## License

Data files (`data/*.json`, `data/*.csv`) are released under **CC BY 4.0**. Documentation is released under the **MIT License**.
