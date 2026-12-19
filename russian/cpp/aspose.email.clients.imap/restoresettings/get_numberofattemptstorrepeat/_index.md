---
title: "Aspose::Email::Clients::Imap::RestoreSettings::get_NumberOfAttemptsToRrepeat метод"
linktitle: "get_NumberOfAttemptsToRrepeat"
articleTitle: "get_NumberOfAttemptsToRrepeat"
second_title: "Aspose.Email for C++"
description: "Получает значение, определяющее количество попыток повторить неудавшуюся операцию. В случае, если какая‑то команда IMAP внутри операции резервного копирования возвращает неудачный результат, клиент IMAP t"
type: docs
weight: 50
url: /ru/cpp/aspose.email.clients.imap/restoresettings/get_numberofattemptstorrepeat/
---

## get_NumberOfAttemptsToRrepeat {#get_numberofattemptstorrepeat}

Получает значение, определяющее количество попыток повторить неудавшуюся операцию. В случае, когда какая‑то команда IMAP в процессе резервного копирования возвращает ошибочный результат, клиент IMAP пытается повторить эту операцию согласно заданному количеству раз. Например, если операция FETCH возвращает ошибку AE_1_1_0243 FETCH 219 (BODY) AE_1_1_0243 NO[UNAVAILABLE] FETCH Service is temporarily not available, клиент пытается выполнить её снова.

**Returns:** int32_t Aspose::Email::Clients::Imap::

```cpp
get_NumberOfAttemptsToRrepeat()
```

