TourML as a specification strives to remain agnostic of technology or how tour content might be consumed by users. This approach helps to ensure the longevity of the specification and makes it easier to share and reuse content down the road.

This level of flexibility can pose potential hurdles for moving tour content from one application to another, however. An application might expect certain [[asset references|AssetRefType]] in order to render a Stop in an application, for example. More generally, one would want to know what types of Assets or Stops you expect to find in a Tour document.

Enter application profiles. ([[Wikipedia reference|http://en.wikipedia.org/wiki/Application_profile]])

Specific to TourML, Application profiles are a way to express a set of metadata that an application expects to be present in TourML instance documents. For example, the [[TAP|http://tapintomuseums.org]] applications support certain types of stop views (e.g. video, image, audio, etc.) and additionally expects to find specific asset usages within those stops (e.g. `primary` for the main video file in a video stop).