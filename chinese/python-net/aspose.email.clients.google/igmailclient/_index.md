---
title: "IGmailClient"
second_title: "Aspose.Email 用于 Python，通过 .NET API 参考"
description: 
type: docs
weight: 230
url: /zh/python-net/aspose.email.clients.google/igmailclient/
---

## IGmailClient class

表示 Gmail 客户端的接口

IGmailClient 类型公开以下成员：
## 属性
| 名称 | 描述 |
| :- | :- |
| access_token | 获取或设置 OAuth 2.0 持有者令牌 |
| timeout | 获取或设置操作超时前等待的毫秒数。<br/>            默认值为 100,000 毫秒（100 秒）。 |
| default_email | 获取默认电子邮件地址 |
## 方法
| 名称 | 描述 |
| :- | :- |
| 列出日历() |  |
| list_calendars(min_access_role, show_hidden) |  |
| create_calendar(calendar) |  |
| create_calendar(calendar, use_color_rgb_format) |  |
| update_calendar(calendar) |  |
| update_calendar(calendar, use_color_rgb_format) |  |
| move_appointment(source_calendar_id, destination_calendar_id, appointment_id) |  |
| move_appointment(source_calendar_id, destination_calendar_id, appointment_id, send_notifications) |  |
| get_contact(contact_uri) |  |
| get_contact(contact) |  |
| get_photo(photo) |  |
| get_photo(photo_uri) |  |
| create_contact(contact) |  |
| create_contact(contact, email_address) |  |
| append_message(msg) |  |
| append_message(msg, label_name) |  |
| delete_message(id, move_to_trash) |  |
| delete_message(id) |  |
| fetch_calendar(calendar_id) |  |
| 删除日历(calendar_id) |  |
| 清除日历(calendar_id) |  |
| 列出约会(calendar_id) |  |
| 列出约会实例(calendar_id, appointment_id) |  |
| 创建约会(calendar_id, appointment) |  |
| 导入约会(calendar_id, appointment) |  |
| 获取约会(calendar_id, appointment_id) |  |
| 更新约会(calendar_id, appointment) |  |
| 删除约会(calendar_id, appointment_id) |  |
| 创建访问规则(calendar_id, role) |  |
| 更新访问规则(calendar_id, role) |  |
| 获取访问规则(calendar_id, role_id) |  |
| 删除访问规则(calendar_id, role_id) |  |
| 列出访问规则(calendar_id) |  |
| 获取设置(setting) |  |
| 获取空闲忙碌信息(query) |  |
| 获取颜色() |  |
| 获取所有组() |  |
| 获取组内联系人(group_id) |  |
| 获取所有联系人() |  |
| 更新联系人(contact) |  |
| 删除联系人(contact_uri) |  |
| 删除联系人照片(contact_photo) |  |
| 更新联系人照片(contact_photo) |  |
| 创建联系人照片(contact, image_data) |  |
| list_messages() |  |
| 获取邮件(id) |  |
| 发送消息(msg) |  |
| list_filters() |  |
| create_filter(filter) |  |
| delete_filter(id) |  |
| get_filter(id) |  |
| refresh_token() |  |

### 另请参阅

* namespace [aspose.email.clients.google](/email/python-net/aspose.email.clients.google/)
* assembly [Aspose.Email](/email/python-net/)

