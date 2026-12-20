---
title: "FolderInfo.GetSubFolder"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод FolderInfo. Получает подпапку с указанным именем"
type: docs
weight: 300
url: /ru/net/aspose.email.storage.pst/folderinfo/getsubfolder/
---
## GetSubFolder(string) {#getsubfolder}

Получает подпапку с указанным именем.

```csharp
public FolderInfo GetSubFolder(string name)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя подпапки. Сравнение чувствительно к регистру. |

### Возвращаемое значение

Подпапка или `null`, если подпапка с таким именем не существует.

### См. также

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetSubFolder(string, bool) {#getsubfolder_1}

Получает подпапку с указанным именем, при необходимости игнорируя регистр.

```csharp
public FolderInfo GetSubFolder(string name, bool ignoreCase)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя подпапки. |
| ignoreCase | Boolean | `true` для сравнения имён без учёта регистра. |

### Возвращаемое значение

Подпапка или `null`, если подпапка с таким именем не существует.

### См. также

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)

---

## GetSubFolder(string, bool, bool) {#getsubfolder_2}

Извлекает подпапку с указанным именем из текущей папки.

```csharp
public FolderInfo GetSubFolder(string name, bool ignoreCase, bool handlePathSeparator)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | String | Имя подпапки для получения. |
| ignoreCase | Boolean | Указывает, следует ли выполнять поиск папок с заданным именем без учёта регистра. |
| handlePathSeparator | Boolean | Указывает, следует ли рассматривать указанное имя папки как путь, если оно содержит обратные слеши. |

### Возвращаемое значение

Объект [`FolderInfo`](../), представляющий полученную подпапку, или `null`, если подпапка не найдена.

## Замечания

*name* параметр указывает имя подпапки для получения. *ignoreCase* параметр определяет, должен ли поиск имени подпапки быть чувствительным к регистру или нет. Если установлен `true`, поиск будет без учёта регистра, иначе — с учётом регистра. *handlePathSeparator* параметр указывает, следует ли рассматривать указанное имя папки как путь, если оно содержит обратные слеши. Если установлен `true`, метод будет интерпретировать имя папки как путь, пытаясь перейти к подпапке по этому пути. Если установлен `false`, метод будет рассматривать имя папки как простое имя, ищя подпапку с точным совпадением. Если подпапка найдена, метод возвращает объект [`FolderInfo`](../), представляющий полученную подпапку. Если подпапка не найдена, метод возвращает `null`.

### См. также

* class [FolderInfo](../)
* namespace [Aspose.Email.Storage.Pst](../../folderinfo/)
* assembly [Aspose.Email](../../../)


