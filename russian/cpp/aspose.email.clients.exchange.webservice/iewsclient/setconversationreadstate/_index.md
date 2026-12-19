---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::SetConversationReadState метод"
linktitle: "SetConversationReadState"
articleTitle: "SetConversationReadState"
second_title: "Aspose.Email for C++"
description: "Устанавливает состояние прочтения элементов беседы в указанное значение"
type: docs
weight: 1470
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/setconversationreadstate/
---

## SetConversationReadState (1 of 2) {#setconversationreadstate_1}

Устанавливает состояние прочтения элементов беседы в указанное значение

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
SetConversationReadState(System::String conversationId, bool isRead)
```

| Параметр | Описание |
| --- | --- |
| conversationId | Идентификатор беседы, которую нужно изменить |
| isRead | Флаг, позволяющий устанавливать состояние прочтения элементов в разговоре. |

---

## SetConversationReadState (2 of 2) {#setconversationreadstate_2}

Установить состояние прочтения элементов разговора, находящихся в указанной папке, в заданное значение

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
SetConversationReadState(System::String conversationId, System::String contextFolderId, bool isRead)
```

| Параметр | Описание |
| --- | --- |
| conversationId | Идентификатор беседы, которую нужно изменить |
| contextFolderId | Идентификатор папки, в которой находятся элементы беседы. Примечание: Если он установлен в null (или пустой), будут скопированы все элементы беседы |
| isRead | Флаг, позволяющий устанавливать состояние прочтения элементов в разговоре. |

