---
title: "Aspose::Email::HeaderType::get_ApparentlyTo 方法"
linktitle: "get_ApparentlyTo"
articleTitle: "get_ApparentlyTo"
second_title: "Aspose.Email for C++"
description: "当原始消息中没有 “To:” 收件人时，由发送电子邮件时插入。"
type: docs
weight: 20
url: /zh/cpp/aspose.email/headertype/get_apparentlyto/
---

## get_ApparentlyTo {#get_apparentlyto}

在原始邮件中没有 "To:" 收件人时，通过发送电子邮件插入。此操作会将从信封派生的收件人列在邮件标题中。此行为并不完全正确，MTA 不应修改头部（除插入 Received 行外），在某些情况下可能导致 Bcc 收件人被错误地泄露给非 Bcc 收件人。示例：Apparently-To: someo .nosp@m. ne@s .nosp@m. omedo .nosp@m. main .nosp@m. .com

**Returns:** static System::SharedPtr < HeaderType > Aspose::Email::

```cpp
get_ApparentlyTo()
```

