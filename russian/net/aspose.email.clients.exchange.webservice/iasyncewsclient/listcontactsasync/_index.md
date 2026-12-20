---
title: "IAsyncEwsClient.ListContactsAsync"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IAsyncEwsClient. Список контактов, находящихся в указанной папке на сервере"
type: docs
weight: 420
url: /ru/net/aspose.email.clients.exchange.webservice/iasyncewsclient/listcontactsasync/
---
## IAsyncEwsClient.ListContactsAsync method

Перечисляет контакты, находящиеся в указанной папке на сервере.

```csharp
public Task<IEnumerable<MapiContact>> ListContactsAsync(string folderUri, 
    IEnumerable<PropertyDescriptor> mapiProperties = null, 
    CancellationToken cancellationToken = default)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | String | Папка, в которой искать контакты. |
| mapiProperties | IEnumerable`1 | Требуемые дополнительные свойства mapi. |
| cancellationToken | CancellationToken | Токен отмены. |

### Возвращаемое значение

Массив прочитанных [`MapiContact`](../../../aspose.email.mapi/mapicontact/), представляющих информацию о контакте.

### См. также

* class [MapiContact](../../../aspose.email.mapi/mapicontact/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IAsyncEwsClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iasyncewsclient/)
* assembly [Aspose.Email](../../../)


