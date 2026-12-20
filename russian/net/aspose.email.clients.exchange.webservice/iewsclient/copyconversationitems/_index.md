---
title: "IEWSClient.CopyConversationItems"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Копирует элементы беседы в указанный целевой каталог"
type: docs
weight: 440
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/copyconversationitems/
---
## CopyConversationItems(string, string) {#copyconversationitems}

Копирует элементы беседы в указанную целевую папку

```csharp
public void CopyConversationItems(string conversationId, string destinationFolderId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | String | Идентификатор беседы для копирования |
| destinationFolderId | String | Идентификатор папки, в которую копируются элементы |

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

## CopyConversationItems(string, string, string) {#copyconversationitems_1}

Копирует элементы беседы, находящиеся в указанной папке, в указанную целевую папку

```csharp
public void CopyConversationItems(string conversationId, string contextFolderId, 
    string destinationFolderId)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | String | Идентификатор беседы для копирования |
| contextFolderId | String | Идентификатор папки, в которой находятся элементы беседы. Примечание: Если он установлен в `null` (или `empty`), все элементы беседы будут скопированы |
| destinationFolderId | String | Идентификатор папки, в которую копируются элементы |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* равно `null` или `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *destinationFolderId* является `null` или `empty` |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


