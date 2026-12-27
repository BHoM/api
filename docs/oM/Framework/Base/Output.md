---
title: Output&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10&gt;
---

# <small>BH.oM.Base.</small>**Output&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10&gt;**



## Class structure

### Generic parameters

The Output contains the following generic paramters:

#### T1

Unconstrained generic type. Can be any type of object.

#### T2

Unconstrained generic type. Can be any type of object.

#### T3

Unconstrained generic type. Can be any type of object.

#### T4

Unconstrained generic type. Can be any type of object.

#### T5

Unconstrained generic type. Can be any type of object.

#### T6

Unconstrained generic type. Can be any type of object.

#### T7

Unconstrained generic type. Can be any type of object.

#### T8

Unconstrained generic type. Can be any type of object.

#### T9

Unconstrained generic type. Can be any type of object.

#### T10

Unconstrained generic type. Can be any type of object.

### Implemented interfaces and base types

???+ bhom "The Output`10 is inheriting from the following base type(s) and implements the following interfaces:"

    -  BH.oM.Base.[IObject](/api/oM/Framework/Base/Interface/IObject)
    -  BH.oM.Base.[IOutput](/api/oM/Framework/Base/Interface/IOutput)


## Properties



### Defining properties

The following properties are defined on the class

| Name             | Type             | Description      | Quantity         |
|------------------|------------------|------------------|------------------|
| Item1 | [T1](#t1) | - | - |
| Item2 | [T2](#t2) | - | - |
| Item3 | [T3](#t3) | - | - |
| Item4 | [T4](#t4) | - | - |
| Item5 | [T5](#t5) | - | - |
| Item6 | [T6](#t6) | - | - |
| Item7 | [T7](#t7) | - | - |
| Item8 | [T8](#t8) | - | - |
| Item9 | [T9](#t9) | - | - |
| Item10 | [T10](#t10) | - | - |


### Derived properties

The following properties are defined as extension methods in one of the BHoM_Engines

| Name             | Type             | Description      | Quantity         | Engine           |
|------------------|------------------|------------------|------------------|------------------|
| OutputCount | [int](https://learn.microsoft.com/en-us/dotnet/api/System.Int32?view=netstandard-2.0) | Gets the number of items contained in an Output. | - | Reflection_Engine |


## Code and Schema

### C# implementation

``` C# title="C#"
public class Output`10 : BH.oM.Base.IObject, BH.oM.Base.IOutput
```

Assembly: BHoM.dll

The C# class definition is available on github:

- [Output.cs](https://github.com/BHoM/BHoM/blob/develop/BHoM/Output.cs)

All history and changes of the class can be found by inspection the history.
### JSON Schema implementation

The object is defined as a JSON schema. You can validate a JSON instance against this schema by reference. To do this, use the schema reference below in a validator like [this one](https://www.jsonschemavalidator.net/).

``` json title="JSON Schema"
{
 "$ref" : "https://raw.githubusercontent.com/BHoM/BHoM_JSONSchema/develop/BHoM/Output`10.json"
}
```

The JSON Schema is available on github here:

- [Output`10.json](https://github.com/BHoM/BHoM_JSONSchema/blob/develop/BHoM/Output`10.json)
