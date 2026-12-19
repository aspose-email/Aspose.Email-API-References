---
title: "метод Aspose::Email::Metered::SetMeteredKey"
linktitle: "SetMeteredKey"
articleTitle: "SetMeteredKey"
second_title: "Aspose.Email for C++"
description: "Устанавливает публичный и приватный ключ Metered."
type: docs
weight: 90
url: /ru/cpp/aspose.email/metered/setmeteredkey/
---

## SetMeteredKey {#setmeteredkey}

Устанавливает публичный и приватный ключ измеряемой лицензии. Если вы приобрели измеряемую лицензию, при запуске приложения этот API должен быть вызван; обычно этого достаточно. Однако, если постоянно не удаётся загрузить данные о потреблении и проходит более 24 часов, лицензия будет переведена в статус оценки; чтобы избежать такой ситуации, следует регулярно проверять статус лицензии, и если он находится в статусе оценки, вызвать этот API снова.

**Returns:** void Aspose::Email::

```cpp
SetMeteredKey(System::String publicKey, System::String privateKey)
```

| Параметр | Описание |
| --- | --- |
| publicKey | публичный ключ |
| privateKey | закрытый ключ |

