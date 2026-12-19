---
title: "Aspose::Email::Clients::Imap::BackupSettings::BackupSettings конструктор"
linktitle: "BackupSettings"
articleTitle: "BackupSettings"
second_title: "Aspose.Email for C++"
description: "Инициализирует новый экземпляр класса BackupSettings"
type: docs
weight: 10
url: /ru/cpp/aspose.email.clients.imap/backupsettings/backupsettings/
---

## BackupSettings (1 of 3) {#backupsettings_1}

Инициализирует новый экземпляр класса BackupSettings

**Returns:** Aspose::Email::Clients::Imap::

```cpp
BackupSettings()
```

---

## BackupSettings (2 of 3) {#backupsettings_2}

Инициализирует новый экземпляр класса BackupSettings

**Returns:** Aspose::Email::Clients::Imap::

```cpp
BackupSettings(Storage::Pst::BackupOptions options)
```

| Параметр | Описание |
| --- | --- |
| options | перечисляет параметры резервного копирования |

---

## BackupSettings (3 of 3) {#backupsettings_3}

Инициализирует новый экземпляр класса BackupSettings

**Returns:** Aspose::Email::Clients::Imap::

```cpp
BackupSettings(bool executeRecursively, bool restoreConnection, int32_t numberOfAttempts, int32_t timeoutBetweenAttempts)
```

| Параметр | Описание |
| --- | --- |
| executeRecursively | определяет, следует ли выполнять резервное копирование рекурсивно |
| restoreConnection | определяет, нужно ли восстанавливать соединение в случае, если сервер принудительно закрывает соединение |
| numberOfAttempts | определяет количество попыток повторить неудавшуюся операцию |
| timeoutBetweenAttempts | определяет тайм-аут (в миллисекундах) между попытками повторного выполнения операции |

