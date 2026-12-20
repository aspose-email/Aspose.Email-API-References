---
title: "Перечисление ListFoldersReturnOptions"
second_title: "Aspose.Email для .NET справка по API"
description: "Aspose.Email.Clients.Imap.ListFoldersReturnOptions перечисление. Параметры возврата для операции ListFolders. Обратите внимание, что эти параметры поддерживаются, если сервер поддерживает расширения команды IMAP LIST RFC 5258. Подробнее см. https//tools.ietf.org/html/rfc5258"
type: docs
weight: 15330
url: /ru/net/aspose.email.clients.imap/listfoldersreturnoptions/
---
## ListFoldersReturnOptions enumeration

Параметры возврата для операции ListFolders. Обратите внимание, эти параметры поддерживаются, если сервер поддерживает RFC 5258 «IMAP LIST Command Extensions». Подробнее см. в https://tools.ietf.org/html/rfc5258

```csharp
[Flags]
public enum ListFoldersReturnOptions
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| None | `0` | Не определено |
| Subscribed | `1` | SUBSCRIBED - заставляет команду LIST возвращать состояние подписки для всех подходящих имён почтовых ящиков. Атрибут "\\Subscribed" ДОЛЖЕН поддерживаться и ДОЛЖЕН быть точно вычислен, когда указана опция возврата SUBSCRIBED. Кроме того, все флаги почтовых ящиков ДОЛЖНЫ быть точно вычислены (это отличается от поведения команды LSUB). |
| Children | `2` | CHILDREN - запрашивает информацию о дочерних почтовых ящиках. Эта опция ДОЛЖНА поддерживаться всеми серверами. |

### См. также

* namespace [Aspose.Email.Clients.Imap](../../aspose.email.clients.imap/)
* assembly [Aspose.Email](../../)


