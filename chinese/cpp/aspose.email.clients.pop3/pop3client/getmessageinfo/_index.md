---
title: "Aspose::Email::Clients::Pop3::Pop3Client::GetMessageInfo 方法"
linktitle: "GetMessageInfo"
articleTitle: "GetMessageInfo"
second_title: "Aspose.Email for C++"
description: "获取该消息的信息"
type: docs
weight: 500
url: /zh/cpp/aspose.email.clients.pop3/pop3client/getmessageinfo/
---

## GetMessageInfo (1 of 8) {#getmessageinfo_1}

获取该消息的信息

**Returns:** Pop3MessageInfo

```cpp
GetMessageInfo(int32_t sequenceNumber)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |

---

## GetMessageInfo (2 of 8) {#getmessageinfo_2}

获取该消息的信息

**Returns:** Pop3MessageInfo

```cpp
GetMessageInfo(int32_t sequenceNumber, Pop3ListFields fields)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumber | 消息的序列号 |
| fields | 我们想获取的字段 |

---

## GetMessageInfo (3 of 8) {#getmessageinfo_3}

获取该消息的信息

**Returns:** Pop3MessageInfo

```cpp
GetMessageInfo(System::SharedPtr < IConnection > connection, int32_t sequenceNumber)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |

---

## GetMessageInfo (4 of 8) {#getmessageinfo_4}

获取该消息的信息

**Returns:** Pop3MessageInfo

```cpp
GetMessageInfo(System::SharedPtr < IConnection > connection, int32_t sequenceNumber, Pop3ListFields fields)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumber | 消息的序列号 |
| fields | 我们想获取的字段 |

---

## GetMessageInfo (5 of 8) {#getmessageinfo_5}

获取该消息的信息

**Returns:** Pop3MessageInfo

```cpp
GetMessageInfo(System::SharedPtr < IConnection > connection, System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |

---

## GetMessageInfo (6 of 8) {#getmessageinfo_6}

获取该消息的信息

**Returns:** Pop3MessageInfo

```cpp
GetMessageInfo(System::SharedPtr < IConnection > connection, System::String uniqueId, Pop3ListFields fields)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueId | 消息的唯一标识符 |
| fields | 我们想获取的字段 |

---

## GetMessageInfo (7 of 8) {#getmessageinfo_7}

获取该消息的信息

**Returns:** Pop3MessageInfo

```cpp
GetMessageInfo(System::String uniqueId)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |

---

## GetMessageInfo (8 of 8) {#getmessageinfo_8}

获取该消息的信息

**Returns:** Pop3MessageInfo

```cpp
GetMessageInfo(System::String uniqueId, Pop3ListFields fields)
```

| 参数 | 描述 |
| --- | --- |
| uniqueId | 消息的唯一标识符 |
| fields | 我们想获取的字段 |

