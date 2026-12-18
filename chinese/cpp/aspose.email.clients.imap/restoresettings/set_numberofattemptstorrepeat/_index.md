---
title: "Aspose::Email::Clients::Imap::RestoreSettings::set_NumberOfAttemptsToRrepeat 方法"
linktitle: "set_NumberOfAttemptsToRrepeat"
articleTitle: "set_NumberOfAttemptsToRrepeat"
second_title: "Aspose.Email for C++"
description: "设置定义重复失败操作的尝试次数的值。如果备份操作中的某些 IMAP 命令返回失败结果，IMAP 客户端 t"
type: docs
weight: 150
url: /zh/cpp/aspose.email.clients.imap/restoresettings/set_numberofattemptstorrepeat/
---

## set_NumberOfAttemptsToRrepeat {#set_numberofattemptstorrepeat}

设置定义重复失败操作次数的值。如果备份操作中的某些 IMAP 命令返回失败结果，IMAP 客户端会根据定义的次数再次尝试执行该操作。例如，如果 FETCH 操作返回错误 AE_1_1_0243 FETCH 219 (BODY) AE_1_1_0243 NO[UNAVAILABLE] FETCH 服务暂时不可用，客户端会再次尝试执行它。

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
set_NumberOfAttemptsToRrepeat(int32_t value)
```

| 参数 | 描述 |
| --- | --- |
| 值 |  |

