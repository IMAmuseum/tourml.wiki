The TourSet element may contain 1 or more tours directly inline or by URI reference.

### Specification (v1.0.0)

**TourSet**

* choice: `[[Tour]]` or `[[TourMLRef|TourMLRefType]]` _(1..*)_
* attr: `lastModified` _(optional)_
  
  `lastModified` = An optional timestamp which specifies the last time any content within any of the tours has been modified. This is useful for applications to avoid reprocessing Tour instances that have not changed since last load.

### Description

All TourML instance documents must begin with a Tour or [[TourSet]] element.