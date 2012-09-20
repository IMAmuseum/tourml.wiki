The AssetContentType allows for the embedding of Asset contents inline a TourML document.

### Specification (v1.0.0)

**AssetContentType** found inside: `[[Asset|AssetType]]`

* elem: `Data - xsd:anyType` _(1..1)_
* elem: `[[Rights|RightsType]]` _(0..1)_
* elem: `[[PropertySet|PropertySetType]]` _(0..1)_
* attr: `xml:lang` _(optional)_
* attr: `format` _(optional)_
* attr: `lastModified` _(optional)_
* attr: `part` _(optional)_
  
  `xml:lang` = A language identifier for this Asset.
  
  `format` = A mime-type for this Asset. This may be useful for applications and the processing of Assets.
  
  `lastModified` = An optional timestamp which specifies the last time any content within any of the tours has been modified. This is useful for applications to avoid reprocessing Tour instances that have not changed since last load.
  
  `part` = A single Asset can be comprised of multiple source documents. This optional attribute allows applications to know which part of an Asset this Source is.

### Description

Assets in TourML can either be referenced by a URI or embedded directly in instance documents. The AssetContentType is used to embed contents directly in instance documents. Any kind of text content can be placed inside the Data element. Binary content can be encoded in a text format such as Base64 as a means of embedding in the document.