---
title: "Класс TgzBackupBuilder"
second_title: "Aspose.Email для .NET справка по API"
description: "Класс Aspose.Email.Storage.Zimbra.TgzBackup.TgzBackupBuilder. Сканирует дерево каталогов с файлами EML и записывает их в сжатый GZip TAR‑архив в формате, требуемом инструментом импорта почтовых ящиков Zimbra zmmailbox importMailbox."
type: docs
weight: 19530
url: /ru/net/aspose.email.storage.zimbra.tgzbackup/tgzbackupbuilder/
---
## TgzBackupBuilder class

Сканирует дерево каталогов с файлами EML и записывает их в архив TAR, сжатый GZip, в формате, требуемом инструментом импорта почтовых ящиков Zimbra (`zmmailbox importMailbox`).

```csharp
public static class TgzBackupBuilder
```

## Методы

| Имя | Описание |
| --- | --- |
| static [Build](../../aspose.email.storage.zimbra.tgzbackup/tgzbackupbuilder/build/#build)(MboxStorageReader, string, string) | Читает все сообщения из *mboxStorageReader* и упаковывает их в TGZ‑архив, совместимый с Zimbra, в *outputArchive*. |
| static [Build](../../aspose.email.storage.zimbra.tgzbackup/tgzbackupbuilder/build/#build_1)(string, string, string) | Рекурсивно сканирует *inputDirectory* в поиске файлов `*.eml` и упаковывает их в TGZ‑архив, совместимый с Zimbra, в *outputArchive*. |

## Замечания

Каждый файл EML хранится вместе с сопутствующим JSON‑файлом `.meta`, содержащим специфичные для Zimbra метаданные (идентификатор элемента, путь к папке, флаги, отправитель, дайджест и т.д.). Относительная структура подпапок исходного каталога сохраняется в архиве, чтобы сообщения оказались в правильных папках Zimbra после импорта.

### См. также

* namespace [Aspose.Email.Storage.Zimbra.TgzBackup](../../aspose.email.storage.zimbra.tgzbackup/)
* assembly [Aspose.Email](../../)


