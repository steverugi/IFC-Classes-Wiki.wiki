# 6.1.3.41 IfcWall

> **Disclaimer:**  
> This content is my personal interpretation of IFC documentation, with no affiliation to buildingSMART.


## Overview
The `IfcWall` is a commonly used element in building models. It represents vertical construction elements which define spaces and are part of the structure.

- **Type**: Building Element
- **Predefined Types**: IfcWallStandardCase, IfcWallElementedCase, etc.
- **Inheritance**: IfcBuildingElement > IfcWall

## Attributes
| Attribute | Description |
|-----------|-------------|
| GlobalId  | Unique identifier for the wall. |
| OwnerHistory | Information about the ownership history of the element. |
| Name      | Name given to the wall (if any). |
| Description | Additional information about the wall. |

## Relationships
- **Contained In**: IfcBuildingStorey
- **Supports**: IfcCovering, IfcOpeningElement

## Example Use Case
A typical use case for `IfcWall` would be in designing the interior and exterior walls of a residential or commercial building.

