---
title: Enum EndType
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.Recurrences.EndType enum. Specifies how the recurrence rule ends
type: docs
weight: 710
url: /net/aspose.email.calendar.recurrences/endtype/
---
## EndType enumeration

Specifies how the recurrence rule ends.

```csharp
public enum EndType
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| None | `0` | The pattern does not have an end, so the event repeats indefinitely. |
| Until | `1` | The pattern ends on a specified end date, which is the last date an occurrence may fall on. |
| Count | `2` | The pattern ends after a specified number of occurrences, counting the first one. |

## Remarks

A rule either runs forever, stops on a date, or stops after a number of occurrences. The two bounded forms are mutually exclusive, as defined in RFC 5545.

### See Also

* namespace [Aspose.Email.Calendar.Recurrences](../../aspose.email.calendar.recurrences/)
* assembly [Aspose.Email](../../)


