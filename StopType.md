The Stop type describes Assets that are meant to be experienced together.

### Specification (v1.0)

type: **StopType** found inside: `[[Tour]]`

* elem: `[[Title|TitleType]]` _(0..*)_
* elem: `[[Description|DescriptionType]]` _(0..*)_
* elem: `[[AssetRef|AssetRefType]]` _(0..*)_
* elem: `[[PropertySet|PropertySetType]]` _(0..1)_
* attr: `id` _(required)_
* attr: `view` _(required)_

  `id` = An identifier string for this asset which is unique to this Tour.

  `view` = A string specifying the application view name that is meant to render this Stop.

### Description

