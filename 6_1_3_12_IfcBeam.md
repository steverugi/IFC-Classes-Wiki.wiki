# 6.1.3.12 IfcBeam

## Overview
An IfcBeam is typically a horizontal, or nearly horizontal, structural member that is capable of withstanding load primarily by resisting bending and transfer it to the connected elements.

- **Type**: Building Element
- **Inheritance**: IfcProduct > IfcElement > IfcBuiltElement > IfcBeam

## Attributes
| Attribute | Description |
|-----------|-------------|
|GlobalId  | Unique identifier for the beam. |
|OwnerHistory | Information about the ownership history of the element. |
|Name      | Name given to the beam. |
|ObjectType| It holds the user defined type, if the attribute PredefinedType (see below) is set to USERDEFINED |
|ObjectPlacement| ... |
|Representation| ... |
|Tag| The tag (or label) identifier at the particular instance of a product, e.g. the serial number, or the position number.|
| PredefinedType| See Predefined Types below |


## **Predefined Types**: 
| Type| Description |
|-----------|-------------|
|BEAM| A standard beam usually used horizontally. |
|CORNICE| A non-loadbearing beam on the longitudinal edge of bridge slab, usually encasing installations. |
|DIAPHRAGM| End portion of a girder transmitting loads to supports and providing moment resistance to adjoining segment. |
|PARTITIONING| A wall designed to partition spaces that often has a light-weight, sandwich-like construction (e.g. using gypsum board). |
|EDGEBEAM| A beam on the longitudinal edge of bridge slab, usually concrete, providing additional stiffening and protection from the elements.|
|GIRDER_SEGMENT|A segment of a girder |
|HATSTONE| A beam on top of a retaining wall or a wing wall, preventing earth movement.|
|HOLLOWCORE| A wide often prestressed beam with a hollow-core profile that usually serves as a slab component.|
|JOIST| A beam used to support a floor or ceiling.|
|LINTEL| A beam or horizontal piece of material over an opening (e.g. door, window).|
|PIERCAP| A transversal beam on top of a pier (on a single column or extending from one column of a pier to another column of the same pier).|
|SPANDREL| A tall beam placed on the facade of a building. One tall side is usually finished to provide the exterior of the building. Can be used to support joists or slab elements on its interior side.|
|T_BEAM| A beam that forms part of a slab construction and acts together with the slab which it carries. Such beams are often of T-shape (therefore the English name), but may have other shapes as well, e.g. an L-Shape or an Inverted-T-Shape.|

## Useful Property Sets:
- **Pset_BeamCommon**: [link](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_3/HTML/lexical/Pset_BeamCommon.htm)
- **Qto_BeamBaseQuantities**: [link](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_3/HTML/lexical/Qto_BeamBaseQuantities.htm)

## Example Use Case
A typical use case for `IfcBeam` ....


[Official IFC Documentation](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_3/HTML/lexical/IfcBeam.htm)

### DISCLAIMER: 
This content is my personal interpretation of IFC documentation, with no affiliation to buildingSMART.