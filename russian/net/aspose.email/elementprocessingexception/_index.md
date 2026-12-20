---
title: "Класс ElementProcessingException"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.ElementProcessingException. Исключение фиксируется, когда один элемент пакетной операции не удаётся, например, при получении одного сообщения из набора, остальные элементы продолжают обрабатываться."
type: docs
weight: 16130
url: /ru/net/aspose.email/elementprocessingexception/
---
## ElementProcessingException class

Исключение, фиксируемое, когда один элемент пакетной операции не удаётся, например, одно сообщение из набора не может быть получено; остальные элементы продолжают обрабатываться.

```csharp
public class ElementProcessingException : AsposeException
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ElementProcessingException](elementprocessingexception/)(int, Exception) | Инициализирует новый экземпляр класса `ElementProcessingException` для элемента с указанным индексом. |

## Свойства

| Имя | Описание |
| --- | --- |
| [ElementIndex](../../aspose.email/elementprocessingexception/elementindex/) { get; } | Возвращает нулевой индекс элемента, который завершился с ошибкой. |
| [ErrorDetails](../../aspose.email/asposeexception/errordetails/) { get; } | Получает дополнительную информацию об ошибке, если операция её предоставляет. |
| override [Message](../../aspose.email/asposeexception/message/) { get; } | Получает сообщение, описывающее ошибку. |

## Методы

| Имя | Описание |
| --- | --- |
| override [ToString](../../aspose.email/asposeexception/tostring/)() | Возвращает тип, сообщение и трассировку стека исключения. |

### См. также

* class [AsposeException](../asposeexception/)
* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


