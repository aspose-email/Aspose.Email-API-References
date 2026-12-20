---
title: "PersonalStorage.Create"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Создает новый файл PST"
type: docs
weight: 20
url: /ru/net/aspose.email.storage.pst/personalstorage/create/
---
## Create(string, FileFormatVersion) {#create_2}

Создаёт новый PST‑файл.

```csharp
public static PersonalStorage Create(string fileName, FileFormatVersion version)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к создаваемому файлу. Файл не должен существовать. |
| версия | FileFormatVersion | Версия PST. Поддерживается только `FileFormatVersion.Unicode`. |

### Возвращаемое значение

Новый PST, открыт для записи.

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | *version* — `FileFormatVersion.ANSI`. |
| ArgumentNullException | *fileName* равно `null` или пусто. |
| IOException | Файл с именем *fileName* уже существует. |

## Замечания

Можно создавать только Unicode PST файлы.

## Примеры

В этом примере создаётся PST, добавляется стандартная папка «Входящие» и помещается в неё сообщение.

[C#]

```csharp
// Создайте новый PST; файл ещё не должен существовать
using (var pst = PersonalStorage.Create("archive.pst", FileFormatVersion.Unicode))
{
    // Создайте стандартную папку «Входящие»
    var inbox = pst.CreatePredefinedFolder("Inbox", StandardIpmFolder.Inbox);

    // Добавьте сообщение, загруженное из файла .msg
    var message = MapiMessage.Load("message.msg");
    string entryId = inbox.AddMessage(message);

    Console.WriteLine($"Added message {entryId}");
}
```

[Visual Basic]

```csharp
' Create a new PST; the file must not exist yet
Using pst As PersonalStorage = PersonalStorage.Create("archive.pst", FileFormatVersion.Unicode)
    ' Create the standard Inbox folder
    Dim inbox As FolderInfo = pst.CreatePredefinedFolder("Inbox", StandardIpmFolder.Inbox)

    ' Add a message loaded from an .msg file
    Dim message As MapiMessage = MapiMessage.Load("message.msg")
    Dim entryId As String = inbox.AddMessage(message)

    Console.WriteLine($"Added message {entryId}")
End Using
```

### См. также

* enum [FileFormatVersion](../../fileformatversion/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## Create(Stream, FileFormatVersion) {#create}

Создаёт новый PST в потоке.

```csharp
public static PersonalStorage Create(Stream stream, FileFormatVersion version)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, в который будет записан PST. |
| версия | FileFormatVersion | Версия PST. Поддерживается только `FileFormatVersion.Unicode`. |

### Возвращаемое значение

Новый PST, открыт для записи.

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | *version* — `FileFormatVersion.ANSI`. |
| ArgumentNullException | *stream* равно `null`. |

## Замечания

Можно создавать только Unicode PST файлы. Поток закрывается при освобождении хранилища. Используйте перегрузку с параметром leaveStreamOpen, чтобы оставить его открытым.

### См. также

* enum [FileFormatVersion](../../fileformatversion/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## Create(Stream, FileFormatVersion, bool) {#create_1}

Создаёт новый PST в потоке.

```csharp
public static PersonalStorage Create(Stream stream, FileFormatVersion version, bool leaveStreamOpen)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, в который будет записан PST. |
| версия | FileFormatVersion | Версия PST. Поддерживается только `FileFormatVersion.Unicode`. |
| leaveStreamOpen | Boolean | `true` — оставить *stream* открытым при освобождении хранилища. |

### Возвращаемое значение

Новый PST, открыт для записи.

### Исключения

| исключение | условие |
| --- | --- |
| NotImplementedException | *version* — `FileFormatVersion.ANSI`. |
| ArgumentNullException | *stream* равно `null`. |

## Замечания

Можно создавать только Unicode PST файлы.

### См. также

* enum [FileFormatVersion](../../fileformatversion/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


