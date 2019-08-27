## Migrating solr_ead to Traject [stub]
- gotchas
- PR review checklist

## How can I check what I'm doing?
One way:
```sh
# Index content in a fresh solr instance using traject
$ TRAJECT=true bundle exec rake arclight:seed
# Run the feature specs (or individual tests)
$ bundle exec rspec spec/features
```

## Differences
Some differences for stored fields only in Solr
 - A top level collection document aoa271 https://www.diffchecker.com/nEw8gaDp

TODOs:
- [ ] a test that compare solr_ead--> JSON with Traject --> JSON