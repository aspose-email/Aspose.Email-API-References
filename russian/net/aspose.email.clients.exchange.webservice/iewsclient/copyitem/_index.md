---
title: "IEWSClient.CopyItem"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Копирует элемент в указанную папку"
type: docs
weight: 450
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/copyitem/
---
## IEWSClient.CopyItem method

Копирует элемент в указанную папку

```csharp
public string CopyItem(string itemUri, string destinationFolderUri)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| itemUri | String | URI элемента |
| destinationFolderUri | String | URI папки назначения |

### Возвращаемое значение

URI скопированного сообщения

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *itemUri* равно `null` или `empty` |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *destinationFolderUri* равно `null` или `empty` |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


