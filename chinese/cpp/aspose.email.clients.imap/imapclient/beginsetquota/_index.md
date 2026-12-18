---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginSetQuota 方法"
linktitle: "BeginSetQuota"
articleTitle: "BeginSetQuota"
second_title: "Aspose.Email for C++"
description: "开始设置配额信息"
type: docs
weight: 450
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginsetquota/
---

## BeginSetQuota (1 of 6) {#beginsetquota_1}

开始设置配额信息

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSetQuota(System::SharedPtr < IConnection > connection, System::String quotaRootName, System::String resourceName, int32_t resourceLimit)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| quotaRootName | 配额根名称 |
| resourceName | 资源 名称 |
| resourceLimit | 资源限制 |

---

## BeginSetQuota (2 of 6) {#beginsetquota_2}

开始设置配额信息

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSetQuota(System::SharedPtr < IConnection > connection, System::String quotaRootName, System::String resourceName, int32_t resourceLimit, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| quotaRootName | 配额根名称 |
| resourceName | 资源 名称 |
| resourceLimit | 资源限制 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSetQuota (3 of 6) {#beginsetquota_3}

开始设置配额信息

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSetQuota(System::SharedPtr < IConnection > connection, System::String quotaRootName, System::String resourceName, int32_t resourceLimit, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| quotaRootName | 配额根名称 |
| resourceName | 资源 名称 |
| resourceLimit | 资源限制 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginSetQuota (4 of 6) {#beginsetquota_4}

开始设置配额信息

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSetQuota(System::String quotaRootName, System::String resourceName, int32_t resourceLimit)
```

| 参数 | 描述 |
| --- | --- |
| quotaRootName | 配额根名称 |
| resourceName | 资源 名称 |
| resourceLimit | 资源限制 |

---

## BeginSetQuota (5 of 6) {#beginsetquota_5}

开始设置配额信息

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSetQuota(System::String quotaRootName, System::String resourceName, int32_t resourceLimit, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| quotaRootName | 配额根名称 |
| resourceName | 资源 名称 |
| resourceLimit | 资源限制 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginSetQuota (6 of 6) {#beginsetquota_6}

开始设置配额信息

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginSetQuota(System::String quotaRootName, System::String resourceName, int32_t resourceLimit, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| quotaRootName | 配额根名称 |
| resourceLimit | 资源限制。 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |
| resourceName | 资源名称。 |

