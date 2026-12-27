---
title: MemberRotationPlane
---

# <small>BH.oM.Adapters.RFEM6.Fragments.Enums.</small>**MemberRotationPlane**

Local plane of an RFEM member that contains its rotation help node.

## Enum values

| Name            | Description                                                    |
|-----------------|----------------------------------------------------------------|
| XY |  The help node lies in the member's local x-y plane, so the local y-axis points towards it. This is the RFEM default.  |
| XZ |  The help node lies in the member's local x-z plane, so the local z-axis points towards it.  |


## Code and Schema

### C# implementation

``` C# title="C#"
public enum MemberRotationPlane : System.Enum, System.ValueType, System.IComparable, System.ISpanFormattable, System.IFormattable, System.IConvertible
```

Assembly: RFEM6_oM.dll

The C# enum definition is available on github:

- [MemberRotationPlane.cs](https://github.com/BHoM/RFEM6_Toolkit/blob/develop/RFEM6_oM/Fragments\Enums\MemberRotationPlane.cs)

All history and changes of the class can be found by inspection the history.
### JSON Schema implementation

The object is defined as a JSON schema. You can validate a JSON instance against this schema by reference. To do this, use the schema reference below in a validator like [this one](https://www.jsonschemavalidator.net/).

``` json title="JSON Schema"
{
 "$ref" : "https://raw.githubusercontent.com/BHoM/BHoM_JSONSchema/develop/RFEM6_oM/Fragments/Enums/MemberRotationPlane.json"
}
```

The JSON Schema is available on github here:

- [MemberRotationPlane.json](https://github.com/BHoM/BHoM_JSONSchema/blob/develop/RFEM6_oM/Fragments/Enums/MemberRotationPlane.json)
