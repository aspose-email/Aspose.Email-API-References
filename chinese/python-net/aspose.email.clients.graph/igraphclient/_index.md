---
title: "IGraphClient"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 110
url: /zh/python-net/aspose.email.clients.graph/igraphclient/
---

## IGraphClient class

表示 Exchange REST 客户端的接口。

IGraphClient 类型公开以下成员：
## 属性
| 名称 | 描述 |
| :- | :- |
| multiple_services_token_provider | 获取或设置一个用于检索 OAuth 访问令牌的对象。 |
| token_provider | 获取或设置一个用于检索 OAuth 访问令牌的对象。 |
| timeout | 获取或设置操作超时前等待的毫秒数。<br/>            默认值为 100,000 毫秒（100 秒）。 |
| tenant_id | 获取或设置租户标识符 |
| resource_id | 获取或设置资源 ID。<br/>            例如，对于用户，它可能是用户主体名称（UPN）或用户 ID。 |
| end_point | 获取或设置 Microsoft Graph REST API 端点。<br/>            如果未指定，默认值为 "https://graph.microsoft.com"。 |
| resource | 获取或设置资源类型。 |
## 方法
| 名称 | 描述 |
| :- | :- |
| 列出文件夹() |  |
| 列出文件夹(id) |  |
| 创建文件夹(folder_name) |  |
| 创建文件夹(parent_folder_id, folder_name) |  |
| 列出消息(id) |  |
| 列出消息(id, page, query) |  |
| 更新日历项(mapi_calendar) |  |
| 更新日历项(mapi_calendar, update_settings) |  |
| 创建消息(folder_id, message) |  |
| 创建消息(folder_id, message) |  |
| 更新消息(message) |  |
| 更新消息(message, update_settings) |  |
| 更新消息(message) |  |
| 更新消息(message, update_settings) |  |
| 发送(item_id) |  |
| send(message) |  |
| 发送(message, save_to_sent_items) |  |
| send(message) |  |
| 创建或更新覆盖(sender, classify_as) |  |
| 创建或更新覆盖(classification_override) |  |
| 更新任务(task) |  |
| 更新任务(task, update_settings) |  |
| 删除(id) |  |
| 获取文件夹(id) |  |
| 更新文件夹(folder_info) |  |
| 复制文件夹(new_parent_id, item_id) |  |
| 移动文件夹(new_parent_id, item_id) |  |
| 列出联系人(id) |  |
| 列出日历项(id) |  |
| 获取日历项(id) |  |
| 创建日历项(cal_id, mapi_calendar) |  |
| 获取联系人(id) |  |
| 创建附件(parent_id, attachment) |  |
| 获取附件(id) |  |
| 删除附件(id) |  |
| 列出附件(id) |  |
| 获取邮件(id) |  |
| 创建联系人(folder_id, contact) |  |
| 更新联系人(contact) |  |
| 以 MIME 发送(message) |  |
| 复制邮件(new_parent_id, item_id) |  |
| 移动邮件(new_parent_id, item_id) |  |
| 标记已读(item_id) |  |
| 列出类别() |  |
| 创建类别(display_name, preset) |  |
| 更新类别(category) |  |
| 获取类别(item_id) |  |
| 更新覆盖(classification_override) |  |
| 列出覆盖() |  |
| 获取笔记本(item_id) |  |
| 创建笔记本(notebook) |  |
| 列出笔记本() |  |
| 复制笔记本(item_id, group_id, rename_as) |  |
| 获取 OneNote 操作状态(operation_id) |  |
| 列出日历() |  |
| list_task_lists() |  |
| get_task_list(id) |  |
| create_task_list(task_list) |  |
| update_task_list(task_list) |  |
| delete_task_list(id) |  |
| list_tasks(id) |  |
| fetch_task(id) |  |
| create_task(task, task_list_uri) |  |

### 另请参阅

* namespace [aspose.email.clients.graph](/email/python-net/aspose.email.clients.graph/)
* assembly [Aspose.Email](/email/python-net/)

