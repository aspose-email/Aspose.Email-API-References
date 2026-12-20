---
title: "MailPrinter.Print"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод MailPrinter. Печатает указанный объект MSG, используя желаемый формат"
type: docs
weight: 130
url: /ru/net/aspose.email.printing/mailprinter/print/
---
## Print(MapiMessage, string, PrintFormat) {#print_3}

Печатает указанный объект MSG, используя требуемый формат.

```csharp
public void Print(MapiMessage message, string outputFile, PrintFormat printingFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MapiMessage | Файл MSG для печати. |
| outputFile | String | Выходной файл. |
| printingFormat | PrintFormat | Формат печати. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Если *printingFormat* не поддерживается. |
| ArgumentNullException | Если один из аргументов равен null. |
| InvalidOperationException | Если объект нельзя обработать. |

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* enum [PrintFormat](../../printformat/)
* class [MailPrinter](../)
* namespace [Aspose.Email.Printing](../../mailprinter/)
* assembly [Aspose.Email](../../../)

---

## Print(MapiMessage, Stream, PrintFormat) {#print_2}

Печатает указанный объект MSG, используя требуемый формат.

```csharp
public void Print(MapiMessage message, Stream outputStream, PrintFormat printingFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MapiMessage | Файл MSG для печати. |
| outputStream | Stream | Выходной поток. |
| printingFormat | PrintFormat | Формат печати. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Если *printingFormat* не поддерживается. |
| ArgumentNullException | Если один из аргументов равен null. |
| InvalidOperationException | Если объект нельзя обработать. |

### См. также

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* enum [PrintFormat](../../printformat/)
* class [MailPrinter](../)
* namespace [Aspose.Email.Printing](../../mailprinter/)
* assembly [Aspose.Email](../../../)

---

## Print(MailMessage, string, PrintFormat) {#print_1}

Печатает указанный объект сообщения, используя требуемый формат.

```csharp
public void Print(MailMessage message, string outputFile, PrintFormat printingFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MailMessage | Файл MSG для печати. |
| outputFile | String | Выходной файл. |
| printingFormat | PrintFormat | Формат печати. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Если *printingFormat* не поддерживается. |
| ArgumentNullException | Если один из аргументов равен null. |
| InvalidOperationException | Если объект нельзя обработать. |

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* enum [PrintFormat](../../printformat/)
* class [MailPrinter](../)
* namespace [Aspose.Email.Printing](../../mailprinter/)
* assembly [Aspose.Email](../../../)

---

## Print(MailMessage, Stream, PrintFormat) {#print}

Печатает указанный объект сообщения, используя требуемый формат.

```csharp
public void Print(MailMessage message, Stream outputStream, PrintFormat printingFormat)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| message | MailMessage | Файл MSG для печати. |
| outputStream | Stream | Выходной поток. |
| printingFormat | PrintFormat | Формат печати. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Если *printingFormat* не поддерживается. |
| ArgumentNullException | Если один из аргументов равен null. |
| InvalidOperationException | Если объект нельзя обработать. |

### См. также

* class [MailMessage](../../../aspose.email/mailmessage/)
* enum [PrintFormat](../../printformat/)
* class [MailPrinter](../)
* namespace [Aspose.Email.Printing](../../mailprinter/)
* assembly [Aspose.Email](../../../)


