---
title: "Aspose::Email::HeaderType::get_DispositionNotificationTo 方法"
linktitle: "get_DispositionNotificationTo"
articleTitle: "get_DispositionNotificationTo"
second_title: "Aspose.Email for C++"
description: "当设置 DispositionNotificationTo 字段时，会发出对 MDN（Message Delivery Notification）的请求。"
type: docs
weight: 100
url: /zh/cpp/aspose.email/headertype/get_dispositionnotificationto/
---

## get_DispositionNotificationTo {#get_dispositionnotificationto}

当设置 DispositionNotificationTo 字段时，会发出对 MDN（消息送达通知）的请求。收件人的邮件软件（Outlook、Eudora 等）可能会静默忽略该请求，或弹出提示让用户授权发送 MDN。无法保证 "回执"。DispositionNotificationTo 字段已成为请求回执（即 MDN 或消息送达通知）的事实标准。

**Returns:** static System::SharedPtr < HeaderType > Aspose::Email::

```cpp
get_DispositionNotificationTo()
```

