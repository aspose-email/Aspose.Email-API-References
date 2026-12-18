---
title: "Aspose::Email::Clients::Imap::ImapClient::BeginClientCapabilities 方法"
linktitle: "BeginClientCapabilities"
articleTitle: "BeginClientCapabilities"
second_title: "Aspose.Email for C++"
description: "异步通知服务器客户端支持的扩展。"
type: docs
weight: 100
url: /zh/cpp/aspose.email.clients.imap/imapclient/beginclientcapabilities/
---

## BeginClientCapabilities (1 of 6) {#beginclientcapabilities_1}

异步通知服务器客户端支持的扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。更多信息请参见 https://tools.ietf.org/html/rfc5161

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginClientCapabilities(const System::ArrayPtr< System::String > & capabilityNames)
```

| 参数 | 描述 |
| --- | --- |
| capabilityNames | 客户端支持的功能数组 |

---

## BeginClientCapabilities (2 of 6) {#beginclientcapabilities_2}

异步通知服务器客户端支持的扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。更多信息请参见 https://tools.ietf.org/html/rfc5161

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginClientCapabilities(System::ArrayPtr< System::String > capabilityNames, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| capabilityNames | 客户端支持的功能数组 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginClientCapabilities (3 of 6) {#beginclientcapabilities_3}

异步通知服务器客户端支持的扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。更多信息请参见 https://tools.ietf.org/html/rfc5161

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginClientCapabilities(System::ArrayPtr< System::String > capabilityNames, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| capabilityNames | 客户端支持的功能数组 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

---

## BeginClientCapabilities (4 of 6) {#beginclientcapabilities_4}

异步通知服务器客户端支持的扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。更多信息请参见 https://tools.ietf.org/html/rfc5161

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginClientCapabilities(System::SharedPtr < IConnection > connection, const System::ArrayPtr< System::String > & capabilityNames)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| capabilityNames | 客户端支持的功能数组 |

---

## BeginClientCapabilities (5 of 6) {#beginclientcapabilities_5}

异步通知服务器客户端支持的扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。更多信息请参见 https://tools.ietf.org/html/rfc5161

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginClientCapabilities(System::SharedPtr < IConnection > connection, System::ArrayPtr< System::String > capabilityNames, System::AsyncCallback callback)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| capabilityNames | 客户端支持的功能数组 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |

---

## BeginClientCapabilities (6 of 6) {#beginclientcapabilities_6}

异步通知服务器客户端支持的扩展。请注意，此操作仅在服务器支持 RFC5161 时有效。更多信息请参见 https://tools.ietf.org/html/rfc5161

**Returns:** System::IAsyncResult that represents the status of an asynchronous operation.

```cpp
BeginClientCapabilities(System::SharedPtr < IConnection > connection, System::ArrayPtr< System::String > capabilityNames, System::AsyncCallback callback, System::SharedPtr < System::Object > state)
```

| 参数 | 描述 |
| --- | --- |
| 连接 | 连接到服务器 |
| capabilityNames | 客户端支持的功能数组 |
| 回调 | 引用在相应的异步操作完成时要调用的方法。 |
| 状态 | 状态。 |

