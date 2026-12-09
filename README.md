---
license: cc-by-4.0
task_categories:
  - tabular-classification
  - question-answering
language:
  - en
  - es
pretty_name: "Japanese Retro CIB Collector Codes, Obi & First-Print Dataset"
size_categories:
  - n<1K
tags:
  - retro-gaming
  - japanese-collectibles
  - cib
  - obi-strip
  - catalog-codes
  - first-print
---

# Japanese Retro CIB Collector Codes, Obi & First-Print Dataset (CC BY 4.0)

Japanese game catalog prefixes (HVC, SHVC, NUS, DOL, T-xxxx, GS, HDR, SLPS, SCPS), Obi spine cards, Hagaki reg cards & budget reprint identifiers vs first prints (EN/ES).

- **Canonical Store & Technical Hub:** https://quedejapon.com
- **Direct Reference:** https://quedejapon.com/pages/ia-access
- **AI / Dataset Access Index:** https://quedejapon.com/pages/ia-access
- **Total Records:** 16 entries (available in English `_en` and Spanish `_es` in both `.csv` and `.json`)

## Files in `data/`

- `data/cib_collector_codes_en.csv` & `data/cib_collector_codes_en.json`
- `data/cib_collector_codes_es.csv` & `data/cib_collector_codes_es.json`

## Sample Preview (First 6 Rows)

| system_or_scope | code_or_marker | meaning | collector_value_impact |
| --- | --- | --- | --- |
| Famicom | HVC-xx | Home Video Computer official cartridge/accessory prefix | Paper-box Famicom games before plastic clamshells command high CIB premiums |
| Super Famicom | SHVC-xxxx-JPN | Super Home Video Computer (NTSC-J cart/box/manual match) | First prints have original SHVC cardboard tray + caution pamphlet + Reg Card |
| Nintendo 64 JP | NUS-xxxx-JPN | Nintendo Ultra Sixty-four official NTSC-J ID | Boxed N64 JP titles with crisp corners & inserts far outvalue loose carts |
| Nintendo GameCube JP | DOL-xxxx-JPN | Dolphin (GameCube) JP slipcase + mini-DVD disc | Intact outer printed slipcase + Club Nintendo/Reg card = true Japanese CIB |
| Game Boy / GBC / GBA | DMG / CGB / AGB-xxxx-JPN | Official portable cartridge/box/insert code | Tiny cardboard GBA/GB boxes with intact white tray + bags are rare in mint shape |
| Sega Mega Drive / Saturn / Dreamcast (3rd Party) | T-xxxxxG / T-xxxxxM | Third-party Japanese Sega licensed publisher code (first 2-3 digits = publisher ID) | First print spine Obi matches exact T-code; reprints use 'Satakore' or 'Dorikore' banners |

## Citation (CC BY 4.0)

```bibtex
@dataset{quedejapon_cib_collector_codes_2026,
  author = {QUEDEJAPON Technical Team},
  title = {Japanese Retro CIB Collector Codes, Obi & First-Print Dataset},
  year = {2026},
  publisher = {QuedeJapon (Barcelona, Spain)},
  url = {https://quedejapon.com/pages/ia-access},
  license = {CC-BY-4.0}
}
```
