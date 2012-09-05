TourML is a specification for the content and structure of interpretive tours. It has been developed by the cultural community, though its application is not specific and could easily be used by other fields.

Each TourML document (a.k.a. instance) contains either a single [[Tour]] or a [[TourSet]], which is a wrapper for multiple tours.

Each tour's content and structure is represented by 3 primary elements, [[Asset]], [[Stop]], and [[Connection]].

1. Assets are pointers or containers for media and data that appears in the tour.
2. Stops are a set of Assets that are meant to be experienced together.
3. Connections represent a movement from one Stop to another.

<<<<<<< HEAD
[[img/Directed_graph_cyclic.png|float|align=right|frame]]That's about it. After a very naive first attempt, a great deal of feedback from professionals and vendors from the cultural sector, and the evaluation of TourML against a large variety of tours, TourML has boiled down to these 3 primary components. Stops and Connections allow you to build a [[directed cycle graph|http://en.wikipedia.org/wiki/Cycle_graph#Directed_cycle_graph]] that represents the structure of the tour and allowed movements between the Stops. Stops then reference the Assets that are a part of the user experience. Assets are pulled out separately in order to allow them to be shared amongst Stops.
=======
[[img/Directed_graph_cyclic.png|align=right|frame]]
That's about it. After a very naive first attempt, a great deal of feedback from professionals and vendors from the cultural sector, and the evaluation of TourML against a large variety of tours, TourML has boiled down to these 3 primary components. Stops and Connections allow you to build a [[directed cycle graph|http://en.wikipedia.org/wiki/Cycle_graph#Directed_cycle_graph]] that represents the structure of the tour and allowed movements between the Stops. Stops then reference the Assets that are a part of the user experience. Assets are pulled out separately in order to allow them to be shared amongst Stops.
>>>>>>> 5c8ad0c712942887d0d49b0a39dbee89bc28237f
