As an alternative to [[application profiles|Application Profiles]], you might want to formally extend the TourML specification in order to be able to include other XML Schemas. This is best demonstrated by example.

Here is the TourML v1.0.0 specification for the [[StopType]].

```xml
<xsd:complexType name="StopType">
  <xsd:sequence>
    <xsd:element name="Title" type="tourml:TitleType" minOccurs="0" maxOccurs="unbounded" />
    <xsd:element name="Description" type="tourml:DescriptionType" minOccurs="0" maxOccurs="unbounded" />
    <xsd:element name="AssetRef" type="tourml:AssetRefType" minOccurs="0" maxOccurs="unbounded" />
    <xsd:element name="PropertySet" type="tourml:PropertySetType" minOccurs="0" maxOccurs="1" />
  </xsd:sequence>
  <xsd:attribute ref="tourml:id" use="required" />
  <xsd:attribute ref="tourml:view" use="required" />
</xsd:complexType>
```
