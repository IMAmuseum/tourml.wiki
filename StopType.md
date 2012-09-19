The StopType describes Assets that are meant to be experienced together.

### Specification (v1.0.0)

**StopType** found inside: `[[Tour]]`

* elem: `[[Title|TitleType]]` _(0..*)_
* elem: `[[Description|DescriptionType]]` _(0..*)_
* elem: `[[AssetRef|AssetRefType]]` _(0..*)_
* elem: `[[PropertySet|PropertySetType]]` _(0..1)_
* attr: `id` _(required)_
* attr: `view` _(required)_

  `id` = An identifier string for this asset which is unique to this Tour.

  `view` = A string specifying the application view name that is meant to render this Stop.

### Description

The primary purpose of a Stop is to pull together Assets and describe how they are used in order to present a narrative component to a user. Stop identifiers must be unique throughout the same Tour. The `view` attribute (getting its name from the model-view-controller paradigm) is used to specify the name of the view in the application that should render this Stop. It is up to applications to correctly implement any views that appear within a Tour.