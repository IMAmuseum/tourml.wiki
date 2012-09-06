TourML is a specification for the content and structure of interpretive tours. It has been developed by the cultural community, though its application is not specific and could easily be used by other fields.

### The Basics

Each TourML document (a.k.a. instance) contains either a single [[Tour]] or a [[TourSet]], which is a wrapper for multiple tours.

Each tour's content and structure is represented by 3 primary elements, [[Asset]], [[Stop]], and [[Connection]].

1. [[Assets|Asset]] are pointers or containers for media and data that appears in the tour.
2. [[Stops|Stop]] are a set of Assets that are meant to be experienced together.
3. [[Connections|Connection]] represent a movement from one Stop to another.

[[img/Directed_graph_cyclic.png|float|align=right|frame|alt=A simple directed cyclic graph]]
That's about it. After a very naive first attempt, a great deal of feedback from professionals and vendors from the cultural sector, and the evaluation of TourML against a large variety of tours, TourML has boiled down to these 3 primary components. Stops and Connections allow you to build a [[directed cycle graph|http://en.wikipedia.org/wiki/Cycle_graph#Directed_cycle_graph]] that represents the structure of the tour and allowed movements between the Stops. Stops then reference the Assets that are a part of the user experience. Assets are pulled out separately in order to allow them to be shared amongst Stops.

### TourML Documents

TourML documents are XML files that are an instance of the [[TourML XML Schema|https://github.com/IMAmuseum/tourml/blob/1.0/TourML.xsd]]. (Learn more about [[XML|http://www.w3.org/XML/]] and [[XML Schema|http://www.w3.org/XML/Schema]].) The root element of all TourML documents must be either [[Tour]] or [[TourSet]]. The Tour element contains the structure and content for a single tour. A TourSet element is a wrapper for grouping together one or more tours. Those tours can be either inline or pointers to other tours using the [[TourMLRef]] element. You can read more about this at the [[TourSet]] element documentation.

Two example TourML instances are included with the specification:

1. [[Example instance of a Tour|https://github.com/IMAmuseum/tourml/blob/1.0/TourMLInstanceExample.xml]]
2. [[Example instance of a TourSet|https://github.com/IMAmuseum/tourml/blob/1.0/TourMLSetExample.xml]]

Here is an example of an extremely simple TourML instance containing 1 Stop:

```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <tourml:Tour xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:xsd="http://www.w3.org/2001/XMLSchema"
	xmlns:tourml="http://tapintomuseums.org/TourML"
	tourml:id="Example Tour">
    
    <tourml:Asset tourml:id="video-1">
      <tourml:Source tourml:uri="video.mov">
    </tourml:Asset>
    
    <tourml:Stop tourml:id="stop-1">
      <tourml:Title>A Video Stop</tourml:Title>
      <tourml:AssetRef tourml:id="video-1" />
    </tourml:Stop>
    
  </tourml:Tour>
```
