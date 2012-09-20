The RightsType is used for expressing copyright information on Assets.

### Specification (v1.0.0)

**RightsType** found inside: `[[AssetSourceType]]`, `[[AssetContentType]]`

* elem: `Copyright - xsd:string` _(0..1)_
* elem: `CreditLine - xsd:string` _(0..1)_
* elem: `Expiration - xsd:date` _(0..1)_
* attr: `uri` _(optional)_

  `id` = A well-formed URI for referencing an external copyright source.

### Description

The Rights element allows for the attachment of copyright and credit information directly on Assets. Additionally, rights information can be referenced by a URI.