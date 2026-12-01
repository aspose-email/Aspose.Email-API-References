---
title: Class ReminderAttachment
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.Calendar.ReminderAttachment class. Represents a file attached to a reminder such as the sound of an audio reminder given either as inline data or as a URI
type: docs
weight: 800
url: /net/aspose.email.calendar/reminderattachment/
---
## ReminderAttachment class

Represents a file attached to a reminder, such as the sound of an audio reminder, given either as inline data or as a URI.

```csharp
public class ReminderAttachment
```

## Constructors

| Name | Description |
| --- | --- |
| [ReminderAttachment](reminderattachment/#constructor)(byte[]) | Initializes a new instance of the `ReminderAttachment` class with inline content. |
| [ReminderAttachment](reminderattachment/#constructor_1)(Uri) | Initializes a new instance of the `ReminderAttachment` class that refers to its content by URI. |

## Properties

| Name | Description |
| --- | --- |
| [BinaryData](../../aspose.email.calendar/reminderattachment/binarydata/) { get; set; } | Gets or sets the content of the attachment, embedded in the calendar. Setting it clears [`Uri`](./uri/). |
| [Uri](../../aspose.email.calendar/reminderattachment/uri/) { get; set; } | Gets or sets the location of the attachment content. Setting it clears [`BinaryData`](./binarydata/). |

## Remarks

Use this class to attach files to email or audio reminders. You can specify the attachment content in two ways:

* [`BinaryData`](./binarydata/) - Embed the file content directly in the calendar
* [`Uri`](./uri/) - Reference an external file location

Only one of these properties can be set at a time. Setting one automatically clears the other.

## Examples

[C#]

```csharp
var reminder = new AppointmentReminder();
reminder.Action = ReminderAction.Email;

// Attach a sound file for audio reminders
reminder.Attachments.Add(new ReminderAttachment(new Uri("file://C:/sounds/alert.wav")));

// Or embed binary data directly
byte[] soundData = File.ReadAllBytes("alert.wav");
reminder.Attachments.Add(new ReminderAttachment(soundData));
```

### See Also

* namespace [Aspose.Email.Calendar](../../aspose.email.calendar/)
* assembly [Aspose.Email](../../)


