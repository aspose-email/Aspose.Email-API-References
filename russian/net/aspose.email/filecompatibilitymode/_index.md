---
title: "Перечисление FileCompatibilityMode"
second_title: "Aspose.Email для .NET справка по API"
description: "Перечисление Aspose.Email.FileCompatibilityMode. Определяет преобразования, применяемые при загрузке или сохранении сообщения. Значения могут комбинироваться."
type: docs
weight: 16310
url: /ru/net/aspose.email/filecompatibilitymode/
---
## FileCompatibilityMode enumeration

Определяет преобразования, применяемые при загрузке или сохранении сообщения. Значения могут быть объединены.

```csharp
[Flags]
public enum FileCompatibilityMode
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| None | `0` | Без преобразований. |
| AllowCROnly | `1` | Разрывы строк, представляющие собой одиночный CR, заменяются на CRLF. |
| PreserveTnefAttachments | `2` | Контролирует поведение сохранения вложений TNEF. Эта опция влияет на сообщения, у которых вложение TNEF winmail.dat (если присутствует) было декодировано при загрузке. Если опция включена, ранее декодированный и извлечённый TNEF будет заново закодирован и упакован в вложение winmail.dat при сохранении сообщения. По умолчанию опция не включена. |

### См. также

* namespace [Aspose.Email](../../aspose.email/)
* assembly [Aspose.Email](../../)


