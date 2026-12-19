---
title: "Перечисление MapiMessageFlags"
linktitle: "MapiMessageFlags"
articleTitle: "MapiMessageFlags"
second_title: "Aspose.Email for C++"
description: "MapiMessageFlags."
type: docs
weight: 10
url: /ru/cpp/aspose.email.mapi/mapimessageflags/
---

## MapiMessageFlags enumeration (15 values)

MapiMessageFlags.

| Значение | Описание |
| --- | --- |
| MSGFLAG_ZERO |  |
| MSGFLAG_READ | Сообщение помечено как прочитанное. |
| MSGFLAG_UNMODIFIED | Сообщение не было изменено с момента первого сохранения (если не отправлено) или доставки (если отправлено). |
| MSGFLAG_SUBMIT | Сообщение помечено для отправки в результате вызова IMessage::SubmitMessage. Поставщики хранилища сообщений устанавливают этот флаг; клиент имеет доступ только для чтения. |
| MSGFLAG_UNSENT | Сообщение всё ещё составляется. Оно сохранено, но не отправлено. |
| MSGFLAG_HASATTACH | Сообщение содержит как минимум одно вложение. |
| MSGFLAG_FROMME | Пользователь, получающий сообщение, также был пользователем, отправившим сообщение. |
| MSGFLAG_ASSOCIATED | MSGFLAG_ASSOCIATED. |
| MSGFLAG_RESEND | Сообщение включает запрос на повторную отправку с отчетом о недоставке. |
| MSGFLAG_NOTIFYREAD | Пользователь, отправивший сообщение, запросил уведомление, когда получатель впервые его прочитает. |
| MSGFLAG_NOTIFYUNREAD | Пользователь, отправивший сообщение, запросил уведомление, когда получатель удалит его до чтения или объект Message истечёт. |
| MSGFLAG_EVERREAD | Сообщение было прочитано как минимум один раз. Этот флаг устанавливается или сбрасывается сервером каждый раз, когда флаг MSGFLAG_READ устанавливается или сбрасывается. |
| MSGFLAG_ORIGIN_X400 | Входящее сообщение поступило по каналу X.400. |
| MSGFLAG_ORIGIN_INTERNET | Входящее сообщение поступило через Интернет. |
| MSGFLAG_ORIGIN_MISC_EXT | Входящее сообщение поступило по внешней ссылке, отличной от X.400 или Интернета. |

