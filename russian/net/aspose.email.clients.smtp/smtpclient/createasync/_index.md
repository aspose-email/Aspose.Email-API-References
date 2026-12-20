---
title: "SmtpClient.CreateAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "SmtpClient метод. Создает новый экземпляр класса SmtpClient"
type: docs
weight: 220
url: /ru/net/aspose.email.clients.smtp/smtpclient/createasync/
---
## SmtpClient.CreateAsync method

Создает новый экземпляр класса [`SmtpClient`](../)

```csharp
public static Task<IAsyncSmtpClient> CreateAsync(string host, string username, 
    IAsyncTokenProvider asyncTokenProvider, int port = 25, 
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

* interface [IAsyncSmtpClient](../../iasyncsmtpclient/)
* interface [IAsyncTokenProvider](../../../aspose.email.clients/iasynctokenprovider/)
* enum [SecurityOptions](../../../aspose.email.clients/securityoptions/)
* class [SmtpClient](../)
* namespace [Aspose.Email.Clients.Smtp](../../smtpclient/)
* assembly [Aspose.Email](../../../)


