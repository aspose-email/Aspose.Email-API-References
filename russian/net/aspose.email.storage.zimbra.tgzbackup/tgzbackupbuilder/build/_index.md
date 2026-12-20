---
title: "TgzBackupBuilder.Build"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод TgzBackupBuilder. Рекурсивно сканирует inputDirectory в поиске файлов .eml и упаковывает их в импортируемый Zimbra TGZ‑архив в outputArchive."
type: docs
weight: 10
url: /ru/net/aspose.email.storage.zimbra.tgzbackup/tgzbackupbuilder/build/
---
## Build(string, string, string) {#build_1}

Рекурсивно сканирует *inputDirectory* в поиске файлов `*.eml` и упаковывает их в TGZ‑архив, совместимый с Zimbra, в *outputArchive*.

```csharp
public static BuildResult Build(string inputDirectory, string outputArchive, string rootFolderName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| inputDirectory | String | Абсолютный или относительный путь к папке, содержащей исходные файлы EML. Включаются вложенные папки, и их относительные пути сохраняются внутри архива. |
| outputArchive | String | Путь к файлу `.tgz`, который нужно создать. Файл перезаписывается, если он уже существует. Родительский каталог должен существовать до вызова этого метода. |
| rootFolderName | String | Имя верхнего уровня папки внутри архива (например, `\"Imported\"`). Это становится корневой папкой почтового ящика Zimbra, под которой импортируются все сообщения. |

### Возвращаемое значение

Объект [`BuildResult`](../../buildresult/) с количеством успешно записанных сообщений и списком любых ошибок по файлам.

### Исключения

| исключение | условие |
| --- | --- |
| IOException | Выбрасывается, если невозможно создать выходной файл или прочитать входной каталог. |

## Замечания

Для каждого файла EML метод записывает две записи в поток TAR в следующем порядке:

1. Файл `.meta` в формате JSON с метаданными Zimbra (дата, тема, отправитель, дайджест и т.д.).
2. Сам нормализованный файл EML.

Файлы, которые нельзя разобрать, пропускаются; ошибка записывается в [`Errors`](../../buildresult/errors/).

### См. также

* class [BuildResult](../../buildresult/)
* class [TgzBackupBuilder](../)
* namespace [Aspose.Email.Storage.Zimbra.TgzBackup](../../tgzbackupbuilder/)
* assembly [Aspose.Email](../../../)

---

## Build(MboxStorageReader, string, string) {#build}

Читает все сообщения из *mboxStorageReader* и упаковывает их в TGZ‑архив, совместимый с Zimbra, в *outputArchive*.

```csharp
public static BuildResult Build(MboxStorageReader mboxStorageReader, string outputArchive, 
    string rootFolderName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mboxStorageReader | MboxStorageReader | Открытый читатель mbox, расположенный на первом сообщении. |
| outputArchive | String | Путь к файлу `.tgz`, который нужно создать (перезаписывается, если существует). |
| rootFolderName | String | Имя папки Zimbra, получающей сообщения. |

## Замечания

Файл mbox не имеет структуры папок, поэтому все сообщения размещаются непосредственно под *rootFolderName*. Если у сообщения отсутствует заголовок Date, используется дата из разделительной строки mbox \"From \" , либо текущее время, если её нельзя разобрать. Читатель не освобождается этим методом.

### См. также

* class [BuildResult](../../buildresult/)
* class [MboxStorageReader](../../../aspose.email.storage.mbox/mboxstoragereader/)
* class [TgzBackupBuilder](../)
* namespace [Aspose.Email.Storage.Zimbra.TgzBackup](../../tgzbackupbuilder/)
* assembly [Aspose.Email](../../../)


