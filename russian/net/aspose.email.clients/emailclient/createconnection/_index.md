---
title: "EmailClient.CreateConnection"
second_title: "Aspose.Email для .NET справка по API"
description: "EmailClient method. Создает новое независимое соединение для операций, не связанных с потоками и не являющихся соединением по умолчанию. Вызов этого метода аналогичен вызову CreateConnectioncreateAsDefaultConnection false. Подробнее см. в документации к свойству EmailClient.ConnectionAsgmtMode"
type: docs
weight: 280
url: /ru/net/aspose.email.clients/emailclient/createconnection/
---
## CreateConnection() {#createconnection}

Создает новое независимое соединение для операций, не связанных с потоками (не соединение по умолчанию). Вызов этого метода аналогичен вызову CreateConnection(createAsDefaultConnection = false). Подробнее см. в документации свойства EmailClient.ConnectionAsgmtMode.

```csharp
public virtual IConnection CreateConnection()
```

### Возвращаемое значение

Возвращает объект соединения

### См. также

* interface [IConnection](../../iconnection/)
* class [EmailClient](../)
* namespace [Aspose.Email.Clients](../../emailclient/)
* assembly [Aspose.Email](../../../)

---

## CreateConnection(bool) {#createconnection_1}

Создает новое (по умолчанию или независимое) соединение для операций. Подробнее см. в документации свойства EmailClient.ConnectionAsgmtMode.

```csharp
public virtual IConnection CreateConnection(bool createAsDefaultConnection)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| createAsDefaultConnection | Boolean | Указывает, нужно ли создавать соединение по умолчанию для текущего потока |

### Возвращаемое значение

Возвращает объект соединения

### См. также

* interface [IConnection](../../iconnection/)
* class [EmailClient](../)
* namespace [Aspose.Email.Clients](../../emailclient/)
* assembly [Aspose.Email](../../../)


