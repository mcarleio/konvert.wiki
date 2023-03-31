`Konvert` comes with a set of default `TypeConverter`s.

The following tables share this legend:
* `X` = `TypeConverter` exists and is enabled by default
* `O` = `TypeConverter` exists but is not enabled by default
* `-` = no `TypeConverter` existing

## Basic Types

| From\To  | String | Int | UInt | Long | ULong | Short | UShort | Number | Byte | UByte | Char | Boolean | Float | Double |
|----------|:------:|:---:|:----:|:----:|:-----:|:-----:|:------:|:------:|:----:|:-----:|:----:|:-------:|:-----:|:------:|
| String   | X      | O   | O    | O    | O     | O     | O      | O      | O    | O     | O    | O       | O     | O      |
| Int      | X      | X   | O    | X    | O     | O     | O      | X      | O    | O     | O    | O       | X     | X      |
| UInt     | X      | O   | X    | X    | X     | O     | O      | X      | O    | O     | O    | O       | X     | X      |
| Long     | X      | O   | O    | X    | O     | O     | O      | X      | O    | O     | O    | O       | O     | X      |
| ULong    | X      | O   | O    | O    | X     | O     | O      | X      | O    | O     | O    | O       | O     | X      |
| Short    | X      | X   | O    | X    | O     | X     | O      | X      | O    | O     | O    | O       | X     | X      |
| UShort   | X      | X   | X    | X    | X     | O     | X      | X      | O    | O     | O    | O       | X     | X      |
| Number   | X      | O   | O    | O    | O     | O     | O      | X      | O    | O     | O    | O       | O     | O      |
| Byte     | X      | X   | O    | X    | O     | X     | O      | X      | X    | O     | O    | O       | X     | X      |
| UByte    | X      | X   | X    | X    | X     | X     | X      | X      | O    | X     | O    | O       | X     | X      |
| Char     | X      | O   | O    | O    | O     | O     | O      | O      | O    | O     | X    | O       | O     | O      |
| Boolean  | X      | O   | O    | O    | O     | O     | O      | O      | O    | O     | O    | X       | O     | O      |
| Float    | X      | O   | O    | O    | O     | O     | O      | X      | O    | O     | O    | O       | X     | X      |
| Double   | X      | O   | O    | O    | O     | O     | O      | X      | O    | O     | O    | O       | O     | X      |

Hint: All `TypeConverter` for basic types are enabled by default, if for each source value, when you convert it to target type and then back to source type, the value is the same as the source value.

## Temporal Types

| From\To         | Date | Instant | ZonedDateTime | OffsetDateTime | LocalDateTime | LocalDate | OffsetTime | LocalTime |
|-----------------|:----:|:-------:|:-------------:|:--------------:|:-------------:|:---------:|:----------:|:---------:|
| String          | -    | O       | O             | O              | O             | O         | O          | O         |
| Long (Epoch ms) | O    | O       | -             | -              | -             | -         | -          | -         |
| Long (Epoch s)  | O    | O       | -             | -              | -             | -         | -          | -         |
| Date            | X    | X       | -             | -              | -             | -         | -          | -         |
| Instant         | X    | X       | -             | -              | -             | -         | -          | -         |
| ZonedDateTime   | X    | X       | X             | X              | X             | X         | X          | X         |
| OffsetDateTime  | X    | X       | X             | X              | X             | X         | X          | X         |
| LocalDateTime   | -    | -       | -             | -              | X             | X         | -          | X         |
| LocalDate       | -    | -       | -             | -              | -             | X         | -          | -         |
| OffsetTime      | -    | -       | -             | -              | -             | -         | X          | X         |
| LocalTime       | -    | -       | -             | -              | -             | -         | -          | X         |


| From\To         | String | Long (Epoch ms) | Long (Epoch s) |
|-----------------|:------:|:---------------:|:--------------:|
| Date            | X      | X               | O              |
| Instant         | X      | X               | O              |
| ZonedDateTime   | X      | X               | O              |
| OffsetDateTime  | X      | X               | O              |
| LocalDateTime   | X      | -               | -              |
| LocalDate       | X      | -               | -              |
| OffsetTime      | X      | -               | -              |
| LocalTime       | X      | -               | -              |

## Enum
TODO: document
* EnumToEnumConverter
* EnumToXConverter
* XToEnumConverter

## Iterables
TODO: document
* IterableToIterableConverter

## Maps
TODO: document
* MapToMapConverter

## Other
TODO: document
* ToAny
* SameType