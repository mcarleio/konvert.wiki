The annotation `@KonvertTo` can be applied to classes and will generate an extension function to that class to convert it to the defined class.

```kotlin
@KonvertTo(PersonDto::class)
class Person(val name: String, val age: Int)
class PersonDto(val name: String, val age: Int)
```

This will generate

```kotlin
fun Person.toPersonDto() = PersonDto(name = name, age = age)
```

## Parameters

* `constructor`
+
If your target class has multiple constructors, Konvert tries to automatically determine one constructor (TODO). If you want to enforce a specific constructor, you can use this parameter to define the constructor parameter types here.

* `mapFunctionName`
+
This parameter can be used to change the default name of the extension function (which is `to${value.simpleName}`) to whatever you specify. Some use-cases for changing the default: the name gets too long or is already taken.

* `priority`
+
So that Konvert can choose a `TypeConverter` if multiple match, you can define a custom priority to align with your setup (TODO)
Every `TypeConverter` comes with a priority, so that if multiple `TypeConverter`s match, Konvert will choose the one with higher priority (i.e. smaller value). 

* `mappings`
+
Define a mapping for each property, which can not be automatically converted (TODO)