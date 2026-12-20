---
title: "MapiMessage.LoadFromTnef"
second_title: "Aspose.Email для .NET справка по API"
description: "MapiMessage method. Загружает сообщение из потока в формате TNEF, содержащего вложение winmail.dat"
type: docs
weight: 50
url: /ru/net/aspose.email.mapi/mapimessage/loadfromtnef/
---
## LoadFromTnef(Stream) {#loadfromtnef}

Загружает сообщение из потока в формате TNEF (содержимое вложения winmail.dat).

```csharp
public static MapiMessage LoadFromTnef(Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| поток | Stream | Поток для чтения. |

### Возвращаемое значение

Загруженное сообщение.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *stream* равен `null` |
| NotSupportedException | *stream* не поддерживает чтение |

### См. также

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## LoadFromTnef(string) {#loadfromtnef_1}

Загружает сообщение из файла в формате TNEF, например winmail.dat.

```csharp
public static MapiMessage LoadFromTnef(string fileName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName | String | Путь к файлу. |

### Возвращаемое значение

Загруженное сообщение.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | *fileName* равно `null` или пусто. |

### См. также

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


