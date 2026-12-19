---
title: "Aspose::Email::Clients::Pop3::Pop3Client::SaveMessage метод"
linktitle: "SaveMessage"
articleTitle: "SaveMessage"
second_title: "Aspose.Email for C++"
description: "Получает и сохраняет сообщение как поток"
type: docs
weight: 560
url: /ru/cpp/aspose.email.clients.pop3/pop3client/savemessage/
---

## SaveMessage (1 of 8) {#savemessage_1}

Получает и сохраняет сообщение как поток

**Returns:** void Aspose::Email::Clients::Pop3::

```cpp
SaveMessage(int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > outputStream)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| outputStream | Поток, в котором будет сохранено сообщение |

---

## SaveMessage (2 of 8) {#savemessage_2}

Извлекает и сохраняет сообщение в файл

**Returns:** void Aspose::Email::Clients::Pop3::

```cpp
SaveMessage(int32_t sequenceNumber, System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| sequenceNumber | Последовательный номер сообщения |
| fileName | Имя файла для сообщения |

---

## SaveMessage (3 of 8) {#savemessage_3}

Получает и сохраняет сообщение как поток

**Returns:** void Aspose::Email::Clients::Pop3::

```cpp
SaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::SharedPtr < System::IO::Stream > outputStream)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| outputStream | Поток, в котором будет сохранено сообщение |

---

## SaveMessage (4 of 8) {#savemessage_4}

Извлекает и сохраняет сообщение в файл

**Returns:** void Aspose::Email::Clients::Pop3::

```cpp
SaveMessage(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| sequenceNumber | Последовательный номер сообщения |
| fileName | Имя файла для сообщения |

---

## SaveMessage (5 of 8) {#savemessage_5}

Получает и сохраняет сообщение как поток

**Returns:** void Aspose::Email::Clients::Pop3::

```cpp
SaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::SharedPtr < System::IO::Stream > outputStream)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| outputStream | Поток, в котором будет сохранено сообщение |

---

## SaveMessage (6 of 8) {#savemessage_6}

Извлекает и сохраняет сообщение в файл

**Returns:** void Aspose::Email::Clients::Pop3::

```cpp
SaveMessage(System::SharedPtr < IConnection > connection, System::String uniqueId, System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| соединение | Подключение к серверу |
| uniqueId | Уникальный идентификатор сообщения |
| fileName | Имя файла для сообщения |

---

## SaveMessage (7 of 8) {#savemessage_7}

Получает и сохраняет сообщение как поток

**Returns:** void Aspose::Email::Clients::Pop3::

```cpp
SaveMessage(System::String uniqueId, System::SharedPtr < System::IO::Stream > outputStream)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| outputStream | Поток, в котором будет сохранено сообщение |

---

## SaveMessage (8 of 8) {#savemessage_8}

Извлекает и сохраняет сообщение в файл

**Returns:** void Aspose::Email::Clients::Pop3::

```cpp
SaveMessage(System::String uniqueId, System::String fileName)
```

| Параметр | Описание |
| --- | --- |
| uniqueId | Уникальный идентификатор сообщения |
| fileName | Имя файла для сообщения |

