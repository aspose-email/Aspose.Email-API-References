---
title: "ImapClient.CreateAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ImapClient. Создаёт новый экземпляр класса ImapClient"
type: docs
weight: 1330
url: /ru/net/aspose.email.clients.imap/imapclient/createasync/
---
## ImapClient.CreateAsync method

Создаёт новый экземпляр класса [`ImapClient`](../)

```csharp
public static Task<IAsyncImapClient> CreateAsync(string host, string username, 
    IAsyncTokenProvider asyncTokenProvider, int port = 143, 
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

* interface [IAsyncImapClient](../../iasyncimapclient/)
* interface [IAsyncTokenProvider](../../../aspose.email.clients/iasynctokenprovider/)
* enum [SecurityOptions](../../../aspose.email.clients/securityoptions/)
* class [ImapClient](../)
* namespace [Aspose.Email.Clients.Imap](../../imapclient/)
* assembly [Aspose.Email](../../../)


