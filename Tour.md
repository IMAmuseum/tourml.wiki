The Tour element contains the structure and content for a single tour.

#### Specification

* elem: [[TourMetadata]] `(0..1)`
* elem: [[Asset]] `(1..*)`
* elem: [[Stop]] `(0..*)`
* elem: [[Connection]] `(0..*)`
* attr: id `(required)`
  * An identifier string that is unique to this tour. Tours containing the same identifier are considered to be part of the same tour. This allows the splitting of tour content over many TourML instances.
* attr: lastModified `(optional)`
  * An optional timestamp which specifies the last time any content within this Tour element has been modified. This is useful for applications to avoid reprocessing Tour instances that have not changed since last load.