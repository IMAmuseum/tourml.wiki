The TourSet element may contain 1 or more tours directly inline or by URI reference.

### Specification (v1.0.0)

**TourSet**

* choice: `[[Tour]]` or `[[TourMLRef|TourMLRefType]]` _(1..*)_
* attr: `lastModified` _(optional)_
  
  `lastModified` = An optional timestamp which specifies the last time any content within any of the tours has been modified. This is useful for applications to avoid reprocessing Tour instances that have not changed since last load.

### Description

All TourML instance documents must begin with a [[Tour]] or TourSet element. The TourSet element allows for the listing of many different Tour documents to be joined together. This can be used for two purposes:

1. Splitting extremely large tours over many TourML documents
2. Providing an index listing of many different tours

All Tour elements must specify an _id_ attribute. The _id_ does not have to be unique among all Tour elements. Two Tours specifying the same _id_ are considered to be parts of the same overall Tour. If, for example, you wanted to represent a tour with 10,000 assets you could split these assets over many TourML documents in order to ease the loading of content in your application.

This notion is very similar and draws inspiration from the [[Sitemaps XML format|http://www.sitemaps.org/]]. This standard is used for websites to tell search indexes about all the pages on their site, hence needs a way to scale for potentially millions of entries.