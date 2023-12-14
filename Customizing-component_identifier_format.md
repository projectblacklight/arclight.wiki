### component_identifier_format in ArcLight
ArcLight has default configuration for how IDs are minted for components from an EAD. These are used internally in the application for navigation. As of a breaking change in [this PR](https://github.com/projectblacklight/arclight/pull/1478), the default format for component IDs includes an underscore: `<root_id>_<ref_id>`. Here `root_id` is the root EAD document, and `ref_id` is a particular component in the hierarchy. In practice this looks something like `umich-bhl-851981_aspace_ffa8f2e89cab96c9fa8c25b55ddb1e16`.

### How to customize component_identifier_format
(This is also the process to retain the default format that existed prior to [PR](https://github.com/projectblacklight/arclight/pull/1478))

Provide the `component_identifier_format` setting in the [`ead2_component_config.rb`](https://github.com/projectblacklight/arclight/blob/main/lib/arclight/traject/ead2_component_config.rb) file. You need to provide this as a Ruby “named format string”.

[Our default](https://github.com/projectblacklight/arclight/blob/1895ac2f9a02a52706dd6d3345f929dc09695367/lib/arclight/traject/ead2_component_config.rb#L32) looks like this:

```ruby
provide 'component_identifier_format', '%<root_id>s_%<ref_id>s'
```

Examples of customization:
If instead of `umich-bhl-851981_aspace_ffa8f2e89cab96c9fa8c25b55ddb1e16`, you want `aspace_ffa8f2e89cab96c9fa8c25b55ddb1e16` (no root prefix), you could provide the following traject setting:
```ruby
provide 'component_identifier_format', '%<ref_id>s'
```

If you want to retain the previous default format, you could provide the following traject setting (no underscore):
```ruby
provide 'component_identifier_format', '%<root_id>s%<ref_id>s’
```

### For implementers upgrading beyond v1.0.1
To incorporate the changes merged in [this PR](https://github.com/projectblacklight/arclight/pull/1478) and start to use underscores in your component IDs, you will need to run a full reindex because these IDs are stored in Solr. Without doing this, navigating an EAD tree of components will break with routes not found (ArcLight will be looking for `/catalog/aoa271_aspace_24d96d896c187b4e90ebb6c910f0462f` when your component is stored as `/catalog/aoa271aspace_24d96d896c187b4e90ebb6c910f0462f`).

To retain the old-style IDs, do not run a reindex. Instead, customize the component_identifier_format as described above to remove the underscore.

