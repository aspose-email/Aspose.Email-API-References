---
title: "Aspose::Email::Clients::Pop3::Pop3Client::ListMessages 方法"
linktitle: "ListMessages"
articleTitle: "ListMessages"
second_title: "Aspose.Email for C++"
description: "列出消息。"
type: docs
weight: 530
url: /zh/cpp/aspose.email.clients.pop3/pop3client/listmessages/
---

## ListMessages (1 of 14) {#listmessages_1}

列出消息。获取每条消息的信息

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages()
```

---

## ListMessages (2 of 14) {#listmessages_2}

列出消息。获取每条消息的信息

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(bool closeTransaction)
```

| 参数 | 描述 |
| --- | --- |
| closeTransaction | 指示在检索列表之前是否必须关闭当前事务。 |

---

## ListMessages (3 of 14) {#listmessages_3}

列出消息。

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(Pop3ListFields fields)
```

| 参数 | 描述 |
| --- | --- |
| fields | 我们想获取的字段 |

---

## ListMessages (4 of 14) {#listmessages_4}

列出消息。

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(Pop3ListFields fields, bool closeTransaction, System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| fields | 我们想获取的字段 |
| closeTransaction | 指示在检索列表之前是否必须关闭当前事务。 |
| 查询 | MailQuery 对象。 |

---

## ListMessages (5 of 14) {#listmessages_5}

列出消息。获取每条消息的信息

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(System::SharedPtr < IConnection > connection)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |

---

## ListMessages (6 of 14) {#listmessages_6}

列出消息。获取每条消息的信息

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(System::SharedPtr < IConnection > connection, bool closeTransaction)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| closeTransaction | 指示在检索列表之前是否必须关闭当前事务。 |

---

## ListMessages (7 of 14) {#listmessages_7}

列出消息。

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(System::SharedPtr < IConnection > connection, Pop3ListFields fields)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| fields | 我们想获取的字段 |

---

## ListMessages (8 of 14) {#listmessages_8}

列出消息。

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(System::SharedPtr < IConnection > connection, Pop3ListFields fields, bool closeTransaction, System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| fields | 我们想获取的字段 |
| closeTransaction | 指示在检索列表之前是否必须关闭当前事务。 |
| 查询 | MailQuery 对象。 |

---

## ListMessages (9 of 14) {#listmessages_9}

列出消息。获取每条消息的信息

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| sequenceNumberLst | 用于从服务器检索 Pop3MessageInfo 的 sequenceNumber 列表。 |

---

## ListMessages (10 of 14) {#listmessages_10}

列出消息。获取每条消息的信息

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| uniqueIdLst | 用于从服务器检索 Pop3MessageInfo 的 UniqueId 列表。 |

---

## ListMessages (11 of 14) {#listmessages_11}

列出消息。

**Returns:** Collection of Pop3MessageInfo objects.

```cpp
ListMessages(System::SharedPtr < IConnection > connection, System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| 查询 | MailQuery 对象。 |

---

## ListMessages (12 of 14) {#listmessages_12}

列出消息。获取每条消息的信息

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< int32_t >> sequenceNumberLst)
```

| 参数 | 描述 |
| --- | --- |
| sequenceNumberLst | 用于从服务器检索 Pop3MessageInfo 的 sequenceNumber 列表。 |

---

## ListMessages (13 of 14) {#listmessages_13}

列出消息。获取每条消息的信息

**Returns:** Pop3MessageInfoCollection

```cpp
ListMessages(System::SharedPtr < System::Collections::Generic::IEnumerable< System::String >> uniqueIdLst)
```

| 参数 | 描述 |
| --- | --- |
| uniqueIdLst | 用于从服务器检索 Pop3MessageInfo 的 UniqueId 列表。 |

---

## ListMessages (14 of 14) {#listmessages_14}

列出消息。

**Returns:** Collection of Pop3MessageInfo objects.

```cpp
ListMessages(System::SharedPtr < Tools::Search::MailQuery > query)
```

| 参数 | 描述 |
| --- | --- |
| 查询 | MailQuery 对象。 |

