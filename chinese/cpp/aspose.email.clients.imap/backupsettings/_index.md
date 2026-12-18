---
title: "Aspose::Email::Clients::Imap::BackupSettings 类"
linktitle: "BackupSettings"
articleTitle: "BackupSettings"
second_title: "Aspose.Email for C++"
description: "类包含备份操作的选项"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.imap/backupsettings/
---

## BackupSettings class

类包含备份操作的选项

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [BackupSettings (3 overloads)](./backupsettings/) | 初始化 BackupSettings 类的新实例 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [get_Default](./get_default/) | 获取默认设置的 BackupSettings 类 |
| [get_ExecuteRecursively](./get_executerecursively/) | 获取定义是否递归执行备份的值 |
| [get_NumberOfAttemptsToRrepeat](./get_numberofattemptstorrepeat/) | 获取定义重复失败操作次数的值。如果备份操作中的某些 IMAP 命令返回失败结果，IMAP 客户端会根据定义的次数再次尝试执行该操作。例如，如果 FETCH 操作返回错误 AE_1_1_0243 FETCH 219 (BODY) AE_1_1_0243 NO[UNAVAILABLE] FETCH 服务暂时不可用，客户端会再次尝试执行它。 |
| [get_RestoreConnection](./get_restoreconnection/) | 获取定义在服务器强制关闭连接时是否需要恢复连接的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| [get_TimeoutBetweenAttempts](./get_timeoutbetweenattempts/) | 获取定义再次尝试执行操作之间超时时间（毫秒）的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| [set_ExecuteRecursively](./set_executerecursively/) | 设置定义是否递归执行备份的值 |
| [set_NumberOfAttemptsToRrepeat](./set_numberofattemptstorrepeat/) | 设置定义重复失败操作次数的值。如果备份操作中的某些 IMAP 命令返回失败结果，IMAP 客户端会根据定义的次数再次尝试执行该操作。例如，如果 FETCH 操作返回错误 AE_1_1_0243 FETCH 219 (BODY) AE_1_1_0243 NO[UNAVAILABLE] FETCH 服务暂时不可用，客户端会再次尝试执行它。 |
| [set_RestoreConnection](./set_restoreconnection/) | 设置定义在服务器强制关闭连接时是否需要恢复连接的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| [set_TimeoutBetweenAttempts](./set_timeoutbetweenattempts/) | 设置定义再次尝试执行操作之间超时时间（毫秒）的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| [to_BackupSettings](./to_backupsettings/) | 将可枚举选项转换为类 |

