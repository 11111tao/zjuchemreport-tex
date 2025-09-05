# Changelog
All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog, and this project adheres to Semantic Versioning.

## [1.0.0] - 2025-09-05
### Added
- Initial release of ZJU Chemistry Report LaTeX template
- Cover page layout with `char` top and larger `logo` below
- Centered personal info lines with underlined, centered content
- Three-line tables via `booktabs` across all tables
- Example: acid-base titration in `examples/acid_base_titration.tex`
- Docs: usage and customization guides
- Screenshots directory for previews

### Fixed
- Corrected figure paths for new structure:
  - `templates/chemistry_report_template.tex` uses `../figures/...`
  - `examples/acid_base_titration.tex` uses `../figures/...`