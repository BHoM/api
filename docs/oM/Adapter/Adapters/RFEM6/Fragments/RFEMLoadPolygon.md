---
title: RFEMLoadPolygon
---

# <small>BH.oM.Adapters.RFEM6.Fragments.</small>**RFEMLoadPolygon**

Restricts an area load to a polygonal region, pushed to and pulled from RFEM as a free polygon load.

## Class structure

### Implemented interfaces and base types

???+ bhom "The RFEMLoadPolygon is inheriting from the following base type(s) and implements the following interfaces:"

    -  BH.oM.Base.[IFragment](/api/oM/Framework/Base/Interface/IFragment)
    -  BH.oM.Base.[IObject](/api/oM/Framework/Base/Interface/IObject)


## Properties



### Defining properties

The following properties are defined on the class

| Name             | Type             | Description      | Quantity         |
|------------------|------------------|------------------|------------------|
| Polygon | [Polygon](/api/oM/Dimensional/Geometry/Curve/Polygon) | Closed polygon bounding the loaded region, in global coordinates. | - |


## Code and Schema

### C# implementation

``` C# title="C#"
public class RFEMLoadPolygon : BH.oM.Base.IFragment, BH.oM.Base.IObject
```

Assembly: RFEM6_oM.dll

The C# class definition is available on github:

- [RFEMLoadPolygon.cs](https://github.com/BHoM/RFEM6_Toolkit/blob/develop/RFEM6_oM/Fragments\RFEMLoadPolygon.cs)

All history and changes of the class can be found by inspection the history.
### JSON Schema implementation

The object is defined as a JSON schema. You can validate a JSON instance against this schema by reference. To do this, use the schema reference below in a validator like [this one](https://www.jsonschemavalidator.net/).

``` json title="JSON Schema"
{
 "$ref" : "https://raw.githubusercontent.com/BHoM/BHoM_JSONSchema/develop/RFEM6_oM/Fragments/RFEMLoadPolygon.json"
}
```

The JSON Schema is available on github here:

- [RFEMLoadPolygon.json](https://github.com/BHoM/BHoM_JSONSchema/blob/develop/RFEM6_oM/Fragments/RFEMLoadPolygon.json)
