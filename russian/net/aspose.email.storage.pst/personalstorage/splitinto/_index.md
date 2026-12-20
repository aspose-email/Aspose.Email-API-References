---
title: "PersonalStorage.SplitInto"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Разделяет PST на несколько файлов по критериям поиска"
type: docs
weight: 380
url: /ru/net/aspose.email.storage.pst/personalstorage/splitinto/
---
## SplitInto(IList&lt;MailQuery&gt;, string) {#splitinto_2}

Разделяет PST на несколько файлов по критериям поиска.

```csharp
public void SplitInto(IList<MailQuery> criteria, string path)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| criteria | IList`1 | Критерий поиска. Для сообщений, соответствующих каждому [`MailQuery`](../../../aspose.email.tools.search/mailquery/), создаётся отдельный PST. |
| path | String | Папка, в которой будут создаваться файлы PST. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *path* равно `null` или пустой. |

### См. также

* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## SplitInto(long, string, string) {#splitinto_1}

Разделяет PST на файлы приблизительно указанного размера, именованных с префиксом.

```csharp
public void SplitInto(long chunkSize, string partFileNamePrefix, string path)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| chunkSize | Int64 | Приблизительный размер каждого файла PST в байтах. Он должен быть больше 271,360 байт. |
| path | String | Папка, в которой будут создаваться файлы PST. |
| partFileNamePrefix | String | Префикс имён файлов. Если он `null` или пустой, файлы будут называться без префикса. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *path* равно `null` или пустой. |
| ArgumentException | *chunkSize* не больше 271,360 байт, минимального размера файла PST. |
| InvalidOperationException | Библиотека работает в режиме оценки, и *chunkSize* больше 100,000,000 байт. |

## Замечания

Файлы именуются по шаблону `{prefix}_part{number}.pst`; без префикса часть `{prefix}` опускается. Событие `StorageProcessed` вызывается после создания каждого файла.

## Примеры

В этом примере PST разбивается на файлы размером около 50 МБ и сообщает о каждом новом файле.

[C#]

```csharp
using (var pst = PersonalStorage.FromFile("archive.pst"))
{
    pst.StorageProcessed += (sender, e) => Console.WriteLine($"Created {e.FileName}");

    // Файлы размером около 50 МБ, именованные archive_part{number}.pst
    pst.SplitInto(50 * 1024 * 1024, "archive", @"C:\Split");
}
```

[Visual Basic]

```csharp
Using pst As PersonalStorage = PersonalStorage.FromFile("archive.pst")
    AddHandler pst.StorageProcessed, Sub(sender, e) Console.WriteLine($"Created {e.FileName}")

    ' Files of about 50 MB, named archive_part{number}.pst
    pst.SplitInto(50 * 1024 * 1024, "archive", "C:\Split")
End Using
```

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## SplitInto(IList&lt;MailQuery&gt;, string, string) {#splitinto_3}

Разделяет PST на несколько файлов по критериям поиска, именованных с префиксом.

```csharp
public void SplitInto(IList<MailQuery> criteria, string partFileNamePrefix, string path)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| criteria | IList`1 | Критерий поиска. Для сообщений, соответствующих каждому [`MailQuery`](../../../aspose.email.tools.search/mailquery/), создаётся отдельный PST. |
| path | String | Папка, в которой будут создаваться файлы PST. |
| partFileNamePrefix | String | Префикс имён файлов. Если он `null` или пустой, файлы будут называться без префикса. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *path* равно `null` или пустой. |

## Замечания

Файлы именуются по шаблону `{prefix}_part{number}.pst`; без префикса часть `{prefix}` опускается. Событие `StorageProcessed` вызывается после создания каждого файла.

### См. также

* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## SplitInto(long, string) {#splitinto}

Разделяет PST на файлы приблизительно указанного размера.

```csharp
public void SplitInto(long chunkSize, string path)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| chunkSize | Int64 | Приблизительный размер каждого файла PST в байтах. Он должен быть больше 271,360 байт. |
| path | String | Папка, в которой будут создаваться файлы PST. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *path* равно `null` или пустой. |
| ArgumentException | *chunkSize* не больше 271,360 байт, минимального размера файла PST. |
| InvalidOperationException | Библиотека работает в режиме оценки, и *chunkSize* больше 100,000,000 байт. |

### См. также

* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


