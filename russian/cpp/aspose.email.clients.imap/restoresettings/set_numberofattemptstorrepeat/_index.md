---
title: "Aspose::Email::Clients::Imap::RestoreSettings::set_NumberOfAttemptsToRrepeat метод"
linktitle: "set_NumberOfAttemptsToRrepeat"
articleTitle: "set_NumberOfAttemptsToRrepeat"
second_title: "Aspose.Email for C++"
description: "Устанавливает значение, определяющее количество попыток повторить неудавшуюся операцию. В случае, если какая‑то команда IMAP внутри операции резервного копирования возвращает неудачный результат, клиент IMAP t"
type: docs
weight: 150
url: /ru/cpp/aspose.email.clients.imap/restoresettings/set_numberofattemptstorrepeat/
---

## set_NumberOfAttemptsToRrepeat {#set_numberofattemptstorrepeat}

Устанавливает значение, определяющее количество попыток повторить неудавшуюся операцию. В случае, если какая‑то команда IMAP внутри операции резервного копирования возвращает ошибочный результат, клиент IMAP пытается повторить эту операцию снова согласно заданному количеству раз. Например, если операция FETCH возвращает ошибку AE_1_1_0243 FETCH 219 (BODY) AE_1_1_0243 NO[UNAVAILABLE] FETCH Сервис временно недоступен, клиент пытается выполнить её снова.

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
set_NumberOfAttemptsToRrepeat(int32_t value)
```

| Параметр | Описание |
| --- | --- |
| значение |  |

