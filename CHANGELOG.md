# Changelog

User-visible changes are recorded here. Versions follow semantic versioning;
0.4.0 introduces breaking changes while the project remains pre-1.0.

## [Unreleased]

## [0.5.5] - 2026-12-10

### Fixed

- Resolve mixed-case constraint column references consistently when displaying keys and determining relationship cardinality.

### Changed

- Label Mermaid and PlantUML relationships with their ordered local and referenced column pairs.

## [0.5.4] - 2026-12-10

### Fixed

- Ignore partial unique indexes when inferring unconditional uniqueness, and recognize unique subsets of composite foreign keys when determining relationship cardinality.
- Preserve empty-string defaults and decimal precision and scale in Graphviz, Mermaid and PlantUML diagrams.

### Changed

- Require patched Symfony 7.4.24 or 8.1.12 components and exclude affected Doctrine bridge versions. Refresh locked Symfony dependencies to 8.2.0.

## [0.5.3] - 2026-11-23

### Changed

- viz 0.2.7 is required: its native Graphviz layout follows `dot` more closely (ranks, crossings, edge labels) and supports `clusterrank`.

## [0.5.2] - 2026-11-21

### Changed

- viz 0.2.4 is required: it requires `symfony/yaml` 8.1.11, which fixes that parser's parse-time advisory, and reads Mermaid class diagrams without a deprecation on PHP 8.6.

## [0.5.1] - 2026-11-11

### Changed

- Symfony 8.0 is no longer supported: it is end of life, and the November 2026 Symfony security advisories affect every 8.0 release. The minimum versions are now Symfony 7.4.23 and 8.1.11, the first releases that fix those advisories; `symfony/filesystem`, which viz requires at 8.x, needs 8.1.11.
- doctrineviz conflicts with `symfony/doctrine-bridge` before 7.3. DoctrineBundle still allows bridge 6.4, which fails to compile the container next to Symfony 8.

## [0.5.0] - 2026-10-31

**Breaking:** PHP 8.5 is required, as viz requires it. `DoctrinevizCommand` takes a `SchemaExporter` as its second argument instead of a `SchemaDotRenderer`.

### Added

- `--format=mermaid` and `--format=plantuml` write the schema as a Mermaid `erDiagram` or a PlantUML entity diagram, with keys, nullability, defaults and relationship cardinalities, through [viz](https://janalis.github.io/viz/). `SchemaExporter` and `SchemaEntityDiagram` do the same from PHP.
- `--output=PATH` writes to a file: `.svg`, `.png` and `.pdf` render the diagram natively, with no Graphviz needed; any other extension writes the source, in the format the extension names when `--format` is not given.
- `--engine=auto|native|cli` chooses how images render: natively with the command-line tool as the fallback, or either alone.

## [0.4.2] - 2026-10-19

### Added

- `--infer-gedmo-logs` links Gedmo Loggable `<base>_log.object_id` columns to `<base>.id`, alongside translation inference; `SchemaDotRenderer::render()` takes a matching `inferGedmoLogs` argument.

### Fixed

- Use the version tag alone as the GitHub release title.

## [0.4.1] - 2026-10-16

### Added

- Makefile developer commands for setup, quality gates, tests, coverage, mutation testing and documentation, shared with GitHub Actions.

### Changed

- Update pinned GitHub Actions for Node.js setup, artifact transfers and GitHub Pages.

### Fixed

- Remove the artificial `book.id` self-reference from the documentation example diagram.
- Retire obsolete Scrutinizer, StyleCI and Travis hooks so legacy checks no longer report failures alongside GitHub Actions.
- Explicitly run CI on generated release commits and require success before publishing the GitHub release.
- Enable ShellCheck validation for workflow shell scripts.

## [0.4.0] - 2026-10-16

### Changed

- Replace ORM mapping visualization with live Doctrine DBAL schema introspection and Graphviz DOT output.
- Require PHP 8.4+, Symfony 7.4/8.x, DoctrineBundle 3.3+ and DBAL 4.5+.
- Remove the legacy command, renderer API and image-output options; document migration.

### Added

- Reusable schema renderer, named connections and opt-in Gedmo translation inference.
- Safe labels, composite foreign-key pairing and complete scalar defaults.
- PHPUnit regression and integration coverage, Mago checks and Infection with 100% MSI thresholds.
- GitHub Actions CI, dry-run releases, Packagist verification and dependency updates.
- VitePress documentation on GitHub Pages, synthetic diagrams and contributor templates.

## [0.3.1] - 2017-11-30

- Correct command argument types.

## [0.3.0] - 2017-11-30

- Require PHP 7.1 and update Symfony and Doctrine dependencies.

## [0.2.0] - 2017-03-31

- Improve renderer code style and regression coverage.

## [0.1.2] - 2017-03-20

- Improve relationship cardinality labels.

## [0.1.1] - 2017-03-20

- Fix duplicate column names in diagrams.

## [0.1.0] - 2017-03-20

- Repair continuous integration and update the package.

## [0.0.6] - 2017-01-27

- Update project badges.

## [0.0.5] - 2017-01-27

- Fix renderer source code.

## [0.0.4] - 2017-01-25

- Improve DOT output handling.

## [0.0.3] - 2017-01-24

- Add output format, Graphviz binary and output path options.

## [0.0.2] - 2017-01-23

- Fix graph edges.

## [0.0.1] - 2017-01-21

- Initial Doctrine mapping visualization bundle.
