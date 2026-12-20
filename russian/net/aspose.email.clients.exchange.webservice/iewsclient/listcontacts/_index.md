---
title: "IEWSClient.ListContacts"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Перечисляет контакты, расположенные в указанной папке на сервере"
type: docs
weight: 1090
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/listcontacts/
---
## ListContacts(string) {#listcontacts}

Выводит контакты, находящиеся в указанной папке на сервере

```csharp
public MapiContact[] ListContacts(string folderUri)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | String | URI папки |

### Возвращаемое значение

Массив прочитанных [`MapiContact`](../../../aspose.email.mapi/mapicontact/), представляющих контактную информацию

### См. также

* class [MapiContact](../../../aspose.email.mapi/mapicontact/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListContacts(string, IEnumerable&lt;PropertyDescriptor&gt;) {#listcontacts_1}

Выводит контакты, находящиеся в указанной папке на сервере

```csharp
public MapiContact[] ListContacts(string folderUri, IEnumerable<PropertyDescriptor> mapiProperties)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | String | Папка, в которой искать контакты |
| mapiProperties | IEnumerable`1 | Требуются дополнительные свойства mapi |

### Возвращаемое значение

Массив прочитанных [`MapiContact`](../../../aspose.email.mapi/mapicontact/), представляющих контактную информацию

### См. также

* class [MapiContact](../../../aspose.email.mapi/mapicontact/)
* class [PropertyDescriptor](../../../aspose.email.mapi/propertydescriptor/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


