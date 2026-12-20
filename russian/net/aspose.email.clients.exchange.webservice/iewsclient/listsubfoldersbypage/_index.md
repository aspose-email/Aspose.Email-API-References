---
title: "IEWSClient.ListSubFoldersByPage"
second_title: "Aspose.Email для .NET справка по API"
description: "Метод IEWSClient. Ищет указанную папку в заданной родительской папке с поддержкой постраничного вывода. Метод поддерживает постраничный вывод."
type: docs
weight: 1190
url: /ru/net/aspose.email.clients.exchange.webservice/iewsclient/listsubfoldersbypage/
---
## ListSubFoldersByPage(string, PageInfo) {#listsubfoldersbypage}

Ищет указанную папку в заданной родительской папке с постраничным выводом. Метод поддерживает постраничный вывод.

```csharp
public ExchangeFolderPageInfo ListSubFoldersByPage(string parentFolderUri, PageInfo page)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | String | URI родительской папки |
| страница | PageInfo | Информация о странице |

### Возвращаемое значение

Объект [`ExchangeFolderPageInfo`](../../../aspose.email.clients.exchange/exchangefolderpageinfo/), содержащий найденную папку, если указано имя папки; в противном случае возвращает все подпапки.

### См. также

* class [ExchangeFolderPageInfo](../../../aspose.email.clients.exchange/exchangefolderpageinfo/)
* class [PageInfo](../../../aspose.email.clients/pageinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListSubFoldersByPage(string, int) {#listsubfoldersbypage_1}

Ищет указанную папку в заданной родительской папке с постраничным выводом. Метод поддерживает постраничный вывод. Вызывается впервые в цикле постраничного вывода.

```csharp
public ExchangeFolderPageInfo ListSubFoldersByPage(string parentFolderUri, int itemsPerPage)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | String | URI родительской папки |
| itemsPerPage | Int32 | Количество папок на странице |

### Возвращаемое значение

Объект [`ExchangeFolderPageInfo`](../../../aspose.email.clients.exchange/exchangefolderpageinfo/), содержащий найденную папку, если указано имя папки; в противном случае возвращает все подпапки.

### См. также

* class [ExchangeFolderPageInfo](../../../aspose.email.clients.exchange/exchangefolderpageinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)

---

## ListSubFoldersByPage(string, int, int) {#listsubfoldersbypage_2}

Ищет указанную папку в заданной родительской папке с постраничным выводом. Метод поддерживает постраничный вывод.

```csharp
public ExchangeFolderPageInfo ListSubFoldersByPage(string parentFolderUri, int itemsPerPage, 
    int pageOffset)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| parentFolderUri | String | URI родительской папки |
| itemsPerPage | Int32 | Количество папок на странице |
| pageOffset | Int32 | Смещение следующего элемента в представлении |

### Возвращаемое значение

Объект [`ExchangeFolderPageInfo`](../../../aspose.email.clients.exchange/exchangefolderpageinfo/), содержащий найденную папку, если указано имя папки; в противном случае возвращает все подпапки.

### См. также

* class [ExchangeFolderPageInfo](../../../aspose.email.clients.exchange/exchangefolderpageinfo/)
* interface [IEWSClient](../)
* namespace [Aspose.Email.Clients.Exchange.WebService](../../iewsclient/)
* assembly [Aspose.Email](../../../)


