The TourMetadataType contains the descriptive metadata for a Tour as a whole.

### Specification (v1.0.0)

**TourMetadataType** found inside: `[[Tour]]`

* elem: `[[Title|TitleType]]` _(0..*)_
* elem: `[[Description|DescriptionType]]` _(0..*)_
* elem: `Author - xsd:string` _(0..*)_
* elem: `[[RootStopRef|StopRefType]]` _(0..1)_
* elem: `[[AppResource|AssetRefType]]` _(0..*)_
* elem: `[[PropertySet|PropertySetType]]` _(0..1)_

### Description

This element allows users to specify Tour-wide metadata about the Tour. Title, Description, and Author are basic descriptive metadata elements for the Tour. `RootStopRef` allows the starting Stop to be specified for a Tour. This would imply that the application should load the referenced Stop first when it is launched. `AppResource` Asset references allows assets to be used in a global context within the application. An example would include a banner image that should appear at the top of many Stops. The `usage` attribute of the `AppResource` dictates how the Asset should be used by the application. Finally, a `PropertySet` allows for the embedding of addition descriptive or machine metadata. A useful example of this would be the inclusion of a GoogleAnalytics identifier that the application should use for tracking activity within the app.