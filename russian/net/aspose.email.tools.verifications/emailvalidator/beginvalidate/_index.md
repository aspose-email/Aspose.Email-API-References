---
title: "EmailValidator.BeginValidate"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод EmailValidator. Запускает асинхронный процесс проверки адреса электронной почты"
type: docs
weight: 70
url: /ru/net/aspose.email.tools.verifications/emailvalidator/beginvalidate/
---
## EmailValidator.BeginValidate method

Запускает асинхронный процесс проверки адреса электронной почты.

```csharp
public IAsyncResult BeginValidate(string mailAddress, ValidationPolicy policy, 
    out ValidationResult result, AsyncCallback asyncCallback, object stateObject)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mailAddress | String | Адрес электронной почты для проверки. |
| policy | ValidationPolicy | Политика процесса проверки. |
| result | ValidationResult& | Результат процесса проверки. |
| asyncCallback | AsyncCallback | Делегат AsyncCallback |
| stateObject | Object | Объект, содержащий информацию о состоянии для этого запроса. |

### Возвращаемое значение

IAsyncResult, ссылающийся на асинхронное соединение.

### См. также

* enum [ValidationPolicy](../../validationpolicy/)
* class [ValidationResult](../../validationresult/)
* class [EmailValidator](../)
* namespace [Aspose.Email.Tools.Verifications](../../emailvalidator/)
* assembly [Aspose.Email](../../../)


