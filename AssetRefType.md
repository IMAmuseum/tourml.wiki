The AssetRefType is used to reference other Assets by id.

### Specification (v1.0.0)

**AssetRefType** found inside: `[[TourMetadataType]]`, `[[StopType]]`

* attr: `id` _(required)_
* attr: `usage` _(optional)_

  `id` = An identifier string for another Asset.
  
  `usage` = A string identifying how this asset is used by the stop

### Description

The AssetRefType is used for pointing to [[Assets|AssetType]] by id. Along with that link it is recommended that a `usage` be specified in order to declare how that Asset should be used within the context of either a [[TourMetadata|TourMetadataType]] or [[Stop|StopType]] element. Inside TourMetadata, the AppResource element (which is an AssetRefType) supports the use of Assets at an application level. For example, a logo image could be provided which is used across an application and not just inside Stops.