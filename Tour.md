The Tour element contains the structure and content for a single tour or part of a single tour.

#### Specification v1.0

* elem: `[[TourMetadata]]` _(0..1)_
* elem: `[[Asset]]` _(1..*)_
* elem: `[[Stop]]` _(0..*)_
* elem: `[[Connection]]` _(0..*)_
* attr: `id` _(required)_
* attr: `lastModified` _(optional)_
  
  `id` = An identifier string that is unique to this tour. Tours containing the same identifier are considered to be part of the same tour. This allows the splitting of tour content over many TourML instances.

  `lastModified` = An optional timestamp which specifies the last time any content within this Tour element has been modified. This is useful for applications to avoid reprocessing Tour instances that have not changed since last load.