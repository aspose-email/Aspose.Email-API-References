---
title: "IEWSClient.GetFolderInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Получает информацию о папке"
type: docs
weight: 930
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/getfolderinfo/
---
## IEWSClient.GetFolderInfo method

Получает информацию о папке

```csharp
public ExchangeFolderInfo GetFolderInfo(string folder)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | URI папки или отличительное имя папки |

### Возвращаемое значение

[`ExchangeFolderInfo`](../../../aspose.email.clients.exchange/exchangefolderinfo/) который представляет информацию о папке

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folder* равно `null` или `empty` |
| [ExchangeException](../../../aspose.email/exchangeexception/) | Сервер вернул сообщение об ошибке |

### См. также

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


