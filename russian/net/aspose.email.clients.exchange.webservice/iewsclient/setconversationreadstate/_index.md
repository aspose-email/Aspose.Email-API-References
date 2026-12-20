---
title: "IEWSClient.SetConversationReadState"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Устанавливает состояние прочтения элементов беседы в указанное значение"
type: docs
weight: 1410
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/setconversationreadstate/
---
## SetConversationReadState(string, bool) {#setconversationreadstate}

Устанавливает состояние прочтения элементов беседы в указанное значение

```csharp
public void SetConversationReadState(string conversationId, bool isRead)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | String | Идентификатор беседы для изменения |
| isRead | Boolean | Флаг, позволяющий установить состояние прочтения элементов в беседе. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* равно `null` или `empty` |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## SetConversationReadState(string, string, bool) {#setconversationreadstate_1}

Устанавливает состояние прочтения элементов беседы, находящихся в указанной папке, в указанное значение

```csharp
public void SetConversationReadState(string conversationId, string contextFolderId, bool isRead)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| conversationId | String | Идентификатор беседы для изменения |
| contextFolderId | String | Идентификатор папки, в которой находятся элементы беседы. Примечание: Если он установлен в `null` (или `empty`), все элементы беседы будут скопированы |
| isRead | Boolean | Флаг, позволяющий установить состояние прочтения элементов в беседе. |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *conversationId* равно `null` или `empty` |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


