---
title: "Перечисление TextFormat"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.PersonalInfo.TextFormat. Указывает формат текстового содержимого, например заметок контакта"
type: docs
weight: 18510
url: /ru/net/aspose.email.personalinfo/textformat/
---
## TextFormat enumeration

Указывает формат текстового содержимого, например заметок контакта.

```csharp
public enum TextFormat
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| Text | `0` | Простой текстовый формат. Текстовое содержимое хранится и отображается как обычный текст без какого-либо форматирования. |
| Html | `1` | HTML‑формат. Текстовое содержимое хранится в виде HTML и может включать теги форматирования. |

## Замечания

Используйте свойство [`NotesFormat`](../contact/notesformat/), чтобы указать, следует ли рассматривать текстовое содержимое как простой текст или HTML. Это влияет на то, как текст отображается и рендерится в приложениях управления контактами.

## Примеры

[C#]

```csharp
var contact = new Contact();
contact.GivenName = "John";
contact.Surname = "Doe";

// Установить заметки как простой текст
contact.Notes = "Regular text notes";
contact.NotesFormat = TextFormat.Text;

// Установить заметки как HTML
contact.Notes = "<p>HTML <strong>formatted</strong> notes</p>";
contact.NotesFormat = TextFormat.Html;
```

### См. также

* namespace [Aspose.Email.PersonalInfo](../../aspose.email.personalinfo/)
* assembly [Aspose.Email](../../)


