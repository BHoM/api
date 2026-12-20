---
title: RFEMMemberData
---

# <small>BH.oM.Adapters.RFEM6.Fragments.</small>**RFEMMemberData**

RFEM member data that a BHoM bar cannot store on its own. Used for rigid members, which have no BHoM bar type and often no cross-section, for members oriented by a help node, and for nodes RFEM places along a member.

## Class structure

### Implemented interfaces and base types

???+ bhom "The RFEMMemberData is inheriting from the following base type(s) and implements the following interfaces:"

    -  BH.oM.Base.[IFragment](/api/oM/Framework/Base/Interface/IFragment)
    -  BH.oM.Base.[IObject](/api/oM/Framework/Base/Interface/IObject)


## Properties



### Defining properties

The following properties are defined on the class

| Name             | Type             | Description      | Quantity         |
|------------------|------------------|------------------|------------------|
| MemberType | [string](https://learn.microsoft.com/en-us/dotnet/api/System.String?view=netstandard-2.0) | RFEM member type name when it has no BHoM equivalent, for example Rigid. Empty for ordinary beams, trusses and tie members. | - |
| RotationHelpNode | [Node](/api/oM/Analytical/Structure/Elements/Node) | Node RFEM uses to orient the member when the rotation is defined by a help node rather than an angle. | - |
| RotationPlane | [MemberRotationPlane](/api/oM/Adapter/Adapters/RFEM6/Fragments/Enums/MemberRotationPlane) | Local plane of the member that contains the rotation help node: XY points the local y-axis at it, XZ the local z-axis. Only used with a help node. | - |
| NodesOnMember | [List](https://learn.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1?view=netstandard-2.0)&lt;[Node](/api/oM/Analytical/Structure/Elements/Node)&gt; | Nodes RFEM places along the member, between its ends. These are not extra bar ends, and each node keeps its own support. | - |


## Code and Schema

### C# implementation

``` C# title="C#"
public class RFEMMemberData : BH.oM.Base.IFragment, BH.oM.Base.IObject
```

Assembly: RFEM6_oM.dll

The C# class definition is available on github:

- [RFEMMemberData.cs](https://github.com/BHoM/RFEM6_Toolkit/blob/develop/RFEM6_oM/Fragments\RFEMMemberData.cs)

All history and changes of the class can be found by inspection the history.
### JSON Schema implementation

The object is defined as a JSON schema. You can validate a JSON instance against this schema by reference. To do this, use the schema reference below in a validator like [this one](https://www.jsonschemavalidator.net/).

``` json title="JSON Schema"
{
 "$ref" : "https://raw.githubusercontent.com/BHoM/BHoM_JSONSchema/develop/RFEM6_oM/Fragments/RFEMMemberData.json"
}
```

The JSON Schema is available on github here:

- [RFEMMemberData.json](https://github.com/BHoM/BHoM_JSONSchema/blob/develop/RFEM6_oM/Fragments/RFEMMemberData.json)
