In ArcLight, “collection” can mean the top-level document of a finding aid (its EAD `<archdesc>`) or the EAD level of description `collection`. These are independent: a finding aid’s top level can have `level="recordgrp"`, and a component can have `level="collection"`.

## Identifying the top-level document

Use `document.collection?` for decisions about a document’s position in the hierarchy. It returns `true` when `component_level_isim` is `0`, regardless of the descriptive level.

| Document | EAD level | `document.collection?` | `document.level` |
|---|---|---|---|
| Finding aid’s top level | `collection` | `true` | `"Collection"` |
| Finding aid’s top level | `recordgrp` | `true` | `"Record Group"` |
| Component | `collection` | `false` | `"Collection"` |
| Component | `series` | `false` | `"Series"` |

## How this maps to the Solr index

Each EAD file is indexed using Solr’s [nested document structure](https://solr.apache.org/guide/solr/9_8/indexing-guide/indexing-nested-documents.html). The `<archdesc>` document is the root, with each component nested under its immediate parent. Components are searchable documents in their own right, so they appear in results and facets.

| Field | Top level | Component |
|---|---|---|
| `component_level_isim` | `0` | depth (`1`, `2`, …) |
| `_root_` | its own `id` | top-level `id` |
| `_nest_parent_` | — | immediate parent `id` |
| `parent_ids_ssim` | — | all ancestor IDs, top level first |
| `collection_ssim` | finding aid title | finding aid title (copied) |
| `level_ssim` | EAD-derived label | EAD-derived label |

`document.component_level` exposes the depth; `document.root` exposes `_root_`. `document.collection` returns the top-level document: itself for a root, or the document supplied by ArcLight’s Solr subquery using `_root_` for a component. To find all finding aids’ top-level documents, query `component_level_isim:0`.

## Levels of description

Use `document.level` for the descriptive label, not to identify the top-level document. Both top-level documents and components use `Arclight::LevelLabel` to capitalize EAD `@level` values and supply labels such as `"Collection"`, `"Record Group"`, and `"Subgroup"`. When `@level="otherlevel"`, the label comes from `@otherlevel`.

`level_ssm` supplies `document.level`; `level_ssim` copies it for the **Level** facet. Filtering the **Level** facet to `Collection` matches that descriptive level, including components, rather than all finding aids.

The **Collection** facet uses `collection_ssim`: the finding aid’s title, copied onto every component. It groups documents by finding aid, regardless of their descriptive level.

## Upgrading

Position-based `collection?` was introduced in [#1674](https://github.com/projectblacklight/arclight/pull/1674), included in v2.0 of Arclight. Earlier versions checked the descriptive level.

[#1762](https://github.com/projectblacklight/arclight/pull/1762) replaced the forced top-level `level_ssm` value `"collection"` and the extra `"Collection"` facet value with the EAD-derived label. Reindex after upgrading. Replace uses of the **Level** facet’s `Collection` value to find all top-level documents with `component_level_isim:0`. Also review customizations that expect lowercase `"collection"` or depend on top-level CSS classes or JSON types derived from the old label.