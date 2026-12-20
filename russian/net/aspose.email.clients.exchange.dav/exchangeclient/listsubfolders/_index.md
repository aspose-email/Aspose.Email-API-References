---
title: "ExchangeClient.ListSubFolders"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод ExchangeClient. Получает коллекцию дочерних публичных папок из родительской."
type: docs
weight: 310
url: /ru/net/aspose.email.clients.exchange.dav/exchangeclient/listsubfolders/
---
## ListSubFolders(ExchangeFolderInfo) {#listsubfolders}

Получает коллекцию дочерних публичных папок от родительской

```csharp
public ExchangeFolderInfoCollection ListSubFolders(ExchangeFolderInfo parentFolder)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolder | ExchangeFolderInfo | Родитель [`ExchangeFolderInfo`](../../../aspose.email.clients.exchange/exchangefolderinfo/) |

### Возвращаемое значение

[`ExchangeFolderInfoCollection`](../../../aspose.email.clients.exchange/exchangefolderinfocollection/) that contains subfolders from the parent folder

### См. также

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## ListSubFolders(string) {#listsubfolders_1}

Получает коллекцию дочерних папок от родительской

```csharp
public ExchangeFolderInfoCollection ListSubFolders(string parentFolderUri)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | String | URI родительской папки |

### Возвращаемое значение

[`ExchangeFolderInfoCollection`](../../../aspose.email.clients.exchange/exchangefolderinfocollection/) that contains subfolders from the parent folder

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *parentFolderUri* равно `null` или `empty` |

### См. также

* class [ExchangeFolderInfoCollection](../../../aspose.email.clients.exchange/exchangefolderinfocollection/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


