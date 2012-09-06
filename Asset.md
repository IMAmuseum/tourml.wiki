The Asset element contains or points to a resource which is a part of a Tour.

### Specification (v1.0)

type: _AssetType_ found inside: `[[Tour]]`

* choice: `[[Source]]` or `[[Content]]` _(1..*)_
* elem: `[[PropertySet]]` _(0..1)_
* attr: `id` _(required)_
* attr: `type` _(optional)_

  `id` = An identifier string for this asset which is unique to this Tour.

  `type` = An optional type description for placing general classifications on Assets.

### Description

