---
title: "Aspose::Email::HeaderType::get_ReturnReceiptTo 方法"
linktitle: "get_ReturnReceiptTo"
articleTitle: "get_ReturnReceiptTo"
second_title: "Aspose.Email for C++"
description: "发送者可以通过包含此标头字段来请求回执。"
type: docs
weight: 220
url: /zh/cpp/aspose.email/headertype/get_returnreceiptto/
---

## get_ReturnReceiptTo {#get_returnreceiptto}

发送者可以通过包含此标头字段请求回执。回执将发送到 Return-Path 地址，而不是 Return-Receipt-To 标头字段中指定的地址。此标头是非标准的，且大多不受支持。请改用 Disposition-Notification-To。即使受支持，也不能保证会发送回执。

**Returns:** static System::SharedPtr < HeaderType > Aspose::Email::

```cpp
get_ReturnReceiptTo()
```

