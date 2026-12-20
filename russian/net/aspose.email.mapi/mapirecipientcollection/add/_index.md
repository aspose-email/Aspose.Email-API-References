---
title: "MapiRecipientCollection.Add"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MapiRecipientCollection. Добавляет получателя."
type: docs
weight: 20
url: /ru/net/aspose.email.mapi/mapirecipientcollection/add/
---
## Add(string, string, MapiRecipientType) {#add}

Добавляет получателя.

```csharp
public MapiRecipient Add(string address, string displayName, MapiRecipientType recipientType)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| address | String | Электронный адрес. |
| displayName | String | Отображаемое имя. |
| recipientType | MapiRecipientType | Тип: To, CC или BCC. |

### Возвращаемое значение

Новый [`MapiRecipient`](../../mapirecipient/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *address* равен `null` или пустой. |
| ArgumentException | *address* недействителен. |

## Замечания

Добавление получателя также обновляет [`DisplayTo`](../../mapimessage/displayto/), [`DisplayCc`](../../mapimessage/displaycc/) или [`DisplayBcc`](../../mapimessage/displaybcc/) сообщения в зависимости от типа получателя.

### См. также

* class [MapiRecipient](../../mapirecipient/)
* enum [MapiRecipientType](../../mapirecipienttype/)
* class [MapiRecipientCollection](../)
* namespace [Aspose.Email.Mapi](../../mapirecipientcollection/)
* assembly [Aspose.Email](../../../)

---

## Add(string, string, string, MapiRecipientType) {#add_1}

Добавляет получателя с адресом указанного типа.

```csharp
public MapiRecipient Add(string address, string addressType, string displayName, 
    MapiRecipientType recipientType)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| address | String | Адрес. |
| addressType | String | Тип адреса, например `SMTP` или `EX`. |
| displayName | String | Отображаемое имя. |
| recipientType | MapiRecipientType | Тип: To, CC или BCC. |

### Возвращаемое значение

Новый [`MapiRecipient`](../../mapirecipient/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *address* равен `null` или пустой. |
| ArgumentException | *address* недействителен. |

## Замечания

Добавление получателя также обновляет [`DisplayTo`](../../mapimessage/displayto/), [`DisplayCc`](../../mapimessage/displaycc/) или [`DisplayBcc`](../../mapimessage/displaybcc/) сообщения в зависимости от типа получателя.

### См. также

* class [MapiRecipient](../../mapirecipient/)
* enum [MapiRecipientType](../../mapirecipienttype/)
* class [MapiRecipientCollection](../)
* namespace [Aspose.Email.Mapi](../../mapirecipientcollection/)
* assembly [Aspose.Email](../../../)

---

## Add(MapiRecipient) {#add_2}

Добавляет существующего получателя в конец коллекции.

```csharp
public void Add(MapiRecipient item)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| элемент | MapiRecipient | Получатель для добавления. |

### См. также

* class [MapiRecipient](../../mapirecipient/)
* class [MapiRecipientCollection](../)
* namespace [Aspose.Email.Mapi](../../mapirecipientcollection/)
* assembly [Aspose.Email](../../../)


