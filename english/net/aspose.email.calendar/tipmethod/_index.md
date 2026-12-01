---
title: Enum TIPMethod
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.TIPMethod enum. Defines the iTIP iCalendar TransportIndependent Interoperability Protocol methods associated with an object
type: docs
weight: 870
url: /net/aspose.email.calendar/tipmethod/
---
## TIPMethod enumeration

Defines the iTIP (iCalendar Transport-Independent Interoperability Protocol) methods associated with an object.

```csharp
public enum TIPMethod
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| None | `0` | The method is not set. The METHOD property is not written to the iCalendar object. |
| Publish | `1` | Publishes an object to share it, without assigning it to anyone. |
| Request | `2` | Assigns an object to one or more calendar users, or updates an existing one. Clients that cannot handle a request may treat it as a publication. |
| Reply | `3` | Replies to a request, for example to accept or decline it. |
| Add | `4` | Adds one or more instances to an existing object. |
| Cancel | `5` | Cancels one or more instances of an existing object. |
| Refresh | `6` | Sent to the organizer to ask for the latest version of an object. |
| Counter | `7` | Proposes a change to a request. |
| DeclineCounter | `8` | Sent by the organizer to decline a proposed change. |

## Remarks

The method states the purpose of a calendar object when it is exchanged between calendar users, for example whether it invites them to a meeting, answers an invitation, or calls a meeting off. It is written to the METHOD property of the iCalendar object, as defined in section 1.4 of RFC 5546.

The method also decides how a receiving calendar application treats the object: a request, for instance, is added to the calendar of each attendee, while a publication is only offered for subscription.

The method of a task is set through [`Method`](../task/method/). For appointments, the same set of methods is exposed by [`AppointmentMethodType`](../appointmentmethodtype/), which is used by [`MethodType`](../appointment/methodtype/) and [`MethodType`](../appointmenticssaveoptions/methodtype/).

### See Also

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


