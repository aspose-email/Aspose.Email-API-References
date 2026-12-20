---
title: "MailPrinter.Print"
second_title: "Aspose.Email 的 .NET API 参考"
description: "MailPrinter 方法。使用指定的格式打印指定的 MSG 对象"
type: docs
weight: 130
url: /zh/net/aspose.email.printing/mailprinter/print/
---
## Print(MapiMessage, string, PrintFormat) {#print_3}

使用所需的格式打印指定的 MSG 对象。

```csharp
public void Print(MapiMessage message, string outputFile, PrintFormat printingFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MapiMessage | 要打印的 MSG 文件。 |
| outputFile | 字符串 | 输出文件。 |
| printingFormat | PrintFormat | 打印格式。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | 如果 *printingFormat* 不受支持。 |
| ArgumentNullException | 如果其中一个参数为 null。 |
| InvalidOperationException | 如果对象无法处理。 |

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* enum [PrintFormat](../../printformat/)
* class [MailPrinter](../)
* namespace [Aspose.Email.Printing](../../mailprinter/)
* assembly [Aspose.Email](../../../)

---

## Print(MapiMessage, Stream, PrintFormat) {#print_2}

使用所需的格式打印指定的 MSG 对象。

```csharp
public void Print(MapiMessage message, Stream outputStream, PrintFormat printingFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MapiMessage | 要打印的 MSG 文件。 |
| outputStream | Stream | 输出流。 |
| printingFormat | PrintFormat | 打印格式。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | 如果 *printingFormat* 不受支持。 |
| ArgumentNullException | 如果其中一个参数为 null。 |
| InvalidOperationException | 如果对象无法处理。 |

### 另请参见

* class [MapiMessage](../../../aspose.email.mapi/mapimessage/)
* enum [PrintFormat](../../printformat/)
* class [MailPrinter](../)
* namespace [Aspose.Email.Printing](../../mailprinter/)
* assembly [Aspose.Email](../../../)

---

## Print(MailMessage, string, PrintFormat) {#print_1}

使用所需的格式打印指定的消息对象。

```csharp
public void Print(MailMessage message, string outputFile, PrintFormat printingFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MailMessage | 要打印的 MSG 文件。 |
| outputFile | 字符串 | 输出文件。 |
| printingFormat | PrintFormat | 打印格式。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | 如果 *printingFormat* 不受支持。 |
| ArgumentNullException | 如果其中一个参数为 null。 |
| InvalidOperationException | 如果对象无法处理。 |

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* enum [PrintFormat](../../printformat/)
* class [MailPrinter](../)
* namespace [Aspose.Email.Printing](../../mailprinter/)
* assembly [Aspose.Email](../../../)

---

## Print(MailMessage, Stream, PrintFormat) {#print}

使用所需的格式打印指定的消息对象。

```csharp
public void Print(MailMessage message, Stream outputStream, PrintFormat printingFormat)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | MailMessage | 要打印的 MSG 文件。 |
| outputStream | Stream | 输出流。 |
| printingFormat | PrintFormat | 打印格式。 |

### 异常

| 异常 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | 如果 *printingFormat* 不受支持。 |
| ArgumentNullException | 如果其中一个参数为 null。 |
| InvalidOperationException | 如果对象无法处理。 |

### 另请参见

* class [MailMessage](../../../aspose.email/mailmessage/)
* enum [PrintFormat](../../printformat/)
* class [MailPrinter](../)
* namespace [Aspose.Email.Printing](../../mailprinter/)
* assembly [Aspose.Email](../../../)


