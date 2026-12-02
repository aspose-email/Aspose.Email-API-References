---
title: Class VCardSound
second_title: Aspose.Email for .NET API Reference
description: Aspose.Email.PersonalInfo.VCard.VCardSound class. Represents the sound property of a vCard which usually holds the pronunciation of the name of the contact
type: docs
weight: 18760
url: /net/aspose.email.personalinfo.vcard/vcardsound/
---
## VCardSound class

Represents the sound property of a vCard, which usually holds the pronunciation of the name of the contact.

```csharp
public sealed class VCardSound
```

## Constructors

| Name | Description |
| --- | --- |
| [VCardSound](vcardsound/)() | Initializes a new instance of the `VCardSound` class with no audio. |

## Properties

| Name | Description |
| --- | --- |
| [Data](../../aspose.email.personalinfo.vcard/vcardsound/data/) { get; set; } | Gets or sets the audio data embedded in the vCard. |
| [SoundType](../../aspose.email.personalinfo.vcard/vcardsound/soundtype/) { get; set; } | Gets or sets the audio format of the sound. |
| [Uri](../../aspose.email.personalinfo.vcard/vcardsound/uri/) { get; set; } | Gets or sets the address the audio is stored at. |
| [ValueLocation](../../aspose.email.personalinfo.vcard/vcardsound/valuelocation/) { get; set; } | Gets or sets whether the audio is stored in the vCard or referenced from it. |

## Remarks

The sound of a contact is held in [`Sound`](../vcardexplanatoryinfo/sound/).

The audio is either embedded in the vCard, in which case it is in [`Data`](./data/), or left outside it and pointed at by [`Uri`](./uri/). [`ValueLocation`](./valuelocation/) says which of the two applies.

## Examples

[C#]

```csharp
var sound = new VCardSound();
sound.SoundType = VCardSoundType.WAVE;
sound.ValueLocation = VCardValueLocation.INLINE;
sound.Data = File.ReadAllBytes("john-doe.wav");
```

### See Also

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


