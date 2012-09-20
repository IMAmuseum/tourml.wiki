The StopRefType is used to reference other Stops by id.

### Specification (v1.0.0)

**StopRefType** found inside: `[[TourMetadataType]]`

* attr: `id` _(required)_

  `id` = An identifier string for another Stop.

### Description

This simple element is used for referencing a Stop by its unique identifier. It is currently only used in the [[TourMetadata|TourMetadataType]] element in order to specify the RootStopRef, which would be the Stop that an application should load at launch time.