---
title: "IEWSClient.DeleteFolders"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Удаляет указанные папки"
type: docs
weight: 610
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/deletefolders/
---
## DeleteFolders(ExchangeFolderInfoCollection) {#deletefolders}

Удаляет указанные папки

```csharp
public void DeleteFolders(ExchangeFolderInfoCollection folders)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folders | ExchangeFolderInfoCollection | Коллекция [`ExchangeFolderInfoCollection`](../../../aspose.email.clients.exchange/exchangefolderinfocollection/) содержащая информацию о папках для удаления |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folders* равен `null` |

### См. также

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteFolders(StringCollection) {#deletefolders_2}

Удаляет указанные папки

```csharp
public void DeleteFolders(StringCollection folderUris)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUris | StringCollection | URI папок |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folderUris* равно `null` |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteFolders(ExchangeFolderInfoCollection, bool) {#deletefolders_1}

Удаляет указанные папки

```csharp
public void DeleteFolders(ExchangeFolderInfoCollection folders, bool deletePermanently)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folders | ExchangeFolderInfoCollection | Коллекция [`ExchangeFolderInfoCollection`](../../../aspose.email.clients.exchange/exchangefolderinfocollection/) содержащая информацию о папках для удаления |
| deletePermanently | Boolean | Указывает, следует ли удалять папку навсегда или переместить её в папку DeletedItems |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folders* равен `null` |

### См. также

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## DeleteFolders(StringCollection, bool) {#deletefolders_3}

Удаляет папку

```csharp
public void DeleteFolders(StringCollection folderUris, bool deletePermanently)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUris | StringCollection | URI папки |
| deletePermanently | Boolean | Указывает, следует ли удалять папку навсегда или переместить её в папку DeletedItems |

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentNullException](../../../aspose.email/asposeargumentnullexception/) | *folderUris* равно `null` |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


