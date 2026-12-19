---
title: "Перечисление FileCompatibilityMode"
linktitle: "FileCompatibilityMode"
articleTitle: "FileCompatibilityMode"
second_title: "Aspose.Email for C++"
description: "Определяет внутренние преобразования, которые необходимо выполнять при загрузке или сохранении сообщения."
type: docs
weight: 10
url: /ru/cpp/aspose.email/filecompatibilitymode/
---

## FileCompatibilityMode enumeration (3 values)

Определяет внутренние преобразования, которые необходимо выполнять при загрузке или сохранении сообщения. По умолчанию CR не заменяется на CRLF, Tnef-attachment не сохраняется.

| Значение | Описание |
| --- | --- |
| Нет | Значения не заданы. |
| AllowCROnly | Показывает необходимость принудительной замены разделителей строк на CRLF. |
| PreserveTnefAttachments | Контролирует поведение сохранения вложения TNEF. Эта опция влияет на сообщения, у которых вложение TNEF winmail.dat (если присутствует) было декодировано при загрузке. Если опция включена, ранее декодированный и извлечённый TNEF будет снова закодирован и упакован в вложение winmail.dat во время сохранения сообщения. По умолчанию опция не включена. |

