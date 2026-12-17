# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). Until 1.0.0, a minor
release may change the shape of v1 documents.

## [Unreleased]

## [0.2.1] - 2026-12-17

### Changed

- Related records marked as featured are listed before the others, so a
  place's or tour's featured image is first in `media`, including for the stops
  inside a tour. Records without an `order` are now listed oldest link first.
  Rebuild indexes (`og_indexes:build`) to apply this to existing documents.

## [0.2.0] - 2026-12-17

### Added

- The canonical template's Tours have a **Media** relationship, written as
  `media`, for images of the tour as a whole. Its `featured` field writes
  `featured_media`, as on Places. Template version 0.4.0.

### Changed

- The README says where to find captions and transcripts for audio and video:
  in the media's IIIF manifest (`manifest_url`), as `supplementing`
  annotations whose body is a WebVTT file. They are not copied into media
  documents.

### Fixed

- The README's `og_pmtiles:create` example passed `--project-id 2` with a
  space, which rake reads as a task named `2`. Options are now shown as
  `--project-id=2`.

## [0.1.0] - 2026-11-23

The first release. It indexes FairData (Core Data) records as Open Geographies
documents in Elasticsearch and serves them through a read-only API.

### Added

- **v1 API**, mounted under `/v1/:project`:
  - `places` and `places/:slug`, with full-text search, facets and paging;
  - `map_layers` and `map_layers/:slug`, filtered by bounding box (`bbox`);
  - `map_layers/:slug/annotation`, which serves a map layer's stored IIIF
    georeference annotation page and allows any origin to read it;
  - `tours/:slug`.
- **v1 documents** for places, media, works, people, organizations, events,
  items, instances, taxonomies, tours and map layers:
  - the template's relationships and fields are written under fixed keys
    (`contained_in_place`, `featured_media`, `preview_media`, `publisher` and
    others), from `canonical_template.json`;
  - a relationship row flagged as featured is also written at
    `featured_<relationship>`;
  - other curator fields and relationships are written under a key made from
    their name. A name that clashes with a mapped field, such as Date or
    Preview, is written as `<name>_2`;
  - place geometry is indexed as a point and, for polygons, as a `geo_shape`;
    a map layer's extent is indexed as a `geo_shape` bounding box;
  - each place gets its administrative areas from GeoNames, looked up from its
    centroid and cached;
  - every document carries `@context`
    (`https://opengeographies.org/api/v1/context.json`).
- **A draft JSON-LD context** (`lib/open_geographies_fairdata/v1/context.jsonld`)
  that maps v1 fields to schema.org and an Open Geographies namespace. A spec
  fails when a mapped field, a template key or a document key has no term.
- **Elasticsearch mappings** for records (`es_mapping.json`) and map layers
  (`es_mapping_map_layers.json`), for Elasticsearch 8.
- **Per-project indexes.** `OG_INDEX_LAYOUT` selects `shared`, `both` or
  `per_project`. Each project's index is `open_geographies_v1_project_<id>`
  behind an alias; map layers have their own index. Under `per_project`, a
  write to a project without an index queues `RebuildIndexJob` to build one.
- **Rake tasks:**
  - `og_indexes:build` builds a project's index and swaps its alias
    (`PROJECT_IDS` limits it);
  - `og_indexes:report` lists each index's documents and fields, and projects
    without one;
  - `og_indexes:drop_shared` deletes the shared index once every project has
    its own;
  - `og_indexes:drop_orphans` deletes indexes of projects that no longer exist;
  - `og_pmtiles:create` builds and publishes a PMTiles file of an atlas's
    places, looked up by project id (`PROJECT_ID`), with options for
    clustering (`--cluster-distance`, `0` turns it off; `--cluster-maxzoom`)
    and the deepest zoom (`--maxzoom`).
- **Vector tiles.** One `places` layer with a fixed set of properties for
  every atlas, documented under "Vector tiles" in the README.
- **Reindexing on change.** Saving a FairData record, or one of its
  relationships, reindexes the records whose documents include it.
- **Migrations** for project model roles, the GeoNames cache and index
  rebuild tracking.
- **Unversioned (v0) routes** for places and tours, kept for existing
  consumers.

### Known issues

- A Works record with a Publisher fails to index. The template writes the
  Publisher text field to `publisher`, which the mapping defines as an
  organization object.
- The `@context` URL does not resolve yet.

[Unreleased]: https://github.com/ecds/open-geographies-fairdata/compare/v0.2.1...HEAD
[0.2.1]: https://github.com/ecds/open-geographies-fairdata/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/ecds/open-geographies-fairdata/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/ecds/open-geographies-fairdata/releases/tag/v0.1.0
