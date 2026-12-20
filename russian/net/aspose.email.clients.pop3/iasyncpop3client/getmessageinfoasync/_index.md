---
title: "IAsyncPop3Client.GetMessageInfoAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncPop3Client. Получает информацию об этом сообщении"
type: docs
weight: 100
url: /ru/net/aspose.email.clients.pop3/iasyncpop3client/getmessageinfoasync/
---
## GetMessageInfoAsync(string, Pop3ListFields, IConnection, CancellationToken) {#getmessageinfoasync_1}

Получает информацию об этом сообщении

```csharp
public Task<Pop3MessageInfo> GetMessageInfoAsync(string uniqueId, 
    Pop3ListFields fields = Pop3ListFields.Main, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | String | Подключение к серверу |
| uniqueId | Pop3ListFields | Уникальный идентификатор сообщения |
| поля | IConnection | Поля, которые мы хотим получить |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Информация о сообщении.

### См. также

* class [Pop3MessageInfo](../../pop3messageinfo/)
* enum [Pop3ListFields](../../pop3listfields/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)

---

## GetMessageInfoAsync(int, Pop3ListFields, IConnection, CancellationToken) {#getmessageinfoasync}

Получает информацию об этом сообщении

```csharp
public Task<Pop3MessageInfo> GetMessageInfoAsync(int sequenceNumber, 
    Pop3ListFields fields = Pop3ListFields.Main, IConnection connection = null, 
    CancellationToken token = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection | Int32 | Подключение к серверу |
| sequenceNumber | Pop3ListFields | Последовательный номер сообщения |
| поля | IConnection | Поля, которые мы хотим получить |
| token | CancellationToken | Распространяет уведомление о том, что операции следует отменить. |

### Возвращаемое значение

Информация о сообщении.

### См. также

* class [Pop3MessageInfo](../../pop3messageinfo/)
* enum [Pop3ListFields](../../pop3listfields/)
* interface [IConnection](../../../aspose.email.clients/iconnection/)
* interface [IAsyncPop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../iasyncpop3client/)
* assembly [Aspose.Email](../../../)


