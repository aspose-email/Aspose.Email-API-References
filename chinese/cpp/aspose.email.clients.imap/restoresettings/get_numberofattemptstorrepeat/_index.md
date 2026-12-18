---
title: "Aspose::Email::Clients::Imap::RestoreSettings::get_NumberOfAttemptsToRrepeat 方法"
linktitle: "get_NumberOfAttemptsToRrepeat"
articleTitle: "get_NumberOfAttemptsToRrepeat"
second_title: "Aspose.Email for C++"
description: "获取定义重复失败操作的尝试次数的值。如果备份操作中的某些 IMAP 命令返回失败结果，IMAP 客户端 t"
type: docs
weight: 50
url: /zh/cpp/aspose.email.clients.imap/restoresettings/get_numberofattemptstorrepeat/
---

## get_NumberOfAttemptsToRrepeat {#get_numberofattemptstorrepeat}

获取定义重复失败操作次数的值。如果备份操作中的某些 IMAP 命令返回失败结果，IMAP 客户端会根据定义的次数再次尝试执行该操作。例如，如果 FETCH 操作返回错误 AE_1_1_0243 FETCH 219 (BODY) AE_1_1_0243 NO[UNAVAILABLE] FETCH 服务暂时不可用，客户端会再次尝试执行它。

**Returns:** int32_t Aspose::Email::Clients::Imap::

```cpp
get_NumberOfAttemptsToRrepeat()
```

