---
title: "Aspose::Email::Clients::Imap::BackupSettings::BackupSettings 构造函数"
linktitle: "BackupSettings"
articleTitle: "BackupSettings"
second_title: "Aspose.Email for C++"
description: "初始化 BackupSettings 类的新实例"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.imap/backupsettings/backupsettings/
---

## BackupSettings (1 of 3) {#backupsettings_1}

初始化 BackupSettings 类的新实例

**Returns:** Aspose::Email::Clients::Imap::

```cpp
BackupSettings()
```

---

## BackupSettings (2 of 3) {#backupsettings_2}

初始化 BackupSettings 类的新实例

**Returns:** Aspose::Email::Clients::Imap::

```cpp
BackupSettings(Storage::Pst::BackupOptions options)
```

| 参数 | 描述 |
| --- | --- |
| 选项 | 枚举备份选项 |

---

## BackupSettings (3 of 3) {#backupsettings_3}

初始化 BackupSettings 类的新实例

**Returns:** Aspose::Email::Clients::Imap::

```cpp
BackupSettings(bool executeRecursively, bool restoreConnection, int32_t numberOfAttempts, int32_t timeoutBetweenAttempts)
```

| 参数 | 描述 |
| --- | --- |
| executeRecursively | 定义是否应递归执行备份 |
| restoreConnection | 定义在服务器强制关闭连接的情况下是否需要恢复连接 |
| numberOfAttempts | 定义重复失败操作的尝试次数 |
| timeoutBetweenAttempts | 定义再次执行操作之间的超时时间（毫秒） |

