---
title: "Pop3Client.CreateAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод Pop3Client. Создаёт новый экземпляр класса Pop3Client."
type: docs
weight: 410
url: /ru/net/aspose.email.clients.pop3/pop3client/createasync/
---
## Pop3Client.CreateAsync method

Создаёт новый экземпляр класса [`Pop3Client`](../).

```csharp
public static Task<IAsyncPop3Client> CreateAsync(string host, string username, 
    IAsyncTokenProvider asyncTokenProvider, int port = 110, 
    SecurityOptions securityOptions = SecurityOptions.Auto, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| host | String | Имя хоста |
| port | String | Номер порта |
| username | IAsyncTokenProvider | Имя пользователя |
| asyncTokenProvider | Int32 | Поставщик токенов доступа. |
| securityOptions | SecurityOptions | Режим безопасности для почтового клиента |
| cancellationToken | CancellationToken | Токен отмены. |

### См. также

* interface [IAsyncPop3Client](../../iasyncpop3client/)
* interface [IAsyncTokenProvider](../../../aspose.email.clients/iasynctokenprovider/)
* enum [SecurityOptions](../../../aspose.email.clients/securityoptions/)
* class [Pop3Client](../)
* namespace [Aspose.Email.Clients.Pop3](../../pop3client/)
* assembly [Aspose.Email](../../../)


