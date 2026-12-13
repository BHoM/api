---
title: RFEMEdgeLines
---

# <small>BH.oM.Adapters.RFEM6.Fragments.</small>**RFEMEdgeLines**

Holds every RFEM line created for a single BHoM edge, for example one line per segment of a polyline edge.

## Class structure

### Implemented interfaces and base types

???+ bhom "The RFEMEdgeLines is inheriting from the following base type(s) and implements the following interfaces:"

    -  BH.oM.Base.[IFragment](/api/oM/Framework/Base/Interface/IFragment)
    -  BH.oM.Base.[IObject](/api/oM/Framework/Base/Interface/IObject)


## Properties



### Defining properties

The following properties are defined on the class

| Name             | Type             | Description      | Quantity         |
|------------------|------------------|------------------|------------------|
| Lines | [List](https://learn.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1?view=netstandard-2.0)&lt;[RFEMLine](/api/oM/Adapter/Adapters/RFEM6/IntermediateDatastructure/Geometry/RFEMLine)&gt; | RFEM lines making up the edge, in edge order. | - |


## Code and Schema

### C# implementation

``` C# title="C#"
public class RFEMEdgeLines : BH.oM.Base.IFragment, BH.oM.Base.IObject
```

Assembly: RFEM6_oM.dll

The C# class definition is available on github:

- [RFEMEdgeLines.cs](https://github.com/BHoM/RFEM6_Toolkit/blob/develop/RFEM6_oM/Fragments\RFEMEdgeLines.cs)

All history and changes of the class can be found by inspection the history.
### JSON Schema implementation

The object is defined as a JSON schema. You can validate a JSON instance against this schema by reference. To do this, use the schema reference below in a validator like [this one](https://www.jsonschemavalidator.net/).

``` json title="JSON Schema"
{
 "$ref" : "https://raw.githubusercontent.com/BHoM/BHoM_JSONSchema/develop/RFEM6_oM/Fragments/RFEMEdgeLines.json"
}
```

The JSON Schema is available on github here:

- [RFEMEdgeLines.json](https://github.com/BHoM/BHoM_JSONSchema/blob/develop/RFEM6_oM/Fragments/RFEMEdgeLines.json)
