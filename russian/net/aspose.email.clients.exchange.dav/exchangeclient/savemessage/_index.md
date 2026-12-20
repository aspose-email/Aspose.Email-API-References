---
title: "ExchangeClient.SaveMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ExchangeClient. Сохраняет почтовое сообщение, указанное в uri, в локальную файловую систему. Файл почтового сообщения имеет формат EML, соответствующий RFC 822. если вы хотите разбирать файлы почтовых сообщений, используйте MailMessage"
type: docs
weight: 360
url: /ru/net/aspose.email.clients.exchange.dav/exchangeclient/savemessage/
---
## SaveMessage(string, string) {#savemessage_1}

Сохраняет почтовое сообщение, указанное в uri, в локальную файловую систему. Файл почтового сообщения имеет формат (EML), соответствующий RFC 822. если вы хотите разбирать файлы почтовых сообщений, используйте [`MailMessage`](../../../aspose.email/mailmessage/).

```csharp
public void SaveMessage(string messageUri, string path)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | String | Uri почтового сообщения |
| path | String | Целевой путь для сохранения сообщения |

### См. также

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## SaveMessage(string, Stream) {#savemessage}

Сохраняет сообщение.

```csharp
public void SaveMessage(string messageUri, Stream stream)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUri | String | URI сообщения. |
| поток | Stream | Поток. |

### См. также

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


