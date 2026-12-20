---
title: "ExchangeClient.FolderExists"
second_title: "Aspose.Email для .NET справка по API"
description: "ExchangeClient method. Проверяет, существует ли указанная папка"
type: docs
weight: 190
url: /ru/net/aspose.email.clients.exchange.dav/exchangeclient/folderexists/
---
## FolderExists(string, string) {#folderexists}

Проверяет, существует ли указанная папка.

```csharp
public bool FolderExists(string parentFolderUri, string folderName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | String | URI родительской папки. |
| folderName | String | Имя папки. |

### Возвращаемое значение

`true`, если указанный каталог существует в указанном родительском каталоге; в противном случае `false`.

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *parentFolderUri* или *folderName* равны `null` или `empty` |

### См. также

* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)

---

## FolderExists(string, string, out ExchangeFolderInfo) {#folderexists_1}

Проверяет, существует ли указанная папка.

```csharp
public bool FolderExists(string parentFolderUri, string folderName, out ExchangeFolderInfo folder)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | String | URI родительской папки. |
| folderName | String | Имя папки. |
| folder | ExchangeFolderInfo& | Объект [`ExchangeFolderInfo`](../../../aspose.email.clients.exchange/exchangefolderinfo/), представляющий найденную информацию о каталоге, если каталог существует. |

### Возвращаемое значение

`true`, если указанный каталог существует в указанном родительском каталоге; в противном случае `false`.

### Исключения

| исключение | условие |
| --- | --- |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *parentFolderUri* или *folderName* равны `null` или `empty` |

### См. также

* class [ExchangeFolderInfo](../../../aspose.email.clients.exchange/exchangefolderinfo/)
* class [ExchangeClient](../)
* namespace [Aspose.Email.Clients.Exchange.Dav](../../exchangeclient/)
* assembly [Aspose.Email](../../../)


