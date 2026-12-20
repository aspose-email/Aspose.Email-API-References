---
title: "IEWSClient.SyncFolder"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Получает изменения элементов и подпапок в указанной папке"
type: docs
weight: 1430
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/syncfolder/
---
## SyncFolder(string) {#syncfolder_1}

Получает изменения элементов и подпапок в указанной папке.

```csharp
public SyncFolderResult SyncFolder(string folderUri)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | String | URI папки |

### Возвращаемое значение

Возвращает результат операции SyncFolder.

### См. также

* class [SyncFolderResult](../../syncfolderresult/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## SyncFolder(string, SyncFolderType) {#syncfolder_2}

Получает изменения элементов и подпапок в указанной папке.

```csharp
public SyncFolderResult SyncFolder(string folderUri, SyncFolderType syncType)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | String | URI папки |
| syncType | SyncFolderType | Тип синхронизации папки |

### Возвращаемое значение

Возвращает результат операции SyncFolder.

### См. также

* class [SyncFolderResult](../../syncfolderresult/)
* enum [SyncFolderType](../../syncfoldertype/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## SyncFolder(SyncState) {#syncfolder}

Получает изменения элементов в указанной папке.

```csharp
public SyncFolderResult SyncFolder(SyncState syncState)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| syncState | SyncState | Состояние синхронизации. |

### Возвращаемое значение

Возвращает результат операции SyncFolder.

### См. также

* class [SyncFolderResult](../../syncfolderresult/)
* class [SyncState](../../syncstate/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## SyncFolder(string, string) {#syncfolder_3}

Получает изменения элементов в указанной папке.

```csharp
public SyncFolderResult SyncFolder(string folderUri, string syncState)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | String | URI папки |
| syncState | String | Необязательное состояние синхронизации. Должно быть `null` для первой синхронизации. |

### Возвращаемое значение

Возвращает результат операции SyncFolder.

### См. также

* class [SyncFolderResult](../../syncfolderresult/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## SyncFolder(string, string, IEnumerable&lt;string&gt;) {#syncfolder_4}

Получает изменения элементов в указанной папке.

```csharp
public SyncFolderResult SyncFolder(string folderUri, string syncState, 
    IEnumerable<string> ignoreList)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | String | URI папки |
| syncState | String | Необязательное состояние синхронизации. Должно быть `null` для первой синхронизации. |
| ignoreList | IEnumerable`1 | Необязательный список URI элементов, которые следует игнорировать. |

### Возвращаемое значение

Возвращает результат операции SyncFolder.

### См. также

* class [SyncFolderResult](../../syncfolderresult/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


