The Tour element contains the structure and content for a single tour or part of a single tour.

#### Specification v1.0

* elem: [[TourMetadata]] `(0..1)`
* elem: [[Asset]] `(1..*)`
* elem: [[Stop]] `(0..*)`
* elem: [[Connection]] `(0..*)`
* attr: id `(required)`
* attr: lastModified `(optional)`
  
  id = An identifier string that is unique to this tour. Tours containing the same identifier are considered to be part of the same tour. This allows the splitting of tour content over many TourML instances.

  lastModified = An optional timestamp which specifies the last time any content within this Tour element has been modified. This is useful for applications to avoid reprocessing Tour instances that have not changed since last load.