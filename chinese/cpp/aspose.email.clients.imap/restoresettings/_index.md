---
title: "Aspose::Email::Clients::Imap::RestoreSettings 类"
linktitle: "RestoreSettings"
articleTitle: "RestoreSettings"
second_title: "Aspose.Email for C++"
description: "ImapClient.Restore 方法的设置"
type: docs
weight: 10
url: /zh/cpp/aspose.email.clients.imap/restoresettings/
---

## RestoreSettings class

ImapClient.Restore 方法的设置

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [RestoreSettings](./restoresettings/) |  |

## 方法

| 名称 | 描述 |
| --- | --- |
| [BeforeItemCallbackExecutor](./beforeitemcallbackexecutor/) |  |
| [get_BeforeItemCallback](./get_beforeitemcallback/) | 当下一个项目（消息或文件夹）被处理时调用的回调。 |
| [get_Connection](./get_connection/) | 连接到服务器。 |
| [get_Folders](./get_folders/) | 要恢复的文件夹。 |
| [get_NumberOfAttemptsToRrepeat](./get_numberofattemptstorrepeat/) | 获取定义重复失败操作次数的值。如果备份操作中的某些 IMAP 命令返回失败结果，IMAP 客户端会根据定义的次数再次尝试执行该操作。例如，如果 FETCH 操作返回错误 AE_1_1_0243 FETCH 219 (BODY) AE_1_1_0243 NO[UNAVAILABLE] FETCH 服务暂时不可用，客户端会再次尝试执行它。 |
| [get_Options](./get_options/) | 恢复选项。 |
| [get_Recursive](./get_recursive/) | 指示应同时恢复嵌套文件夹 |
| [get_RemoveNonexistentFolders](./get_removenonexistentfolders/) | 指示应删除在个人存储中没有对应文件夹的邮件文件夹 |
| [get_RemoveNonexistentItems](./get_removenonexistentitems/) | 指示应删除在个人存储中没有对应项目的邮件项目 |
| [get_RestoreConnection](./get_restoreconnection/) | 获取定义在服务器强制关闭连接时是否需要恢复连接的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| [get_TimeoutBetweenAttempts](./get_timeoutbetweenattempts/) | 获取定义再次尝试执行操作之间超时时间（毫秒）的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| [set_BeforeItemCallback](./set_beforeitemcallback/) | 当下一个项目（消息或文件夹）被处理时调用的回调。 |
| [set_Connection](./set_connection/) | 连接到服务器。 |
| [set_Folders](./set_folders/) | 要恢复的文件夹。 |
| [set_NumberOfAttemptsToRrepeat](./set_numberofattemptstorrepeat/) | 设置定义重复失败操作次数的值。如果备份操作中的某些 IMAP 命令返回失败结果，IMAP 客户端会根据定义的次数再次尝试执行该操作。例如，如果 FETCH 操作返回错误 AE_1_1_0243 FETCH 219 (BODY) AE_1_1_0243 NO[UNAVAILABLE] FETCH 服务暂时不可用，客户端会再次尝试执行它。 |
| [set_Options](./set_options/) | 恢复选项。 |
| [set_Recursive](./set_recursive/) | 指示应同时恢复嵌套文件夹 |
| [set_RemoveNonexistentFolders](./set_removenonexistentfolders/) | 指示应删除在个人存储中没有对应文件夹的邮件文件夹 |
| [set_RemoveNonexistentItems](./set_removenonexistentitems/) | 指示应删除在个人存储中没有对应项目的邮件项目 |
| [set_RestoreConnection](./set_restoreconnection/) | 设置定义在服务器强制关闭连接时是否需要恢复连接的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| [set_TimeoutBetweenAttempts](./set_timeoutbetweenattempts/) | 设置定义再次尝试执行操作之间超时时间（毫秒）的值。此选项必须与 NumberOfAttemptsToRrepeat 选项一起使用。 |
| [to_RestoreSettings](./to_restoresettings/) | 将可枚举选项转换为类 |

