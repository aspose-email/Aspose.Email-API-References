---
title: "PersonalStorage.ExtractMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод PersonalStorage. Загружает полное сообщение, описываемое объектом MessageInfo"
type: docs
weight: 210
url: /ru/net/aspose.email.storage.pst/personalstorage/extractmessage/
---
## ExtractMessage(MessageInfo) {#extractmessage}

Загружает полное сообщение, описываемое [`MessageInfo`](../../messageinfo/).

```csharp
public MapiMessage ExtractMessage(MessageInfo messageInfo)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageInfo | MessageInfo | Информация о сообщении, полученная из `FolderInfo.GetContents` или `FolderInfo.EnumerateMessages`. |

### Возвращаемое значение

Сообщение с его телом, получателями и вложениями.

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *messageInfo* не был получен из [`PersonalStorage`](../). |

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [MessageInfo](../../messageinfo/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## ExtractMessage(byte[]) {#extractmessage_1}

Загружает полное сообщение с указанным идентификатором записи.

```csharp
public MapiMessage ExtractMessage(byte[] entryId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | Byte[] | entry ID сообщения. |

### Возвращаемое значение

Сообщение с его телом, получателями и вложениями.

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)

---

## ExtractMessage(string) {#extractmessage_2}

Загружает полное сообщение с указанным идентификатором записи.

```csharp
public MapiMessage ExtractMessage(string entryId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| entryId | String | Идентификатор записи сообщения в виде строки. |

### Возвращаемое значение

Сообщение с его телом, получателями и вложениями.

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* class [PersonalStorage](../)
* namespace [Aspose.Email.Storage.Pst](../../personalstorage/)
* assembly [Aspose.Email](../../../)


