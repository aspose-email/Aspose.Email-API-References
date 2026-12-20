---
title: "PersonalStorage.MergeWith"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Объединяет один или несколько других PST файлов в текущий PST."
type: docs
weight: 330
url: /ru/net/aspose.email.storage.pst/personalstorage/mergewith/
---
## MergeWith(string[]) {#mergewith_1}

Объединяет один или несколько других файлов PST в этот PST.

```csharp
public void MergeWith(string[] sourceFileNames)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceFileNames | String[] | Пути к PST‑файлам, которые нужно объединить. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *sourceFileNames* равно `null`. |
| ArgumentException | Элемент *sourceFileNames* равен `null` или пуст. |

## Замечания

`StorageProcessing` вызывается перед объединением каждого источника, а `StorageProcessed` — после него.

## Примеры

В этом примере два PST файла объединяются в третий, при этом каждый файл сообщается в момент объединения.

[C#]

```csharp
using (var pst = PersonalStorage.FromFile("merged.pst"))
{
    pst.StorageProcessing += (sender, e) => Console.WriteLine($"Merging {e.FileName}");

    // Добавьте содержимое остальных файлов в merged.pst
    pst.MergeWith(new[] { "2024.pst", "2025.pst" });
}
```

[Visual Basic]

```csharp
Using pst As PersonalStorage = PersonalStorage.FromFile("merged.pst")
    AddHandler pst.StorageProcessing, Sub(sender, e) Console.WriteLine($"Merging {e.FileName}")

    ' Add the contents of the other files to merged.pst
    pst.MergeWith(New String() {"2024.pst", "2025.pst"})
End Using
```

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## MergeWith(Stream[]) {#mergewith}

Объединяет один или несколько других PST‑потоков с этим PST.

```csharp
public void MergeWith(Stream[] sourceStreams)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceStreams | Stream[] | Потоки с данными PST для объединения. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *sourceStreams* равно `null`. |
| ArgumentException | Элемент *sourceStreams* равен `null`. |

## Замечания

`StorageProcessing` вызывается перед объединением каждого источника, а `StorageProcessed` — после него.

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


