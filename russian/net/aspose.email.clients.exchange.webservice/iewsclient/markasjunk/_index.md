---
title: "IEWClient.MarkAsJunk"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWClient. Метод MarkAsJunk перемещает сообщения в папку нежелательной почты и блокирует отправителя сообщения."
type: docs
weight: 1270
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/markasjunk/
---
## MarkAsJunk(bool, params string[]) {#markasjunk_3}

Метод MarkAsJunk перемещает сообщения электронной почты в папку «Спам» и блокирует отправителя сообщения.

```csharp
public string[] MarkAsJunk(bool isJunk, params string[] messageUriEn)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| isJunk | Boolean | Указывает, помечено ли сообщение как нежелательная почта. Если значение true, отправитель сообщения добавляется в список блокировок. Если значение false, отправитель сообщения удаляется из списка блокировок. |
| messageUriEn | String[] | Массив URI сообщений |

### Возвращаемое значение

Возвращает массив идентификаторов сообщений, которые перемещены в папку нежелательной почты.

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## MarkAsJunk(bool, bool, params string[]) {#markasjunk_1}

Метод MarkAsJunk перемещает сообщения электронной почты в папку «Спам» и блокирует отправителя сообщения.

```csharp
public string[] MarkAsJunk(bool isJunk, bool moveItem, params string[] messageUriEn)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| isJunk | Boolean | Указывает, помечено ли сообщение как нежелательная почта. Если значение true, отправитель сообщения добавляется в список блокировок. Если значение false, отправитель сообщения удаляется из списка блокировок. |
| moveItem | Boolean | Указывает, перемещено ли сообщение в папку спама. |
| messageUriEn | String[] | Массив URI сообщений |

### Возвращаемое значение

Возвращает массив идентификаторов сообщений, которые перемещены в папку нежелательной почты.

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## MarkAsJunk(bool, IEnumerable&lt;string&gt;) {#markasjunk_2}

Метод MarkAsJunk перемещает сообщения электронной почты в папку «Спам» и блокирует отправителя сообщения.

```csharp
public string[] MarkAsJunk(bool isJunk, IEnumerable<string> messageUriEn)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| isJunk | Boolean | Указывает, помечено ли сообщение как нежелательная почта. Если значение true, отправитель сообщения добавляется в список блокировок. Если значение false, отправитель сообщения удаляется из списка блокировок. |
| messageUriEn | IEnumerable`1 | Перечисление URI сообщения |

### Возвращаемое значение

Возвращает идентификатор элемента сообщения, помеченного как спам.

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## MarkAsJunk(bool, bool, IEnumerable&lt;string&gt;) {#markasjunk}

Метод MarkAsJunk перемещает сообщения электронной почты в папку «Спам» и блокирует отправителя сообщения.

```csharp
public string[] MarkAsJunk(bool isJunk, bool moveItem, IEnumerable<string> messageUriEn)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| isJunk | Boolean | Указывает, помечено ли сообщение как нежелательная почта. Если значение true, отправитель сообщения добавляется в список блокировок. Если значение false, отправитель сообщения удаляется из списка блокировок. |
| moveItem | Boolean | Указывает, перемещено ли сообщение в папку спама. |
| messageUriEn | IEnumerable`1 | Перечисление URI сообщения |

### Возвращаемое значение

Возвращает массив идентификаторов сообщений, которые перемещены в папку нежелательной почты.

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## MarkAsJunk(bool, bool, IEnumerable&lt;string&gt;, out string[], out string[], out string[]) {#markasjunk_4}

Метод MarkAsJunk перемещает сообщения электронной почты в папку «Спам» и блокирует отправителя сообщения.

```csharp
public void MarkAsJunk(bool isJunk, bool moveItem, IEnumerable<string> messageUriEn, 
    out string[] movedMessageIds, out string[] failedMessageIds, out string[] errorMessages)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| isJunk | Boolean | Указывает, помечено ли сообщение как нежелательная почта. Если значение true, отправитель сообщения добавляется в список блокировок. Если значение false, отправитель сообщения удаляется из списка блокировок. |
| moveItem | Boolean | Указывает, перемещено ли сообщение в папку спама. |
| messageUriEn | IEnumerable`1 | Перечисление URI сообщения |
| movedMessageIds | String[]& | Возвращает массив идентификаторов сообщений, которые перемещены в папку нежелательной почты. |
| failedMessageIds | String[]& | Возвращает массив идентификаторов сообщений, которые не были перемещены в папку спама. |
| errorMessages | String[]& | Сообщения об ошибках для неудачных операций |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


