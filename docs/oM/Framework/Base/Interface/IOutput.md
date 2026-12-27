---
title: IOutput
---

# <small>BH.oM.Base.</small>**IOutput**



## Interface structure

### Implemented interfaces and base types

???+ bhom "The IOutput is inheriting from the following base type(s) and implements the following interfaces:"

    -  BH.oM.Base.[IObject](/api/oM/Framework/Base/Interface/IObject)


### Classes implementing this interface

???+ bhom "The following classes are implementing this interface:"

    - BH.oM.Base.[Output](/api/oM/Framework/Base/Output)&lt;[T](/api/oM/Framework/Base/Output#t)&gt;
    - BH.oM.Base.[Output](/api/oM/Framework/Base/Output)&lt;[T1](/api/oM/Framework/Base/Output#t1), [T2](/api/oM/Framework/Base/Output#t2)&gt;
    - BH.oM.Base.[Output](/api/oM/Framework/Base/Output)&lt;[T1](/api/oM/Framework/Base/Output#t1), [T2](/api/oM/Framework/Base/Output#t2), [T3](/api/oM/Framework/Base/Output#t3)&gt;
    - BH.oM.Base.[Output](/api/oM/Framework/Base/Output)&lt;[T1](/api/oM/Framework/Base/Output#t1), [T2](/api/oM/Framework/Base/Output#t2), [T3](/api/oM/Framework/Base/Output#t3), [T4](/api/oM/Framework/Base/Output#t4)&gt;
    - BH.oM.Base.[Output](/api/oM/Framework/Base/Output)&lt;[T1](/api/oM/Framework/Base/Output#t1), [T2](/api/oM/Framework/Base/Output#t2), [T3](/api/oM/Framework/Base/Output#t3), [T4](/api/oM/Framework/Base/Output#t4), [T5](/api/oM/Framework/Base/Output#t5)&gt;
    - BH.oM.Base.[Output](/api/oM/Framework/Base/Output)&lt;[T1](/api/oM/Framework/Base/Output#t1), [T2](/api/oM/Framework/Base/Output#t2), [T3](/api/oM/Framework/Base/Output#t3), [T4](/api/oM/Framework/Base/Output#t4), [T5](/api/oM/Framework/Base/Output#t5), [T6](/api/oM/Framework/Base/Output#t6)&gt;
    - BH.oM.Base.[Output](/api/oM/Framework/Base/Output)&lt;[T1](/api/oM/Framework/Base/Output#t1), [T2](/api/oM/Framework/Base/Output#t2), [T3](/api/oM/Framework/Base/Output#t3), [T4](/api/oM/Framework/Base/Output#t4), [T5](/api/oM/Framework/Base/Output#t5), [T6](/api/oM/Framework/Base/Output#t6), [T7](/api/oM/Framework/Base/Output#t7)&gt;
    - BH.oM.Base.[Output](/api/oM/Framework/Base/Output)&lt;[T1](/api/oM/Framework/Base/Output#t1), [T2](/api/oM/Framework/Base/Output#t2), [T3](/api/oM/Framework/Base/Output#t3), [T4](/api/oM/Framework/Base/Output#t4), [T5](/api/oM/Framework/Base/Output#t5), [T6](/api/oM/Framework/Base/Output#t6), [T7](/api/oM/Framework/Base/Output#t7), [T8](/api/oM/Framework/Base/Output#t8)&gt;
    - BH.oM.Base.[Output](/api/oM/Framework/Base/Output)&lt;[T1](/api/oM/Framework/Base/Output#t1), [T2](/api/oM/Framework/Base/Output#t2), [T3](/api/oM/Framework/Base/Output#t3), [T4](/api/oM/Framework/Base/Output#t4), [T5](/api/oM/Framework/Base/Output#t5), [T6](/api/oM/Framework/Base/Output#t6), [T7](/api/oM/Framework/Base/Output#t7), [T8](/api/oM/Framework/Base/Output#t8), [T9](/api/oM/Framework/Base/Output#t9)&gt;
    - BH.oM.Base.[Output](/api/oM/Framework/Base/Output)&lt;[T1](/api/oM/Framework/Base/Output#t1), [T2](/api/oM/Framework/Base/Output#t2), [T3](/api/oM/Framework/Base/Output#t3), [T4](/api/oM/Framework/Base/Output#t4), [T5](/api/oM/Framework/Base/Output#t5), [T6](/api/oM/Framework/Base/Output#t6), [T7](/api/oM/Framework/Base/Output#t7), [T8](/api/oM/Framework/Base/Output#t8), [T9](/api/oM/Framework/Base/Output#t9), [T10](/api/oM/Framework/Base/Output#t10)&gt;


## Properties

### Derived properties

The following properties are defined as extension methods in one of the BHoM_Engines

| Name             | Type             | Description      | Quantity         | Engine           |
|------------------|------------------|------------------|------------------|------------------|
| OutputCount | [int](https://learn.microsoft.com/en-us/dotnet/api/System.Int32?view=netstandard-2.0) | Gets the number of items contained in an Output. | - | Reflection_Engine |


## Code and Schema

### C# implementation

``` C# title="C#"
public interface IOutput : BH.oM.Base.IObject
```

Assembly: BHoM.dll

The C# interface definition is available on github:

- [IOutput.cs](https://github.com/BHoM/BHoM/blob/develop/BHoM/Interface\IOutput.cs)

All history and changes of the class can be found by inspection the history.
### JSON Schema implementation

The object is defined as a JSON schema. You can validate a JSON instance against this schema by reference. To do this, use the schema reference below in a validator like [this one](https://www.jsonschemavalidator.net/).

``` json title="JSON Schema"
{
 "$ref" : "https://raw.githubusercontent.com/BHoM/BHoM_JSONSchema/develop/BHoM/IOutput.json"
}
```

The JSON Schema is available on github here:

- [IOutput.json](https://github.com/BHoM/BHoM_JSONSchema/blob/develop/BHoM/IOutput.json)
