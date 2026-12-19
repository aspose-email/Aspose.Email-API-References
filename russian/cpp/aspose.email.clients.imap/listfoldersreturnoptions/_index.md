---
title: "Перечисление ListFoldersReturnOptions"
linktitle: "ListFoldersReturnOptions"
articleTitle: "ListFoldersReturnOptions"
second_title: "Aspose.Email for C++"
description: "Опции возврата для операции ListFolders. Обратите внимание, что эти опции поддерживаются, если сервер поддерживает RFC 5258 \"IMAP LIST Command Extensions\". Смотрите подробнее"
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.imap/listfoldersreturnoptions/
---

## ListFoldersReturnOptions enumeration (3 values)

Опции возврата для операции ListFolders. Обратите внимание, что эти опции поддерживаются, если сервер поддерживает RFC 5258 "IMAP LIST Command Extensions". Подробнее см. https://tools.ietf.org/html/rfc5258

| Значение | Описание |
| --- | --- |
| Нет | Не определено |
| Subscribed | SUBSCRIBED — заставляет команду LIST возвращать состояние подписки для всех соответствующих имен почтовых ящиков. Атрибут "\\Subscribed" ДОЛЖЕН поддерживаться и ДОЛЖЕН быть точно вычислен, когда указана опция возврата SUBSCRIBED. Кроме того, все флаги почтовых ящиков ДОЛЖНЫ быть точно вычислены (это отличается от поведения команды LSUB). |
| Children | CHILDREN — запрашивает информацию о дочерних почтовых ящиках. Эта опция ДОЛЖНА поддерживаться всеми серверами. |

