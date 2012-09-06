The Tour element contains the structure and content for a single tour or part of a single tour.

### Specification (v1.0)

type: **TourType**

* elem: `[[TourMetadata|TourMetadataType]]` _(0..1)_
* elem: `[[Asset|AssetType]]` _(1..*)_
* elem: `[[Stop|StopType]]` _(0..*)_
* elem: `[[Connection|ConnectionType]]` _(0..*)_
* attr: `id` _(required)_
* attr: `lastModified` _(optional)_
  
  `id` = An identifier string that is unique to this tour. Tours containing the same identifier are considered to be part of the same tour. This allows the splitting of tour content over many TourML instances. It is recommended that dot-notation be used for namespacing tour identifiers (e.g. _org.tapintomuseums.example.tour_), though this is not required.

  `lastModified` = An optional timestamp which specifies the last time any content within this Tour element has been modified. This is useful for applications to avoid reprocessing Tour instances that have not changed since last load.

### Description

All TourML instance documents must begin with a Tour or [[TourSet]] element. It is the container for a single tour or part of a tour. Very large tours can be split over many TourML documents, but they must all have the same `id` attribute.

The only required element for Tours is [[Asset]]. This supports the description of only Tour content and not its structure. This could be useful for collaborations that share content. (NOTE: Issue created for evaluating if Asset should even be required.)