---
title: "Aspose::Email::Storage::Pst::PersonalStorage::FromStream метод"
linktitle: "FromStream"
articleTitle: "FromStream"
second_title: "Aspose.Email for C++"
description: "Загрузить PST из потока."
type: docs
weight: 200
url: /ru/cpp/aspose.email.storage.pst/personalstorage/fromstream/
---

## FromStream (1 of 3) {#fromstream_1}

Загрузить PST из потока.

**Returns:** A PersonalStorage object that represents the current PST.

```cpp
FromStream(System::SharedPtr < System::IO::Stream > stream)
```

| Параметр | Описание |
| --- | --- |
| поток | Объект System.IO.Stream. |

---

## FromStream (2 of 3) {#fromstream_2}

Загрузить PST из потока.

**Returns:** A PersonalStorage object that represents the current PST.

```cpp
FromStream(System::SharedPtr < System::IO::Stream > stream, bool writable)
```

| Параметр | Описание |
| --- | --- |
| поток | Объект System.IO.Stream. |
| записываемый | если установить в true, то PST будет поддерживать запись, иначе он откроется в режиме только для чтения. |

---

## FromStream (3 of 3) {#fromstream_3}

Загрузить PST из потока.

**Returns:** A PersonalStorage object that represents the current PST.

```cpp
FromStream(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < PersonalStorageLoadOptions > loadOptions)
```

| Параметр | Описание |
| --- | --- |
| поток | Объект System.IO.Stream. |
| loadOptions | Параметры загрузки. |

