---
title: "ExchangeClient.GetFolderInfo"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ExchangeClient. Получает информацию о каталоге"
type: docs
weight: 210
url: /ru/net/aspose.email.clients.exchange.dav/exchangeclient/getfolderinfo/
---
## ExchangeClient.GetFolderInfo method

Получает информацию о папке.

```csharp
public ExchangeFolderInfo GetFolderInfo(string folderUri)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | String | URI каталога. |

### Возвращаемое значение

Объект [`ExchangeFolderInfo`](../../../aspose.email.clients.exchange/exchangefolderinfo/), представляющий информацию о каталоге.

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folderUri* равен `null` или `empty`. |
| [ExchangeException](../../../aspose.email/exchangeexception/) | Сервер вернул сообщение об ошибке. |

### См. также

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


