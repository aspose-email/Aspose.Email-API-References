---
title: "IAsyncEwsClient.MarkAsJunkAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Метод MarkAsJunk перемещает сообщения электронной почты в папку нежелательной почты и блокирует отправителя сообщения"
type: docs
weight: 550
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/markasjunkasync/
---
## IAsyncEwsClient.MarkAsJunkAsync method

Метод MarkAsJunk перемещает сообщения электронной почты в папку «Спам» и блокирует отправителя сообщения.

```csharp
public Task<IEnumerable<string>> MarkAsJunkAsync(IEnumerable<string> messageUris, 
    bool isJunk = true, bool moveItem = false, CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| messageUris | IEnumerable`1 | Перечисление URI сообщения |
| isJunk | Boolean | Указывает, помечены ли сообщения как нежелательная почта. Если значение true, добавляет отправителя сообщения в список блокировок. Если значение false, удаляет отправителя сообщения из списка блокировок. |
| moveItem | Boolean | Указывает, перемещено ли сообщение в папку спама. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Набор идентификаторов перемещенных элементов

### Исключения

| исключение | условие |
| --- | --- |
| [EwsMarkAsJunkException](../../../aspose.email.clients.exchange.webservice.exceptions/ewsmarkasjunkexception/) | Имеются элементы с ошибками. |

### См. также

* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


