---
title: "метод Aspose::Email::HeaderType::get_ReturnReceiptTo"
linktitle: "get_ReturnReceiptTo"
articleTitle: "get_ReturnReceiptTo"
second_title: "Aspose.Email for C++"
description: "Отправитель может запросить уведомление о получении, включив это поле заголовка."
type: docs
weight: 220
url: /ru/cpp/aspose.email/headertype/get_returnreceiptto/
---

## get_ReturnReceiptTo {#get_returnreceiptto}

Отправитель может запросить уведомление о получении, включив это поле заголовка. Уведомление о получении отправляется на адрес Return-Path письма, а не на адрес, указанный в поле заголовка Return-Receipt-To. Этот заголовок нестандартный и в основном не поддерживается. Вместо него используйте Disposition-Notification-To. Даже если поддерживается, нет гарантии, что уведомление будет отправлено.

**Returns:** static System::SharedPtr < HeaderType > Aspose::Email::

```cpp
get_ReturnReceiptTo()
```

