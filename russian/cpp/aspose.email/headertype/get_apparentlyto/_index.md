---
title: "Aspose::Email::HeaderType::get_ApparentlyTo метод"
linktitle: "get_ApparentlyTo"
articleTitle: "get_ApparentlyTo"
second_title: "Aspose.Email for C++"
description: "Вставляется при отправке электронной почты, когда в оригинальном сообщении нет получателя \"To:\"."
type: docs
weight: 20
url: /ru/cpp/aspose.email/headertype/get_apparentlyto/
---

## get_ApparentlyTo {#get_apparentlyto}

Вставляется при отправке письма, когда в оригинальном сообщении нет получателя "To:". Это приводит к тому, что получатели, полученные из конверта, перечисляются в заголовке сообщения. Такое поведение не совсем корректно: MTAs не должны изменять заголовки (за исключением вставки строк Received), и в некоторых случаях это может привести к раскрытию получателей Bcc ненадлежащим получателям. Пример: Apparently-To: someo .nosp@m. ne@s .nosp@m. omedo .nosp@m. main .nosp@m. .com

**Returns:** static System::SharedPtr < HeaderType > Aspose::Email::

```cpp
get_ApparentlyTo()
```

