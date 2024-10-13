# 6.1.3.41 IfcWall

## Overview
The `IfcWall` is a commonly used element in building models. It represents vertical construction elements which define spaces and are part of the structure.

- **Type**: Building Element
- **Inheritance**: IfcProduct > IfcElement > IfcBuiltElement > IfcWall

## Attributes
| Attribute | Description |
|-----------|-------------|
|GlobalId  | Unique identifier for the wall. |
|OwnerHistory | Information about the ownership history of the element. |
|Name      | Name given to the wall. |
|ObjectType| It holds the user defined type, if the attribute PredefinedType (see below) is set to USERDEFINED |
|ObjectPlacement| ... |
|Representation| ... |
|Tag| The tag (or label) identifier at the particular instance of a product, e.g. the serial number, or the position number. It is the identifier at the occurrence level. |
| PredefinedType| See Predefined Types below |


## **Predefined Types**: 
| Type| Description |
|-----------|-------------|
|ELEMENTEDWALL| A stud wall framed with studs and faced with sheetings, sidings, wallboard, or plasterwork. |
|MOVABLE| A movable wall that is either movable, such as folding wall or a sliding wall, or can be easily removed as a removable partitioning or mounting wall. Movable walls do normally not define space boundaries and often belong to the furnishing system. |
|PARAPET| A wall-like barrier to protect human or vehicle from falling, or to prevent the spread of fires. Often designed at the edge of balconies, terraces or roofs, or along edges of bridges. |
|PARTITIONING| A wall designed to partition spaces that often has a light-weight, sandwich-like construction (e.g. using gypsum board). |
|PLUMBINGWALL| A pier, or enclosure, or encasement, normally used to enclose plumbing in sanitary rooms.|
|RETAININGWALL| A supporting wall used to protect against soil layers behind. Special types of a retaining wall may be e.g. Gabion wall and Grib wall. Examples of retaining walls are wing wall, headwall, stem wall, pierwall and protecting wall|
|SHEAR| A wall designed to withstand shear loads. Examples of shear walls are diaphragms inside a box girder, typically on a pier, to resist lateral forces and transfer them to the support.|
|SOLIDWALL| A massive wall construction for the wall core being the single layer or having multiple layers attached. Such walls are often masonry or concrete walls (both cast in-situ or precast) that are load bearing and fire protecting.|
|WAVEWALL| Protective wall or screen to block overtopping and impact of waves across a breakwater.|

## Useful Property Sets:
- **Pset_WallCommon**: [link](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_3/HTML/lexical/Pset_WallCommon.htm)
- **Qto_WallBaseQuantities**: [link](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_3/HTML/lexical/Qto_WallBaseQuantities.htm)

## Example Use Case
A typical use case for `IfcWall` would be in designing the interior and exterior walls of a residential or commercial building.


[Official IFC Documentation](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_3/HTML/lexical/IfcWall.htm)

### DISCLAIMER: 
This content is my personal interpretation of IFC documentation, with no affiliation to buildingSMART.