The AssetType contains or points to a resource which is a part of a Tour.

### Specification (v1.0.0)

**AssetType** found inside: `[[Tour]]`

* choice: `[[Source|AssetSourceType]]` and/or `[[Content|AssetContentType]]` _(1..*)_
* elem: `[[PropertySet|PropertySetType]]` _(0..1)_
* attr: `id` _(required)_
* attr: `type` _(optional)_

  `id` = An identifier string for this asset which is unique to this Tour.

  `type` = An optional type description for placing general classifications on Assets.

### Description

Assets are reusable pieces of media or content that can be used within a Tour. Assets can either be referenced by URI using a [[Source|AssetSourceType]] element or the contents can be placed directly inside the TourML instance using a [[Content|AssetContentType]] element. Asset identifiers must be unique throughout the same Tour. The optional `type` attribute is useful for classifying Assets within an application.