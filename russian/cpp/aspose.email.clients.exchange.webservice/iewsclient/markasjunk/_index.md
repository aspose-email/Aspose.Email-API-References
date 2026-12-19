---
title: "Aspose::Email::Clients::Exchange::WebService::IEWSClient::MarkAsJunk метод"
linktitle: "MarkAsJunk"
articleTitle: "MarkAsJunk"
second_title: "Aspose.Email for C++"
description: "Метод MarkAsJunk перемещает почтовые сообщения в папку спама и блокирует отправителя сообщения."
type: docs
weight: 1140
url: /ru/cpp/aspose.email.clients.exchange.webservice/iewsclient/markasjunk/
---

## MarkAsJunk (1 of 5) {#markasjunk_1}

Метод MarkAsJunk перемещает почтовые сообщения в папку спама и блокирует отправителя сообщения.

**Returns:** Returns the array of message ID which are moved to the junk mail folder.

```cpp
MarkAsJunk(bool isJunk, bool moveItem, const System::ArrayPtr< System::String > & messageUriEn)
```

| Параметр | Описание |
| --- | --- |
| isJunk | Указывает, помечены ли сообщения как спам. Если значение true, отправитель сообщения добавляется в черный список. Если значение false, отправитель сообщения удаляется из черного списка. |
| moveItem | Указывает, перемещены ли сообщения в папку спама. |
| messageUriEn | Массив URI сообщений |

---

## MarkAsJunk (2 of 5) {#markasjunk_2}

Метод MarkAsJunk перемещает почтовые сообщения в папку спама и блокирует отправителя сообщения.

**Returns:** Returns the array of message ID which are moved to the junk mail folder.

```cpp
MarkAsJunk(bool isJunk, bool moveItem, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageUriEn)
```

| Параметр | Описание |
| --- | --- |
| isJunk | Указывает, помечены ли сообщения как спам. Если значение true, отправитель сообщения добавляется в черный список. Если значение false, отправитель сообщения удаляется из черного списка. |
| moveItem | Указывает, перемещены ли сообщения в папку спама. |
| messageUriEn | Перечисление URI сообщений |

---

## MarkAsJunk (3 of 5) {#markasjunk_3}

Метод MarkAsJunk перемещает почтовые сообщения в папку спама и блокирует отправителя сообщения.

**Returns:** virtual void Aspose::Email::Clients::Exchange::WebService::

```cpp
MarkAsJunk(bool isJunk, bool moveItem, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageUriEn, System::ArrayPtr< System::String > & movedMessageIds, System::ArrayPtr< System::String > & failedMessageIds, System::ArrayPtr< System::String > & errorMessages)
```

| Параметр | Описание |
| --- | --- |
| isJunk | Указывает, помечены ли сообщения как спам. Если значение true, отправитель сообщения добавляется в черный список. Если значение false, отправитель сообщения удаляется из черного списка. |
| moveItem | Указывает, перемещены ли сообщения в папку спама. |
| messageUriEn | Перечисление URI сообщений |
| movedMessageIds | Возвращает массив идентификаторов сообщений, которые перемещены в папку спама. |
| failedMessageIds | Возвращает массив идентификаторов сообщений, которые не были перемещены в папку спама. |
| errorMessages | Сообщения об ошибках для неудавшихся операций |

---

## MarkAsJunk (4 of 5) {#markasjunk_4}

Метод MarkAsJunk перемещает почтовые сообщения в папку спама и блокирует отправителя сообщения.

**Returns:** Returns the array of message ID which are moved to the junk mail folder.

```cpp
MarkAsJunk(bool isJunk, const System::ArrayPtr< System::String > & messageUriEn)
```

| Параметр | Описание |
| --- | --- |
| isJunk | Указывает, помечены ли сообщения как спам. Если значение true, отправитель сообщения добавляется в черный список. Если значение false, отправитель сообщения удаляется из черного списка. |
| messageUriEn | Массив URI сообщений |

---

## MarkAsJunk (5 of 5) {#markasjunk_5}

Метод MarkAsJunk перемещает почтовые сообщения в папку спама и блокирует отправителя сообщения.

**Returns:** Returns the item ID of the message marked as junk mail.

```cpp
MarkAsJunk(bool isJunk, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> messageUriEn)
```

| Параметр | Описание |
| --- | --- |
| isJunk | Указывает, помечены ли сообщения как спам. Если значение true, отправитель сообщения добавляется в черный список. Если значение false, отправитель сообщения удаляется из черного списка. |
| messageUriEn | Перечисление URI сообщений |

