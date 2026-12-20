---
title: "Класс SmtpException"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.SmtpException. Исключение, которое выбрасывается, когда SMTP‑клиент не может завершить операцию"
type: docs
weight: 18970
url: /ru/net/aspose.email/smtpexception/
---
## SmtpException class

Исключение, которое выбрасывается, когда SMTP‑клиент не может завершить операцию.

```csharp
public class SmtpException : AsposeException
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [SmtpException](smtpexception/#constructor)() | Инициализирует новый экземпляр класса `SmtpException`. |
| [SmtpException](smtpexception/#constructor_1)(SmtpStatusCode) | Инициализирует новый экземпляр класса `SmtpException` с кодом состояния, возвращённым сервером. |
| [SmtpException](smtpexception/#constructor_3)(string) | Инициализирует новый экземпляр класса `SmtpException` с указанным сообщением об ошибке. |
| [SmtpException](smtpexception/#constructor_2)(SmtpStatusCode, string) | Инициализирует новый экземпляр класса `SmtpException` с кодом состояния, возвращённым сервером, и сообщением об ошибке. |
| [SmtpException](smtpexception/#constructor_6)(string, Exception) | Инициализирует новый экземпляр класса `SmtpException` с указанным сообщением об ошибке и ссылкой на исключение, которое её вызвало. |
| [SmtpException](smtpexception/#constructor_5)(string, MailMessage) | Инициализирует новый экземпляр класса `SmtpException` для сообщения, которое не удалось отправить. |
| [SmtpException](smtpexception/#constructor_4)(string, SendMessagesResult) | Инициализирует новый экземпляр класса `SmtpException` с сообщением об ошибке и результатом отправки нескольких сообщений. |
| [SmtpException](smtpexception/#constructor_7)(string, Exception, MailMessage) | Инициализирует новый экземпляр класса `SmtpException` для сообщения, которое не удалось отправить. |

## Свойства

| Имя | Описание |
| --- | --- |
| [ErrorDetails](../../aspose.email/asposeexception/errordetails/) { get; } | Получает дополнительную информацию об ошибке, если операция её предоставляет. |
| override [Message](../../aspose.email/asposeexception/message/) { get; } | Получает сообщение, описывающее ошибку. |
| [OperationDetails](../../aspose.email/smtpexception/operationdetails/) { get; } | Получает результат операции: сообщения, которые были отправлены, и сообщения, которые не удалось отправить, с их ошибками. |
| [StatusCode](../../aspose.email/smtpexception/statuscode/) { get; set; } | Получает или задает код статуса SMTP, возвращаемый сервером. |

## Методы

| Имя | Описание |
| --- | --- |
| override [ToString](../../aspose.email/asposeexception/tostring/)() | Возвращает тип, сообщение и трассировку стека исключения. |

## Замечания

Когда несколько сообщений отправляются одновременно, [`OperationDetails`](./operationdetails/) указывает, какие сообщения были отправлены, а какие не удались.

### См. также

* class [AsposeException](../asposeexception/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


