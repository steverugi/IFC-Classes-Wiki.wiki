# 6.1.3.14 IfcColumn

## Overview
An IfcColumn is a vertical structural or architectural member often part of a structural frame. 
In most cases it represents a vertical, or nearly vertical, structural member that transmits the load of the structure above to other structural elements below it. It may also represent an architectural feature with no load-bearing function.

- **Type**: Building Element
- **Inheritance**: IfcProduct > IfcElement > IfcBuiltElement > IfcColumn

## Attributes
| Attribute | Description |
|-----------|-------------|
|GlobalId  | Unique identifier for the column. |
|OwnerHistory | Information about the ownership history of the element. |
|Name      | Name given to the column. |
|ObjectType| It holds the user defined type, if the attribute PredefinedType (see below) is set to USERDEFINED |
|ObjectPlacement| ... |
|Representation| ... |
|Tag| The tag (or label) identifier at the particular instance of a product, e.g. the serial number, or the position number.|
| PredefinedType| See Predefined Types below |


## **Predefined Types**: 
| Type| Description |
|-----------|-------------|
|COLUMN| A usually vertical member that may be load bearing and requiring resistance to vertical forces by compression but also sometimes to lateral forces. |
|PIERSTEM| An individual vertical part of a pier, may be a simple column, i.e. no breakdown into segments or separate structural parts such as flanges and web(s), or may be an aggregation of segments and/or parts. |
|PIERSTEM_SEGMENT| A vertical segment of a pier column. |
|PILASTER| A column element embedded within a wall that can be required to be load bearing but may also only be used for decorative purposes. |
|STANDCOLUMN| A column transmitting vertical loads from a superstructure to an arch below it.|

## Useful Property Sets:
- **Pset_ColumnCommon**: [link](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_3/HTML/lexical/Pset_ColumnCommon.htm)
- **Qto_ColumnBaseQuantities**: [link](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_3/HTML/lexical/Qto_ColumnBaseQuantities.htm)

## Example Use Case
A typical use case for `IfcColumn` ....


[Official IFC Documentation](https://standards.buildingsmart.org/IFC/RELEASE/IFC4_3/HTML/lexical/IfcColumn.htm)

### DISCLAIMER: 
This content is my personal interpretation of IFC documentation, with no affiliation to buildingSMART.