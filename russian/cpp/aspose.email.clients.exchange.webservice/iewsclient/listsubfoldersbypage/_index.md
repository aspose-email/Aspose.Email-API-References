---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::ListSubFoldersByPage метод"
linktitle: "ListSubFoldersByPage"
articleTitle: "ListSubFoldersByPage"
second_title: "Aspose.Email for C++"
description: "Ищет указанный каталог в заданном родительском каталоге с постраничным выводом. Метод поддерживает постраничный вывод."
type: docs
weight: 1060
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/listsubfoldersbypage/
---

## ListSubFoldersByPage (1 of 3) {#listsubfoldersbypage_1}

Ищет в указанной папке внутри заданной родительской папки с постраничным выводом. Метод поддерживает постраничный вывод. Вызывается впервые в цикле постраничного вывода.

**Returns:** A ExchangeFolderPageInfo containing the found folder if folder name is specified; otherwise, returns all subfolders

```cpp
ListSubFoldersByPage(System::String parentFolderUri, int32_t itemsPerPage)
```

| Параметр | Описание |
| --- | --- |
| parentFolderUri | URI родительского каталога |
| itemsPerPage | Количество каталогов на странице |

---

## ListSubFoldersByPage (2 of 3) {#listsubfoldersbypage_2}

Ищет указанный каталог в заданном родительском каталоге с постраничным выводом. Метод поддерживает постраничный вывод.

**Returns:** A ExchangeFolderPageInfo containing the found folder if folder name is specified; otherwise, returns all subfolders

```cpp
ListSubFoldersByPage(System::String parentFolderUri, int32_t itemsPerPage, int32_t pageOffset)
```

| Параметр | Описание |
| --- | --- |
| parentFolderUri | URI родительского каталога |
| itemsPerPage | Количество каталогов на странице |
| pageOffset | Смещение следующего элемента в представлении |

---

## ListSubFoldersByPage (3 of 3) {#listsubfoldersbypage_3}

Ищет указанный каталог в заданном родительском каталоге с постраничным выводом. Метод поддерживает постраничный вывод.

**Returns:** A ExchangeFolderPageInfo containing the found folder if folder name is specified; otherwise, returns all subfolders

```cpp
ListSubFoldersByPage(System::String parentFolderUri, System::SharedPtr < PageInfo > page)
```

| Параметр | Описание |
| --- | --- |
| parentFolderUri | URI родительского каталога |
| страница | Информация о странице |

