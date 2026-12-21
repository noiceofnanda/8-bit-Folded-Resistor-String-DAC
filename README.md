# 8-bit Folded Resistor-String DAC

Cadence Virtuoso design and simulation of an 8-bit DAC, comparing a transmission-gate resistor-string implementation with a segmented folded resistor-string architecture.

## Contents

- `cadence/libraries/DAC/` — original Cadence OA library, including schematics, symbols, and ADE state/configuration data.
- `cadence/cds.lib` — local library map; launch Virtuoso from the `cadence` directory and pass this file as the library definition.
- `docs/report/DAC.pdf` and `DAC.tex` — compiled report and LaTeX source with referenced figures. The source's Windows-reserved `con.jpeg` figure is copied as `dac_concept.jpeg`, and the copied LaTeX source is updated accordingly.
- `data/` — supplied CSV files and additional DAC data/plots from the Cadence archive.

Some generated ADE temporary-state paths in the source archive contain `:` characters, which Windows does not permit in filenames; those transient `adexl/test_states` entries were omitted. Native OA design views and valid Cadence library data are retained.

## Opening and requirements

Set `TSMCN65_LIB` to your local tsmcN65 library directory. Check the installation paths in `cadence/cds.lib` and the model paths in the saved ADE states before simulation.

Use Cadence Virtuoso with the matching TSMC 65 nm PDK. From the `cadence/` folder, start Virtuoso with `cds.lib` (for example, `virtuoso -cdslib cds.lib`). Confirm the `tsmcN65`, `basic`, and `analogLib` definitions and model paths match your installation. Cadence software and the proprietary PDK are not bundled.

The report's performance values and simulation claims are retained as submitted and were not independently rerun during organization.