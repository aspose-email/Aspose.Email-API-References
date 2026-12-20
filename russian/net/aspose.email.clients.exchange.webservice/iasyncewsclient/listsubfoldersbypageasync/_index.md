---
title: "IAsyncEwsClient.ListSubFoldersByPageAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "IAsyncEwsClient метод. Ищет указанный каталог в заданном родительском каталоге с постраничным выводом. Метод поддерживает постраничный вывод"
type: docs
weight: 490
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listsubfoldersbypageasync/
---
## IAsyncEwsClient.ListSubFoldersByPageAsync method

Ищет указанную папку в заданной родительской папке с постраничным выводом. Метод поддерживает постраничный вывод.

```csharp
public Task<ExchangeFolderPageInfo> ListSubFoldersByPageAsync(string parentFolderUri, 
    PageInfo page, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | String | URI родительской папки |
| страница | PageInfo | Информация о странице |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Объект [`ExchangeFolderPageInfo`](../../../aspose.email.clients.exchange/exchangefolderpageinfo/), содержащий найденную папку, если указано имя папки; в противном случае возвращает все подпапки.

### См. также

* class [ExchangeFolderPageInfo](../../../aspose.email.clients.exchange/exchangefolderpageinfo/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


