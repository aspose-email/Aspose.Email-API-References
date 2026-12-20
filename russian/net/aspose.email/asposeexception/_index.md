---
title: "Класс AsposeException"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.AsposeException. Базовый класс исключений, генерируемых Aspose.Email"
type: docs
weight: 280
url: /ru/net/aspose.email/asposeexception/
---
## AsposeException class

Базовый класс исключений, выбрасываемых Aspose.Email.

```csharp
public class AsposeException : Exception
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [AsposeException](asposeexception/#constructor)() | Инициализирует новый экземпляр класса `AsposeException`. |
| [AsposeException](asposeexception/#constructor_1)(Exception) | Инициализирует новый экземпляр класса `AsposeException` со ссылкой на исключение, которое его вызвало. |
| [AsposeException](asposeexception/#constructor_2)(string) | Инициализирует новый экземпляр класса `AsposeException` с указанным сообщением об ошибке. |
| [AsposeException](asposeexception/#constructor_3)(string, Exception) | Инициализирует новый экземпляр класса `AsposeException` с указанным сообщением об ошибке и ссылкой на исключение, которое её вызвало. |
| [AsposeException](asposeexception/#constructor_4)(string, params object[]) | Инициализирует новый экземпляр класса `AsposeException` с сообщением об ошибке, сформированным из составной строки формата. |
| [AsposeException](asposeexception/#constructor_5)(string, string) | Инициализирует новый экземпляр класса `AsposeException` с сообщением об ошибке, сформированным из строки формата с одним аргументом. |

## Свойства

| Имя | Описание |
| --- | --- |
| [ErrorDetails](../../aspose.email/asposeexception/errordetails/) { get; } | Получает дополнительную информацию об ошибке, если операция её предоставляет. |
| override [Message](../../aspose.email/asposeexception/message/) { get; } | Получает сообщение, описывающее ошибку. |

## Методы

| Имя | Описание |
| --- | --- |
| override [ToString](../../aspose.email/asposeexception/tostring/)() | Возвращает тип, сообщение и трассировку стека исключения. |

## Замечания

Отлавливайте этот тип, чтобы обрабатывать любые ошибки, которые библиотека сообщает своими типами исключений, такими как [`FormatNotSupportedException`](../formatnotsupportedexception/), [`SmtpException`](../smtpexception/) или [`ImapException`](../imapexception/).

### См. также

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


