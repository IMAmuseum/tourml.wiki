The AssetSourceType allows for the referencing of external assets by URI.

### Specification (v1.0.0)

**AssetSourceType** found inside: `[[Asset|AssetType]]`

* elem: `[[Rights|RightsType]]` _(0..1)_
* elem: `[[PropertySet|PropertySetType]]` _(0..1)_
* attr: `uri` _(required)_
* attr: `xml:lang` _(optional)_
* attr: `format` _(optional)_
* attr: `lastModified` _(optional)_
* attr: `part` _(optional)_

  `uri` = A well-formed URI referencing the the external Asset source document.
  
  `xml:lang` = A language identifier for this Asset.
  
  `format` = A mime-type for this Asset. This may be useful for applications and the processing of Assets.
  
  `lastModified` = An optional timestamp which specifies the last time any content within any of the tours has been modified. This is useful for applications to avoid reprocessing Tour instances that have not changed since last load.
  
  `part` = A single Asset can be comprised of multiple source documents. This optional attribute allows applications to know which part of an Asset this Source is.

### Description

Assets in TourML can either be referenced by a URI or embedded directly in instance documents. The AssetSourceType is used to reference remote Assets by URI.