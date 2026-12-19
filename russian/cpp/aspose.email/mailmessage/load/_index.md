---
title: "Aspose::Email::MailMessage::Load метод"
linktitle: "Load"
articleTitle: "Load"
second_title: "Aspose.Email for C++"
description: "Загрузить сообщение из потока"
type: docs
weight: 690
url: /ru/cpp/aspose.email/mailmessage/load/
---

## Load (1 of 4) {#load_1}

Загрузить сообщение из потока

**Returns:** E-mail message

```cpp
Load(System::SharedPtr < System::IO::Stream > stream)
```

| Параметр | Описание |
| --- | --- |
| поток | Поток, представляющий сообщение в формате eml или msg |

---

## Load (2 of 4) {#load_2}

Загрузить сообщение из потока с дополнительными параметрами.

**Returns:** Mail message MailMessage .

```cpp
Load(System::SharedPtr < System::IO::Stream > stream, System::SharedPtr < LoadOptions > options)
```

| Параметр | Описание |
| --- | --- |
| поток | Исходный поток System::IO::Stream . |
| options | Дополнительные параметры LoadOptions . |

---

## Load (3 of 4) {#load_3}

Загрузить сообщение из файла

**Returns:** E-mail message

```cpp
Load(System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| fileName | Имя файла сообщения. Файл сообщения должен быть в формате eml или msg. |

---

## Load (4 of 4) {#load_4}

Загрузить сообщение из файла с дополнительными параметрами.

**Returns:** Mail message MailMessage .

```cpp
Load(System::String fileName, System::SharedPtr < LoadOptions > options)
```

| Параметр | Описание |
| --- | --- |
| fileName | Путь к исходному файлу System::String . |
| options | Дополнительные параметры LoadOptions . |

