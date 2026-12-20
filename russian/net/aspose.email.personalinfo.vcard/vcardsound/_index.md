---
title: "Класс VCardSound"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.PersonalInfo.VCard.VCardSound class. Представляет свойство звука vCard, которое обычно содержит произношение имени контакта."
type: docs
weight: 18760
url: /ru/net/aspose.email.personalinfo.vcard/vcardsound/
---
## VCardSound class

Представляет свойство звук VCard, обычно содержащее произношение имени контакта.

```csharp
public sealed class VCardSound
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VCardSound](vcardsound/)() | Инициализирует новый экземпляр класса `VCardSound` без аудио. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Data](../../aspose.email.personalinfo.vcard/vcardsound/data/) { get; set; } | Получает или задает аудиоданные, встроенные в vCard. |
| [SoundType](../../aspose.email.personalinfo.vcard/vcardsound/soundtype/) { get; set; } | Получает или задает аудиоформат звука. |
| [Uri](../../aspose.email.personalinfo.vcard/vcardsound/uri/) { get; set; } | Получает или задает адрес, где хранится аудио. |
| [ValueLocation](../../aspose.email.personalinfo.vcard/vcardsound/valuelocation/) { get; set; } | Получает или задает, хранится ли аудио в vCard или ссылается на него. |

## Замечания

Звук контакта хранится в [`Sound`](../vcardexplanatoryinfo/sound/).

Аудио либо встроено в vCard, в этом случае оно находится в [`Data`](./data/), либо находится вне его и указывается через [`Uri`](./uri/). [`ValueLocation`](./valuelocation/) указывает, какой из вариантов применяется.

## Примеры

[C#]

```csharp
var sound = new VCardSound();
sound.SoundType = VCardSoundType.WAVE;
sound.ValueLocation = VCardValueLocation.INLINE;
sound.Data = File.ReadAllBytes("john-doe.wav");
```

### См. также

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


