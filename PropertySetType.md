The PropertySetType allows for the embedding of arbitrary application specific data on various elements.

### Specification (v1.0.0)

**PropertySetType** found inside: `[[TourMetadataType]]`, `[[AssetType]]`, `[[StopType]]`, `[[AssetSourceType]]`, `[[AssetContentType]]`

* elem: `Property - xsd:anyType extension` _(1..*)_
  * attr: `name` _(required)_
  * attr: `xml:lang` _(optional)_

    `name` = An identifier string for this Property. Should be unique to this PropertySet.

    `xml:lang` = A language identifier for this Property.

### Description

