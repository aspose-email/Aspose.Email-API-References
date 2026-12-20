---
title: "IEWSClient.MarkAllItems"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Помечает все элементы в указанных папках"
type: docs
weight: 1240
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/markallitems/
---
## MarkAllItems(bool, params string[]) {#markallitems_2}

Помечает все элементы в указанных папках.

```csharp
public void MarkAllItems(bool read, params string[] folderIds)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| read | Boolean | Устанавливает состояние прочитано/непрочитано для сообщений в указанной папке. True — пометить сообщения в папке как прочитанные. False — пометить сообщения как непрочитанные. |
| folderIds | String[] | Список URI папок для обработки. |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## MarkAllItems(bool, bool, params string[]) {#markallitems_1}

Помечает все элементы в указанных папках.

```csharp
public void MarkAllItems(bool read, bool suppressReadReceipts, params string[] folderIds)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| read | Boolean | Устанавливает состояние прочитано/непрочитано для сообщений в указанной папке. True — пометить сообщения в папке как прочитанные. False — пометить сообщения как непрочитанные. |
| suppressReadReceipts | Boolean | True — подавлять отправку уведомлений о прочтении сообщений; иначе false. |
| folderIds | String[] | Список URI папок для обработки. |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## MarkAllItems(bool, bool, IEnumerable&lt;string&gt;) {#markallitems}

Помечает все элементы в указанных папках.

```csharp
public void MarkAllItems(bool read, bool suppressReadReceipts, IEnumerable<string> folderIds)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| read | Boolean | Устанавливает состояние прочитано/непрочитано для сообщений в указанной папке. True — пометить сообщения в папке как прочитанные. False — пометить сообщения как непрочитанные. |
| suppressReadReceipts | Boolean | True — подавлять отправку уведомлений о прочтении сообщений; иначе false. |
| folderIds | IEnumerable`1 | Список URI папок для обработки. |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


