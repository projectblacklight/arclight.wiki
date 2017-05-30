To upgrade your ArcLight application:

```
rails generate arclight:update
```

Then, you will want to re-index all of your content -- see [Indexing EAD in ArcLight](https://github.com/sul-dlss/arclight/wiki/Indexing-EAD-in-ArcLight) for details. Also, you can look at our ArcLight MVP demo github repository for an example of the [indexing strategy](https://github.com/sul-dlss/arclight-demo/blob/master/Rakefile#L33).

### Common problems

* If the upgrade changes the Solr configuration and you have your own instance of Solr (i.e., not using `solr_wrapper`), you will need to copy the `solr/` configuration files manualy.