---
title: "Класс SmtpFailedRecipientException"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Smtp.SmtpFailedRecipientException класс. Представляет исключение, которое возникает, когда указанный получатель неверен"
type: docs
weight: 15970
url: /ru/net/aspose.email.clients.smtp/smtpfailedrecipientexception/
---
## SmtpFailedRecipientException class

Представляет исключение, которое возникает, когда указанный получатель неверен.

```csharp
public class SmtpFailedRecipientException : SmtpException
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [SmtpFailedRecipientException](smtpfailedrecipientexception/#constructor)() | Инициализирует новый экземпляр класса `SmtpFailedRecipientException` |
| [SmtpFailedRecipientException](smtpfailedrecipientexception/#constructor_3)(string) | Инициализирует новый экземпляр класса `SmtpFailedRecipientException` |
| [SmtpFailedRecipientException](smtpfailedrecipientexception/#constructor_1)(SmtpStatusCode, string) | Инициализирует новый экземпляр класса `SmtpFailedRecipientException` |
| [SmtpFailedRecipientException](smtpfailedrecipientexception/#constructor_4)(string, Exception) | Инициализирует новый экземпляр класса `SmtpFailedRecipientException` |
| [SmtpFailedRecipientException](smtpfailedrecipientexception/#constructor_2)(SmtpStatusCode, string, string) | Инициализирует новый экземпляр класса `SmtpFailedRecipientException` |
| [SmtpFailedRecipientException](smtpfailedrecipientexception/#constructor_5)(string, string, Exception) | Инициализирует новый экземпляр класса `SmtpFailedRecipientException` |

## Свойства

| Имя | Описание |
| --- | --- |
| [ErrorDetails](../../aspose.email/asposeexception/errordetails/) { get; } | Получает дополнительную информацию об ошибке, если операция её предоставляет. |
| [FailedRecipient](../../aspose.email.clients.smtp/smtpfailedrecipientexception/failedrecipient/) { get; } | Неудавшийся получатель |
| override [Message](../../aspose.email/asposeexception/message/) { get; } | Получает сообщение, описывающее ошибку. |
| [OperationDetails](../../aspose.email/smtpexception/operationdetails/) { get; } | Получает результат операции: сообщения, которые были отправлены, и сообщения, которые не удалось отправить, с их ошибками. |
| [StatusCode](../../aspose.email/smtpexception/statuscode/) { get; set; } | Получает или задает код статуса SMTP, возвращаемый сервером. |

## Методы

| Имя | Описание |
| --- | --- |
| override [ToString](../../aspose.email/asposeexception/tostring/)() | Возвращает тип, сообщение и трассировку стека исключения. |

### См. также

* class [SmtpException](../../aspose.email/smtpexception/)
* namespace [Aspose.Email.Clients.Smtp](../../aspose.email.clients.smtp/)
* assembly [Aspose.Email](../../)


