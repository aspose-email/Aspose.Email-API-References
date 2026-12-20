---
title: "FileCompatibilityMode"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 5250
url: /ru/python-net/aspose.email/filecompatibilitymode/
---

## FileCompatibilityMode enumeration

Определяет внутренние преобразования, <br/>            которые необходимо выполнять при загрузке <br/>            или сохранении сообщения. <br/>            По умолчанию CR не заменяется на CRLF, <br/>            Tnef-вложение не сохраняется.

## Members
| Имя члена | Описание |
| :- | :- |
| NONE | Значения не заданы. |
| ALLOW_CR_ONLY | Показывает необходимость принудительной замены <br/>            разделителей строк на CRLF. |
| PRESERVE_TNEF_ATTACHMENTS | Управляет поведением сохранения вложений TNEF.<br/>            Эта опция влияет на сообщения, у которых вложение TNEF winmail.dat (если присутствует) было декодировано при загрузке.<br/>            Если опция включена, ранее декодированный и извлечённый TNEF будет снова закодирован и упакован в вложение winmail.dat при сохранении сообщения.<br/>            По умолчанию опция не включена. |

### См. также

* namespace [aspose.email](/email/python-net/aspose.email/)
* assembly [Aspose.Email](/email/python-net/)

