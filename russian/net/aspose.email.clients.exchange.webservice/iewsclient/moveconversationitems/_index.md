---
title: "IEWSClient.MoveConversationItems"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Перемещает элементы беседы в указанный целевой каталог"
type: docs
weight: 1280
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/moveconversationitems/
---
## MoveConversationItems(string, string) {#moveconversationitems}

Перемещает элементы беседы в указанную целевую папку

```csharp
public void MoveConversationItems(string conversationId, string destinationFolderId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | String | Идентификатор разговора для удаления |
| destinationFolderId | String | Идентификатор папки, в которую перемещаются элементы |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* равно `null` или `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *destinationFolderId* является `null` или `empty` |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## MoveConversationItems(string, string, string) {#moveconversationitems_1}

Перемещает элементы беседы, находящиеся в указанной папке, в указанную целевую папку

```csharp
public void MoveConversationItems(string conversationId, string contextFolderId, 
    string destinationFolderId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | String | Идентификатор беседы для перемещения |
| contextFolderId | String | Идентификатор папки, из которой перемещаются элементы беседы. Примечание: Если он установлен в `null` (или `empty`), все элементы беседы будут перемещены |
| destinationFolderId | String | Идентификатор папки, в которую перемещаются элементы |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* равно `null` или `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *destinationFolderId* является `null` или `empty` |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


