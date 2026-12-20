---
title: "PersonalStorage.SaveAs"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Сохраняет хранилище в другой файл в указанном формате"
type: docs
weight: 360
url: /ru/net/aspose.email.storage.pst/personalstorage/saveas/
---
## SaveAs(string, FileFormat) {#saveas_1}

Сохраняет хранилище в другой файл в указанном формате.

```csharp
public void SaveAs(string fileName, FileFormat format)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к создаваемому файлу. |
| формат | FileFormat | Формат, в котором сохранять. |

## Замечания

Используйте его для быстрой конвертации OST в PST. Он не поддерживает файлы OST Outlook 2013 и более новых версий; чтобы конвертировать такой файл, создайте новый PST и вызовите его метод [`MergeWith`](../mergewith/).

## Примеры

В этом примере OST‑файл конвертируется в PST.

[C#]

```csharp
using (var ost = PersonalStorage.FromFile("mailbox.ost"))
{
    ost.SaveAs("mailbox.pst", FileFormat.Pst);
}
```

[Visual Basic]

```csharp
Using ost As PersonalStorage = PersonalStorage.FromFile("mailbox.ost")
    ost.SaveAs("mailbox.pst", FileFormat.Pst)
End Using
```

### См. также

* enum [FileFormat](../../fileformat/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## SaveAs(Stream, FileFormat) {#saveas}

Сохраняет хранилище в поток в указанном формате.

```csharp
public void SaveAs(Stream stream, FileFormat format)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для записи. |
| формат | FileFormat | Формат, в котором сохранять. |

## Замечания

Используйте его для быстрой конвертации OST в PST. Он не поддерживает файлы OST Outlook 2013 и более новых версий; чтобы конвертировать такой файл, создайте новый PST и вызовите его метод [`MergeWith`](../mergewith/).

### См. также

* enum [FileFormat](../../fileformat/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


