---
title: "MapiContact.Load"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiContact. Загружает MapiContact из указанного файла"
type: docs
weight: 30
url: /ru/net/aspose.email.mapi/mapicontact/load/
---
## Load(string) {#load_1}

Загружает [`MapiContact`](../) из указанного файла.

```csharp
public static MapiContact Load(string filePath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath | String | Путь к файлу, который будет загружен. |

### Возвращаемое значение

Возвращает экземпляр [`MapiContact`](../), загруженный из указанного файла.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *filePath* равен `null` или `empty`. |
| FileNotFoundException | Указанный файл не существует. |
| InvalidOperationException | Файл не содержит ни элемента контакта, ни vCard. |

## Замечания

Принимает оба формата, которые может создать [`Save`](../save/): файл Outlook MSG, содержащий элемент контакта, и файл vCard (как читает [`FromVCard`](../fromvcard/)). Это делает `MapiContact.Load(path)` обратным к `contact.Save(path)`, который по умолчанию записывает vCard.

### См. также

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)

---

## Load(Stream) {#load}

Загружает [`MapiContact`](../) из указанного потока.

```csharp
public static MapiContact Load(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток, который будет загружен. |

### Возвращаемое значение

Возвращает экземпляр [`MapiContact`](../), загруженный из указанного потока.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равно `null`. |
| NotSupportedException | *stream* не поддерживает чтение. |
| InvalidOperationException | Поток не содержит ни элемента контакта, ни vCard. |

## Замечания

Принимает оба формата, которые может создать [`Save`](../save/): файл Outlook MSG, содержащий элемент контакта, и файл vCard (как читает [`FromVCard`](../fromvcard/)). Это делает `MapiContact.Load(path)` обратным к `contact.Save(path)`, который по умолчанию записывает vCard.

Поток читается с начала, независимо от его текущей позиции.

### См. также

* class [MapiContact](../)
* namespace [Aspose.Email.Mapi](../../mapicontact/)
* assembly [Aspose.Email](../../../)


