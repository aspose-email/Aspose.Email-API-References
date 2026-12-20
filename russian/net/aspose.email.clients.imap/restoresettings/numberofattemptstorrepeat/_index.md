---
title: "RestoreSettings.NumberOfAttemptsToRrepeat"
second_title: "Aspose.Email для .NET справка по API"
description: "Свойство RestoreSettings. Возвращает или задает значение, определяющее количество попыток повторить неудавшуюся операцию. Если какая‑то команда IMAP в процессе резервного копирования возвращает ошибочный результат, клиент IMAP пытается повторить эту операцию указанное количество раз. Например, если операция FETCH возвращает ошибку AE_1_1_0243 FETCH 219 BODY AE_1_1_0243 NOUNAVAILABLE FETCH Service is temporarily not available, клиент пытается выполнить её снова."
type: docs
weight: 50
url: /ru/net/aspose.email.clients.imap/restoresettings/numberofattemptstorrepeat/
---
## RestoreSettings.NumberOfAttemptsToRrepeat property

Получает или задает значение, определяющее количество попыток повторить неудавшуюся операцию. В случае, если какая‑то команда IMAP в процессе резервного копирования возвращает ошибочный результат, клиент IMAP пытается повторить эту операцию указанное количество раз. Например, если операция FETCH возвращает ошибку AE_1_1_0243 FETCH 219 (BODY) AE_1_1_0243 NO[UNAVAILABLE] FETCH Сервис временно недоступен, клиент пытается выполнить её снова.

```csharp
public int NumberOfAttemptsToRrepeat { get; set; }
```

### См. также

* class [RestoreSettings](../)
* namespace [Aspose.Email.Clients.Imap](../../restoresettings/)
* assembly [Aspose.Email](../../../)


