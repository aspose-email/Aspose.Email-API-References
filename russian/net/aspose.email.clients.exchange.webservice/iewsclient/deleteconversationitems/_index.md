---
title: "IEWSClient.DeleteConversationItems"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Удаляет все элементы указанного разговора"
type: docs
weight: 580
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/deleteconversationitems/
---
## DeleteConversationItems(string) {#deleteconversationitems}

Удаляет все элементы указанного разговора

```csharp
public void DeleteConversationItems(string conversationId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | String | Идентификатор разговора для удаления |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* равно `null` или `empty` |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteConversationItems(string, string) {#deleteconversationitems_1}

Удаляет элементы разговора, которые находятся в указанной папке

```csharp
public void DeleteConversationItems(string conversationId, string contextFolderId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | String | Идентификатор разговора для удаления |
| contextFolderId | String | Идентификатор папки, в которой удаляются элементы беседы. Примечание: если он установлен в null (или пустой), все элементы беседы будут удалены |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* равно `null` или `empty` |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


