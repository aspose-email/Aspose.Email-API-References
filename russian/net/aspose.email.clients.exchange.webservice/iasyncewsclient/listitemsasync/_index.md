---
title: "IAsyncEwsClient.ListItemsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Получает список URI элементов в указанной папке"
type: docs
weight: 430
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listitemsasync/
---
## IAsyncEwsClient.ListItemsAsync method

Получить список URI элементов в указанной папке

```csharp
public Task<string[]> ListItemsAsync(string folder, string mailbox = null, MailQuery query = null, 
    bool recursive = false, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| папка | String | папка для поиска элементов |
| почтовый ящик | String | Почтовый ящик, используемый для инициализации класса идентификатора папки. |
| запрос | MailQuery | Дополнительные условия для выбора элементов |
| рекурсивный | Boolean | Указывает, должен ли запрос быть рекурсивным. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Возвращает список URI элементов

### См. также

* class [MailQuery](../../../aspose.email.tools.search/mailquery/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


