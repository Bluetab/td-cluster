# Changelog

## [8.15.3] 2026-12-18

### Changed

- [TD-8673] Release the tracked `AGENTS.md` and `CLAUDE.md` (TD-8778) under a tag, so td-core and the services pin the tip of `main`

## [8.15.2] 2026-12-01

### Changed

- [TD-8673] Update `libcluster` to 3.6.1, a security release. The Gossip strategy no longer decodes network datagrams as arbitrary Erlang terms, which could exhaust the atom table

## [8.15.1] 2026-11-25

### Changed

- [TD-8673] Update `libcluster` to 3.6.0. Since libcluster 3.5.1 the Kubernetes strategy always verifies the API server against the service-account `ca.crt`, and discovery stops if that file is missing

## [8.15.0] 2026-11-25

### Changed

- [TD-8673] Align Renovate configuration: group Mix dependency updates in a single `chore/td-dependency-management` pull request and disable separate lockfile maintenance

## [8.14.1] 2026-11-19

### Added

- [TD-8673] Configure Renovate for Mix dependencies

## [8.14.0] 2026-11-04

### Add

- [TD-8573] hex audit workflow

## [8.11.0] 2026-08-28

### Changed

- [TD-7599] Improve audit messages for implementation and rule events

### Fixed

- [TD-7599] Update bulk upload to use implementation_ref as resource_type to support future concept-implementation relations

## [8.10.0] 2026-08-07

### Removed

- [TD-8284] Remove legacy resource_field_completion and available_resource_mapping cluster proxies to td-ai

## [8.7.0] 2026-06-10

### Added

- [TD-8168] Add code quality control

## [8.3.0] 2026-03-23

### Added

- [TD-6489] Added agent layer caller for dd and bg

## [8.2.1] 2026-02-12

## [8.2.0] 2026-02-12

### Added

- [TD-7861]
- [TD-7696]
  - BG:
    - Access to permissions model
    - Interact with service search query
    - Fetch store information
  - DD:
    - Interact with service search query
    - Fetch store information
  - LM:
  - Refresh link search data
  - Allow to delete stale relations
  - Count relations given a set of params
  - Upsert relations
  - QX:
    - Fetch store information

## [8.1.0] 2026-02-09

### Added

- [TD-7286] Added audit UploadJobs functions

## [7.14.1] 2025-12-09

- [TD-7678] Update TdBg functions for search concepts by name, domain and template

## [7.14.0] 2025-11-27

### Added

- [TD-7302] Args to td-ai functions for index_type

## [7.10.2] 2025-09-18

### Fixed

- [TD-7417] DD mock function.

## [7.10.1] 2025-09-16

### Added

- [TD-7345];
- Generate vector for collection.
- Fetch first enabled index.

## [7.10.0] 2025-09-09

### Added

- [TD-7175] Added functions to cluster of bg, dd and ie for bulk load of relations

## [7.5.0] 2025-05-22

### Added

- [TD-6219]
  - Ai functions to fetch indices' configs and embeddings
  - Bg function to get business concept versions embeddings

## [7.4.0] 2025-04-09

### Changed

- License

# [7.3.0] 2025-03-10

### Added

- [TD-6927] Add task log mocks

## [7.1.0] 2025-01-27

### Changed

- [TD-6862] Update function list_by_scope!

## [7.0.0] 2025-01-07

### Changed

- [TD-6911] Bump to Elixir 1.18 and updated dependencies

## [5.19.0] 2023-11-16

### Added

- [TD-6140]
  - TdAi contract for chat_completion
  - Refactored ClusterHandler behaviour to have a single filegi

## [5.17.0] 2023-10-31

### Added

- [TD-6059] TdDf Contract and support for reindex Tasks

## [5.16.0] 2023-10-13

### Added

- [TD-5582] TdLm contract

## [5.15.1] 2023-09-21

### Added

- [TD-6071] TdBg contract

## [5.11.0] 2023-07-24

### Changed

- [TD-5809] Do not start application on test nor when running without Node name

## [5.10.1] 2023-07-21

### Changed

- [TD-5809]
  - Removed custom Cluster Strategy
  - Unified topologies

## [5.10.0] 2023-07-04

### Added

- [TD-5808] Initial version
