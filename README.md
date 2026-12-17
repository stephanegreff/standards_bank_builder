# standards_bank_builder

Automated extraction of a curated LC-MS(/MS), UV-DAD and retention-index spectral bank from
Bruker `.d` folders of commercial pure standards, for compound identification in complex
chromatograms (pollen and bee-product metabolomics).

This repository ships **both** the extraction software and the bank produced with it:
33 flavonoid standards (94 LC-MS(/MS) runs, positive and negative ion mode)
acquired on a Bruker impact II qTOF in DDA with stepped collision-energy windows
(the current campaign includes high-energy 100-200 eV ramps).

## Contents

| File | Description |
| --- | --- |
| `standards_bank_builder.py` | Extraction software, version **2026-12-17a** (single file, Python 3, no external dependencies). md5 `eaa978efcac255b5612a23e10ac7f7ca` |
| `standards_bank_master.csv` | The bank: **359 entries** (adduct-level), 27 fields: identity (name, formula, exact mass, InChIKey, SMILES, CAS), measured m/z, ppm error, retention time, retention index (paraben scale), UV λmax, MS/MS energies & top fragments, acquisition date, chromatographic method, quality grade |
| `standards_bank_ms.mgf` | MS/MS spectral library (MGF, one spectrum per precursor/adduct/energy window) |
| `standards_bank_uv.mgf` | UV-DAD spectral library (MGF, λmax-annotated UV spectra) |
| `standards_bank_methods.csv` | LC method registry (column, flow, gradient, oven temperature, solvents, acquisition dates) |
| `standards_bank_report.md` | Full run report of the 2026-12-17 production run (94 files, 33 compounds, 4 h run) |
| `standards_bank_builder_explication_2026-12-17a.pdf` | Software notice (glossary of the Bruker files read, input guards, validation) |

The raw mzML files of the runs (converted from `.d` with
[d2mz](https://github.com/stephanegreff/d2mz), lock-mass corrected) are
deposited on GNPS2 (MSMS-Chooser reference-library workflow) rather than on GitHub.

## Method highlights

- Quadratic ppm calibration (3-parameter model `ppm(m) = a + b/m + c*m`), with automatic
  per-file/polarity drift correction when needed (production run 2026-12-17: 46 corrections,
  drift from -53.2 to -5.1 ppm, max rms 0.65 ppm after correction).
- Retention times anchored on UV/DAD peaks when available; retention indices on the
  homologous paraben scale (9 paraben + p-hydroxybenzoic acid standards, RI 600-1400),
  guarded against non-monotonic RT/RI tables.
- MS/MS collected per collision-energy window; quality grade A/B/C per entry
  (A = 3+ energies merged across analyses).
- The LC column is read from the `<ColumnInfo>` field of the HyStar method
  (same mechanism as d2mz), falling back to the generic method scan, then the
  chromatographic method-name decoding, then a manual constant.
- Acquisition date and chromatographic method parsed automatically from the native
  Bruker `SampleInfo.xml` / `.m` files (never from file copy dates).
- UV spectra are corrected channel-wise for the per-channel gain inversion/instability
  of the 2018 DAD (validated against a calibrated reference trace, r = -0.999).

## What is new in version 2026-12-17a

- The LC column is now read via the `<ColumnInfo>` mechanism
  (function `extraire_colonne_columninfo`, double-unescaped) with a four-level
  fallback: ColumnInfo → generic method scan → chromatographic method-name
  decoding → manual constant.
- Bank rebuilt from the HighEnergyCollision campaign: 94 files, 33 compounds,
  359 master lines, retention indices recomputed on four paraben anchor sets.

## Funding / acknowledgement

This work was carried out within the **BEEMED** project, funded by the French
Agence Nationale de Sécurité Sanitaire de l'Alimentation, de l'Environnement et du Travail
(ANSES) through the PNR EST programme (grant **n° 22-EST-063**), with partners including
the IMBE (Mediterranean Institute of Biodiversity and Ecology), MSN facility, Marseille.

## License

- Software (`standards_bank_builder.py`): **PolyForm Noncommercial License 1.0.0**, the same license as the [d2mz](https://github.com/stephanegreff/d2mz) releases. Everyone may use, modify and redistribute the code freely for any **noncommercial** purpose, charitable, educational and public research organizations are expressly covered regardless of funding. **Commercial use requires prior written permission from the author.** See [LICENSE](LICENSE).
- Bank data (all CSV, MGF, MD and PDF files): **Creative Commons Attribution 4.0 International (CC BY 4.0)**.

## References

- Script deposition: HAL hal-05897572.
- d2mz converter: HAL hal-05875902 / https://github.com/stephanegreff/d2mz
