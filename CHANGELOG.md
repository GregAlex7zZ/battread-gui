# Changelog

## 0.1.4 (Unreleased)

- Remove the NDA/NDAX timestamp-reordering checkbox. battread 0.1.3 takes split
  NDAX time from the cycler's step clock, so recording-computer clock changes no
  longer stop conversion and are reported as `ClockDiscrepancyWarning`.
- Save outputs on exFAT/FAT32 USB drives and other volumes without hard links;
  publication still never overwrites an existing file.

## 0.1.3

- Add an opt-in NDA/NDAX checkbox for bounded adjacent timestamp reordering;
  forward the repair warning and preserve strict behavior by default.
- Expand Help with supported formats, temporary work folders, the minimum free
  RAM and a reminder to compare converted data with the original measurements.

## 0.1.2

- Fix corrupted Unicode symbols in controls, Help and progress messages.

- Pause on ambiguous columns, show bounded examples and resume with an explicit choice.
- Preserve already saved files; support cancellation and source-change checks during selection.
- Use the general CSV Total Time preference from battread 0.1.2.

## 0.1.1

- Use battread 0.1.1 to process Neware CSV exports without a named `Step Type`,
  including streaming and ordered merge.
- Avoid OpenBLAS thread-buffer allocation spikes when starting portable workers.

## 0.1.0

- Convert individual files or merge them in a chosen order with local processing.
- Responsive progress, cancellation, memory containment and temporary-file cleanup.
- Editable names, automatic conflict numbering and source-specific diagnostics.
- Current bounded MPR reader and explicit Ewe/V selection through battread.
- Windows portable package with startup feedback, original grayscale icon and
  bundled license/source information.
- Added a single-file Windows download with a grayscale extraction-time splash.
- The portable launcher cleans extracted libraries on normal exit; the folder
  build remains a local development intermediate.
- Release preparation uses temporary source staging instead of a second checkout.
