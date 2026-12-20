---
title: "IEWSClient.EmptyFolder"
second_title: "Aspose.Email для .NET справка по API"
description: "IEWSClient метод. Очищает указанный каталог. Подкаталоги не будут удалены, удалённые элементы будут перемещены в папку DeletedItems"
type: docs
weight: 680
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/emptyfolder/
---
## EmptyFolder(string) {#emptyfolder}

Очищает указанную папку. Подпапки не будут удалены; удалённые элементы будут перемещены в папку DeletedItems

```csharp
public void EmptyFolder(string folderUri)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | String | Указывает каталог, который необходимо очистить |

### Исключения

| исключение | условие |
| --- | --- |
| [ExchangeException](../../../aspose.email/exchangeexception/) | Операция EmptyFolder завершилась неудачей |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folderUri* равно `null` или `empty` |

### См. также

* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## EmptyFolder(string, EmptyFolderOptions) {#emptyfolder_1}

Очищает указанную папку

```csharp
public void EmptyFolder(string folderUri, EmptyFolderOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| folderUri | String | Указывает каталог, который необходимо очистить |
| options | EmptyFolderOptions | Указывает параметры очистки каталога |

### Исключения

| исключение | условие |
| --- | --- |
| [ExchangeException](../../../aspose.email/exchangeexception/) | Операция EmptyFolder завершилась неудачей |
| [AsposeArgumentException](../../../aspose.email/asposeargumentexception/) | *folderUri* равно `null` или `empty` |

### См. также

* enum [EmptyFolderOptions](../../emptyfolderoptions/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


