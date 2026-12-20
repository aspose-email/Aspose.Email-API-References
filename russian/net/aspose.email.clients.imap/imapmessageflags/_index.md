---
title: "Класс ImapMessageFlags"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Clients.Imap.ImapMessageFlags. Представляет флаги, связанные с сообщением"
type: docs
weight: 15170
url: /ru/net/aspose.email.clients.imap/imapmessageflags/
---
## ImapMessageFlags class

Представляет флаги, связанные с сообщением.

```csharp
public class ImapMessageFlags : IEquatable<ImapMessageFlags>
```

## Свойства

| Имя | Описание |
| --- | --- |
| static [Answered](../../aspose.email.clients.imap/imapmessageflags/answered/) { get; } | Сообщение было отвечено. |
| static [Deleted](../../aspose.email.clients.imap/imapmessageflags/deleted/) { get; } | Сообщение помечено как "удалённое" для последующего удаления командой EXPUNGE. |
| static [Draft](../../aspose.email.clients.imap/imapmessageflags/draft/) { get; } | Сообщение помечено как черновик. |
| static [Empty](../../aspose.email.clients.imap/imapmessageflags/empty/) { get; } | Флаги не установлены |
| static [Flagged](../../aspose.email.clients.imap/imapmessageflags/flagged/) { get; } | Сообщение помечено как "флаг" для срочного/особого внимания. |
| static [IsRead](../../aspose.email.clients.imap/imapmessageflags/isread/) { get; } | Сообщение было прочитано. |
| static [Recent](../../aspose.email.clients.imap/imapmessageflags/recent/) { get; } | Сообщение "недавно" поступило в этот почтовый ящик. |

## Методы

| Имя | Описание |
| --- | --- |
| static [BitwiseAnd](../../aspose.email.clients.imap/imapmessageflags/bitwiseand/)(ImapMessageFlags, ImapMessageFlags) | Реализует оператор &amp;. |
| static [BitwiseOr](../../aspose.email.clients.imap/imapmessageflags/bitwiseor/#bitwiseor)(ImapMessageFlags, ImapMessageFlags) | Реализует оператор &#x7C;. |
| static [BitwiseOr](../../aspose.email.clients.imap/imapmessageflags/bitwiseor/#bitwiseor_1)(ImapMessageFlags, string) | Реализует оператор &#x7C;. |
| static [BitwiseOr](../../aspose.email.clients.imap/imapmessageflags/bitwiseor/#bitwiseor_2)(string, ImapMessageFlags) | Реализует оператор &#x7C;. |
| static [Keyword](../../aspose.email.clients.imap/imapmessageflags/keyword/)(string) | Сообщение помечено пользовательским флагом. |
| virtual [Equals](../../aspose.email.clients.imap/imapmessageflags/equals/#equals)(ImapMessageFlags) | Определяет, равен ли указанный объект текущему объекту. |
| override [Equals](../../aspose.email.clients.imap/imapmessageflags/equals/#equals_1)(object) | Определяет, равен ли указанный объект этому экземпляру. |
| override [GetHashCode](../../aspose.email.clients.imap/imapmessageflags/gethashcode/)() | Возвращает хеш‑код этого экземпляра. |
| [HasFlag](../../aspose.email.clients.imap/imapmessageflags/hasflag/)(ImapMessageFlags) | Возвращает true, если "who" содержит "flag" |
| [IsEmpty](../../aspose.email.clients.imap/imapmessageflags/isempty/)() | Определяет, пустой ли этот экземпляр. |
| [Split](../../aspose.email.clients.imap/imapmessageflags/split/)() | Разделить на массив. |
| override [ToString](../../aspose.email.clients.imap/imapmessageflags/tostring/)() | Возвращает строку, представляющую этот экземпляр. |
| [operator &amp;](../../aspose.email.clients.imap/imapmessageflags/op_bitwiseand/) | Реализует оператор &amp;. |
| [operator &#x7C;](../../aspose.email.clients.imap/imapmessageflags/op_bitwiseor/#op_bitwiseor) | Реализует оператор &#x7C;. (3 оператора) |
| [operator ==](../../aspose.email.clients.imap/imapmessageflags/op_equality/) | Реализует оператор ==. |
| [implicit operator](../../aspose.email.clients.imap/imapmessageflags/op_implicit/) | Выполняет неявное преобразование из Int64 в `ImapMessageFlags`. |
| [operator !=](../../aspose.email.clients.imap/imapmessageflags/op_inequality/) | Реализует оператор !=. |

### См. также

* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


