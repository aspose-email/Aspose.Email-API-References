---
title: "MapiMessage.MapiMessage"
second_title: "Aspose.Email для .NET справка по API"
description: "Конструктор MapiMessage. Инициализирует новый экземпляр класса MapiMessage — пустое сообщение."
type: docs
weight: 10
url: /ru/net/aspose.email.mapi/mapimessage/mapimessage/
---
## MapiMessage() {#constructor}

Инициализирует новый экземпляр класса [`MapiMessage`](../): пустое сообщение.

```csharp
public MapiMessage()
```

### См. также

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## MapiMessage(OutlookMessageFormat) {#constructor_1}

Инициализирует новый экземпляр класса [`MapiMessage`](../): пустое сообщение в указанном формате.

```csharp
public MapiMessage(OutlookMessageFormat format)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| формат | OutlookMessageFormat | Формат сообщения: Unicode или ANSI. |

### См. также

* enum [OutlookMessageFormat](../../outlookmessageformat/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## MapiMessage(string, string, string, string, OutlookMessageFormat) {#constructor_3}

Инициализирует новый экземпляр класса [`MapiMessage`](../) с отправителем, получателями, темой и телом сообщения в указанном формате.

```csharp
public MapiMessage(string from, string to, string subject, string body, OutlookMessageFormat format)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| from | String | Адрес отправителя. |
| to | String | Адреса получателей To, разделённые точками с запятой (`;`). |
| тема | String | Тема. |
| тело | String | Текстовое тело. |
| формат | OutlookMessageFormat | Формат сообщения: Unicode или ANSI. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *to* равен `null` или пустой. |
| ArgumentException | Адрес в *from* или *to* недействителен. |
| InvalidEnumArgumentException | *format* не является допустимым значением. |

### См. также

* enum [OutlookMessageFormat](../../outlookmessageformat/)
* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)

---

## MapiMessage(string, string, string, string) {#constructor_2}

Инициализирует новый экземпляр класса [`MapiMessage`](../) с отправителем, получателями, темой и телом сообщения в формате Unicode.

```csharp
public MapiMessage(string from, string to, string subject, string body)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| from | String | Адрес отправителя. |
| to | String | Адреса получателей To, разделённые точками с запятой (`;`). |
| тема | String | Тема. |
| тело | String | Текстовое тело. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *to* равен `null` или пустой. |
| ArgumentException | Адрес в *from* или *to* недействителен. |

### См. также

* class [MapiMessage](../)
* namespace [Aspose.Email.Mapi](../../mapimessage/)
* assembly [Aspose.Email](../../../)


