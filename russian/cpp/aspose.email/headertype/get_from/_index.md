---
title: "метод Aspose::Email::HeaderType::get_From"
linktitle: "get_From"
articleTitle: "get_From"
second_title: "Aspose.Email for C++"
description: "Это поле содержит идентификацию лица(лиц), желающих отправить это сообщение."
type: docs
weight: 120
url: /ru/cpp/aspose.email/headertype/get_from/
---

## get_From {#get_from}

Это поле содержит идентификацию лица(ов), желающих отправить это сообщение. Процесс создания сообщения должен по умолчанию заполнять это поле единственным аутентифицированным адресом машины, указывающим АГЕНТА (человек, система или процесс), составляющего сообщение. Если это не сделано, поле "Sender:" ДОЛЖНО присутствовать. Если поле "From:" ДЕФОЛТНО заполнено таким образом, поле "Sender:" является необязательным и избыточным по отношению к полю "From:".

**Returns:** static System::SharedPtr < HeaderType > Aspose::Email::

```cpp
get_From()
```

