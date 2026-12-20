---
title: "ListFoldersReturnOptions"
second_title: "Aspose.Email для Python через .NET справочник API"
description: 
type: docs
weight: 550
url: /ru/python-net/aspose.email.clients.imap/listfoldersreturnoptions/
---

## ListFoldersReturnOptions enumeration

Параметры возврата для операции ListFolders<br/>            Обратите внимание, эти параметры поддерживаются, если сервер поддерживает RFC 5258 "IMAP LIST Command Extensions"<br/>            Подробнее по ссылке https://tools.ietf.org/html/rfc5258

## Members
| Имя члена | Описание |
| :- | :- |
| NONE | Не определено |
| SUBSCRIBED | SUBSCRIBED — заставляет команду LIST возвращать состояние подписки для всех совпадающих имен почтовых ящиков.  <br/>            Атрибут "\Subscribed" ДОЛЖЕН поддерживаться и ДОЛЖЕН быть точно вычислен, когда указана опция возврата SUBSCRIBED.  <br/>            Кроме того, все флаги почтовых ящиков ДОЛЖНЫ быть точно вычислены (это отличается от поведения команды LSUB). |
| CHILDREN | CHILDREN — запрашивает информацию о дочерних почтовых ящиках. Эта опция ДОЛЖНА поддерживаться всеми серверами. |

### См. также

* namespace [aspose.email.clients.imap](/email/python-net/aspose.email.clients.imap/)
* assembly [Aspose.Email](/email/python-net/)

