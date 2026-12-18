---
title: "Aspose::Email::Clients::Imap::ImapClient::CommitDeletes 方法"
linktitle: "CommitDeletes"
articleTitle: "CommitDeletes"
second_title: "Aspose.Email for C++"
description: "提交删除"
type: docs
weight: 540
url: /zh/cpp/aspose.email.clients.imap/imapclient/commitdeletes/
---

## CommitDeletes (1 of 10) {#commitdeletes_1}

提交删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes()
```

---

## CommitDeletes (2 of 10) {#commitdeletes_2}

提交删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes(int32_t sleep)
```

| 参数 | 描述 |
| --- | --- |
| 睡眠 | 等待时间以毫秒完成操作 |

---

## CommitDeletes (3 of 10) {#commitdeletes_3}

提交删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes(System::SharedPtr < IConnection > connection)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |

---

## CommitDeletes (4 of 10) {#commitdeletes_4}

提交删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes(System::SharedPtr < IConnection > connection, int32_t sleep)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 睡眠 | 等待时间以毫秒完成操作 |

---

## CommitDeletes (5 of 10) {#commitdeletes_5}

提交删除操作。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uidSet | 消息唯一标识符的集合 |

---

## CommitDeletes (6 of 10) {#commitdeletes_6}

提交删除操作。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes(System::SharedPtr < IConnection > connection, System::String startUid, System::String endUid)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |

---

## CommitDeletes (7 of 10) {#commitdeletes_7}

提交删除

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的 uid |

---

## CommitDeletes (8 of 10) {#commitdeletes_8}

提交删除操作。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uidSet)
```

| 参数 | 描述 |
| --- | --- |
| uidSet | 消息唯一标识符的集合 |

---

## CommitDeletes (9 of 10) {#commitdeletes_9}

提交删除操作。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes(System::String startUid, System::String endUid)
```

| 参数 | 描述 |
| --- | --- |
| startUid | 消息列表的起始 UID |
| endUid | 消息列表的结束 UID |

---

## CommitDeletes (10 of 10) {#commitdeletes_10}

提交删除操作。此方法仅在服务器支持 UIDPLUS 扩展时有效。请阅读更多 https://tools.ietf.org/html/rfc4315

**Returns:** void Aspose::Email::Clients::Imap::

```cpp
CommitDeletes(System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的 uid |

