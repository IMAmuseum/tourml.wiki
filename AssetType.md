The Asset element contains or points to a resource which is a part of a Tour.

### Specification (v1.0)

type: **AssetType** found inside: `[[Tour]]`

* choice: `[[Source|AssetSourceType]]` or `[[Content|AssetContentType]]` _(1..*)_
* elem: `[[PropertySet|PropertySetType]]` _(0..1)_
* attr: `id` _(required)_
* attr: `type` _(optional)_

  `id` = An identifier string for this asset which is unique to this Tour.

  `type` = An optional type description for placing general classifications on Assets.

### Description

