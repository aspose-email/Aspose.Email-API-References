---
title: "SmtpStatusCode"
second_title: "Aspose.Email for Java API 参考"
description: "SMTP 状态码"
type: docs
weight: 680
url: /zh/java/com.aspose.email/smtpstatuscode/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class SmtpStatusCode extends System.Enum
```

SMTP 状态码
## 字段

| 字段 | 描述 |
| --- | --- |
| [AuthenticationMechanismIsToWeak](#AuthenticationMechanismIsToWeak) | 身份验证机制太弱 |
| [AuthenticationRequired](#AuthenticationRequired) | SMTP 服务器需要安全连接，或者客户端未通过身份验证。 |
| [AuthenticationSucceeded](#AuthenticationSucceeded) | 身份验证成功 |
| [Base64Response](#Base64Response) | 包含 [BASE64] 编码字符串的文本部分 |
| [CannotVerifyUserWillAttemptDelivery](#CannotVerifyUserWillAttemptDelivery) | 收件人无法进行 VRFY 验证，但服务器接受该邮件并尝试投递。 |
| [ClientNotPermitted](#ClientNotPermitted) | 客户端没有权限。 |
| [CommandNotImplemented](#CommandNotImplemented) | 此命令未实现。 |
| [CommandNotPermitted](#CommandNotPermitted) | \\u0421ommand 在邮件事务期间不允许 |
| [CommandUnrecognized](#CommandUnrecognized) | The server could not recognize the command due to a syntax error. |
| [CredentialsInvalid](#CredentialsInvalid) | Authentication credentials invalid |
| [EncryptionRequiredRequestedMechanism](#EncryptionRequiredRequestedMechanism) | Encryption required for requested authentication mechanism |
| [EnumSeparatorCharArray](#EnumSeparatorCharArray) |  |
| [ExceededStorageAllocation](#ExceededStorageAllocation) | \"Requested mail actions aborted \\u2013 Exceeded storage allocation\": 简而言之，收件人的邮箱已超出其限制。 |
| [GeneralFailure](#GeneralFailure) | General failure |
| [HelpMessage](#HelpMessage) | A help message for a human reader will follow. |
| [InsufficientStorage](#InsufficientStorage) | The command has been aborted because the server has insufficient system storage. |
| [LocalErrorInProcessing](#LocalErrorInProcessing) | The command has been aborted due to a server error. |
| [MailboxBusy](#MailboxBusy) | The requested command failed because the user\\u2019s mailbox was unavailable (such as being full). |
| [MailboxNameNotAllowed](#MailboxNameNotAllowed) | \"请求的操作未执行 \\u2013 邮箱名称无效\"。 |
| [MailboxUnavailable](#MailboxUnavailable) | It usually defines a non-existent email address on the remote side. |
| [NotDefined](#NotDefined) | 未定义 |
| [Ok](#Ok) | 请求的操作已执行并完成。 |
| [PasswordTransitionNeeded](#PasswordTransitionNeeded) | A password transition is needed |
| [ServiceClosingTransmissionChannel](#ServiceClosingTransmissionChannel) | Service closing transmission channel |
| [ServiceNotAvailable](#ServiceNotAvailable) | The service is not available and the connection will be closed. |
| [ServiceReady](#ServiceReady) | SMTP Service ready. |
| [StartMailInput](#StartMailInput) | Start message input and end with. |
| [SyntaxError](#SyntaxError) | A syntax error was encountered in command arguments. |
| [SystemStatus](#SystemStatus) | System status, or system help reply. |
| [TransactionFailed](#TransactionFailed) | This means that the transaction has failed. |
| [UnrecognizedAuthenticationType](#UnrecognizedAuthenticationType) | Unrecognized authentication type |
| [UserNotLocalTryAlternatePath](#UserNotLocalTryAlternatePath) | \"用户非本地或地址无效 \\u2013 中继被拒绝\"。 |
| [UserNotLocalWillForward](#UserNotLocalWillForward) | The recipient is not local to the server, but the server will accept and forward the message. |
## 方法

| 方法 | 描述 |
| --- | --- |
| [Clone()](#Clone--) |  |
| [CloneTo(T arg0)](#CloneTo-T-) |  |
| [CloneTo(System.Enum arg0)](#CloneTo-com.aspose.ms.System.Enum-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [format(System.Type arg0, Object arg1, String arg2)](#format-com.aspose.ms.System.Type-java.lang.Object-java.lang.String-) |  |
| [format(Class<?> arg0, long arg1, String arg2)](#format-java.lang.Class----long-java.lang.String-) |  |
| [getClass()](#getClass--) |  |
| [getName(System.Type arg0, Object arg1)](#getName-com.aspose.ms.System.Type-java.lang.Object-) |  |
| [getName(Class<?> arg0, long arg1)](#getName-java.lang.Class----long-) |  |
| [getNames(System.Type arg0)](#getNames-com.aspose.ms.System.Type-) |  |
| [getNames(Class<?> arg0)](#getNames-java.lang.Class----) |  |
| [getUnderlyingType(System.Type arg0)](#getUnderlyingType-com.aspose.ms.System.Type-) |  |
| [getUnderlyingType(Class<?> arg0)](#getUnderlyingType-java.lang.Class----) |  |
| [getValue(Class<?> arg0, String arg1)](#getValue-java.lang.Class----java.lang.String-) |  |
| [getValues(System.Type arg0)](#getValues-com.aspose.ms.System.Type-) |  |
| [get_Caption()](#get-Caption--) |  |
| [get_Value()](#get-Value--) |  |
| [hashCode()](#hashCode--) |  |
| [isDefined(System.Type arg0, Object arg1)](#isDefined-com.aspose.ms.System.Type-java.lang.Object-) |  |
| [isDefined(System.Type arg0, String arg1)](#isDefined-com.aspose.ms.System.Type-java.lang.String-) |  |
| [isDefined(System.Type arg0, long arg1)](#isDefined-com.aspose.ms.System.Type-long-) |  |
| [isDefined(Class<?> arg0, long arg1)](#isDefined-java.lang.Class----long-) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [parse(System.Type arg0, String arg1)](#parse-com.aspose.ms.System.Type-java.lang.String-) |  |
| [parse(System.Type arg0, String arg1, Boolean arg2)](#parse-com.aspose.ms.System.Type-java.lang.String-java.lang.Boolean-) |  |
| [parse(Class<?> arg0, String arg1)](#parse-java.lang.Class----java.lang.String-) |  |
| [parse(Class<?> arg0, String arg1, Boolean arg2)](#parse-java.lang.Class----java.lang.String-java.lang.Boolean-) |  |
| [register(System.Enum.AbstractEnum arg0)](#register-com.aspose.ms.System.Enum.AbstractEnum-) |  |
| [toObject(System.Type arg0, Object arg1)](#toObject-com.aspose.ms.System.Type-java.lang.Object-) |  |
| [toString()](#toString--) |  |
| [toString(Class<?> arg0, long arg1)](#toString-java.lang.Class----long-) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### AuthenticationMechanismIsToWeak {#AuthenticationMechanismIsToWeak}
```
public static final int AuthenticationMechanismIsToWeak
```


身份验证机制太弱

### AuthenticationRequired {#AuthenticationRequired}
```
public static final int AuthenticationRequired
```


The SMTP server requires a secure connection or the client was not authenticated. But sometimes it's about the recipient's server blacklisting yours, or an invalid email address.

### AuthenticationSucceeded {#AuthenticationSucceeded}
```
public static final int AuthenticationSucceeded
```


身份验证成功

### Base64Response {#Base64Response}
```
public static final int Base64Response
```


包含 [BASE64] 编码字符串的文本部分

### CannotVerifyUserWillAttemptDelivery {#CannotVerifyUserWillAttemptDelivery}
```
public static final int CannotVerifyUserWillAttemptDelivery
```


收件人无法进行 VRFY 验证，但服务器接受该邮件并尝试投递。

### ClientNotPermitted {#ClientNotPermitted}
```
public static final int ClientNotPermitted
```


Client does not have permission. TLS not available due to temporary reason. Encryption required for requested authentication mechanism.

### CommandNotImplemented {#CommandNotImplemented}
```
public static final int CommandNotImplemented
```


此命令未实现。

### CommandNotPermitted {#CommandNotPermitted}
```
public static final int CommandNotPermitted
```


\\u0421ommand 在邮件事务期间不允许

### CommandUnrecognized {#CommandUnrecognized}
```
public static final int CommandUnrecognized
```


The server could not recognize the command due to a syntax error.

### CredentialsInvalid {#CredentialsInvalid}
```
public static final int CredentialsInvalid
```


Authentication credentials invalid

### EncryptionRequiredRequestedMechanism {#EncryptionRequiredRequestedMechanism}
```
public static final int EncryptionRequiredRequestedMechanism
```


Encryption required for requested authentication mechanism

### EnumSeparatorCharArray {#EnumSeparatorCharArray}
```
public static final char[] EnumSeparatorCharArray
```


### ExceededStorageAllocation {#ExceededStorageAllocation}
```
public static final int ExceededStorageAllocation
```


\"Requested mail actions aborted \\u2013 Exceeded storage allocation\": 简而言之，收件人的邮箱已超出其限制。

### GeneralFailure {#GeneralFailure}
```
public static final int GeneralFailure
```


General failure

### HelpMessage {#HelpMessage}
```
public static final int HelpMessage
```


帮助信息将随后提供给人类阅读者。SMTP 214 通常作为对 \\u201cHELP\\u201d 命令的响应提供。用户通常会将其显示为关于邮件服务器的信息，并且很可能以指向该邮件服务器上运行的特定 SMTP 软件 FAQ 页面 的链接形式出现。由于此错误的性质以及邮件服务器的响应方式，它通常被称为回复，即 SMTP 回复 214。

### InsufficientStorage {#InsufficientStorage}
```
public static final int InsufficientStorage
```


The command has been aborted because the server has insufficient system storage.

### LocalErrorInProcessing {#LocalErrorInProcessing}
```
public static final int LocalErrorInProcessing
```


该命令因服务器错误而中止。（在他们那边）

### MailboxBusy {#MailboxBusy}
```
public static final int MailboxBusy
```


请求的命令失败，因为用户\\u2019s邮箱不可用（例如已满）。请稍后再试。

### MailboxNameNotAllowed {#MailboxNameNotAllowed}
```
public static final int MailboxNameNotAllowed
```


"Requested action not taken \\u2013 Mailbox name invalid"。也就是说，收件人行中有一个不正确的电子邮件地址。

### MailboxUnavailable {#MailboxUnavailable}
```
public static final int MailboxUnavailable
```


It usually defines a non-existent email address on the remote side.

### NotDefined {#NotDefined}
```
public static final int NotDefined
```


未定义

### Ok {#Ok}
```
public static final int Ok
```


请求的操作已执行并完成。

### PasswordTransitionNeeded {#PasswordTransitionNeeded}
```
public static final int PasswordTransitionNeeded
```


A password transition is needed

### ServiceClosingTransmissionChannel {#ServiceClosingTransmissionChannel}
```
public static final int ServiceClosingTransmissionChannel
```


Service closing transmission channel

### ServiceNotAvailable {#ServiceNotAvailable}
```
public static final int ServiceNotAvailable
```


The service is not available and the connection will be closed.

### ServiceReady {#ServiceReady}
```
public static final int ServiceReady
```


SMTP Service ready.

### StartMailInput {#StartMailInput}
```
public static final int StartMailInput
```


开始消息输入并结束。此指示服务器已准备好接受消息本身。

### SyntaxError {#SyntaxError}
```
public static final int SyntaxError
```


A syntax error was encountered in command arguments.

### SystemStatus {#SystemStatus}
```
public static final int SystemStatus
```


系统状态，或系统帮助回复。SMTP 状态 211 是一条提供邮件服务器状态详细信息的消息。在系统帮助回复的情况下，它是一条向用户请求帮助信息的消息。

### TransactionFailed {#TransactionFailed}
```
public static final int TransactionFailed
```


这意味着事务失败。它是永久性错误，服务器不会再次尝试发送该消息。

### UnrecognizedAuthenticationType {#UnrecognizedAuthenticationType}
```
public static final int UnrecognizedAuthenticationType
```


Unrecognized authentication type

### UserNotLocalTryAlternatePath {#UserNotLocalTryAlternatePath}
```
public static final int UserNotLocalTryAlternatePath
```


"User not local or invalid address \\u2013 Relay denied"。意思是，如果您的地址和收件人的地址都未在服务器本地托管，则中继会被拒绝。

### UserNotLocalWillForward {#UserNotLocalWillForward}
```
public static final int UserNotLocalWillForward
```


The recipient is not local to the server, but the server will accept and forward the message.

### Clone() {#Clone--}
```
public System.Enum Clone()
```




**Returns:**
com.aspose.ms.System.Enum
### CloneTo(T arg0) {#CloneTo-T-}
```
public abstract void CloneTo(T arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | T |  |

### CloneTo(System.Enum arg0) {#CloneTo-com.aspose.ms.System.Enum-}
```
public void CloneTo(System.Enum arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Enum |  |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### format(System.Type arg0, Object arg1, String arg2) {#format-com.aspose.ms.System.Type-java.lang.Object-java.lang.String-}
```
public static String format(System.Type arg0, Object arg1, String arg2)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |
| arg2 | java.lang.String |  |

**Returns:**
java.lang.String
### format(Class<?> arg0, long arg1, String arg2) {#format-java.lang.Class----long-java.lang.String-}
```
public static String format(Class<?> arg0, long arg1, String arg2)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |
| arg2 | java.lang.String |  |

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getName(System.Type arg0, Object arg1) {#getName-com.aspose.ms.System.Type-java.lang.Object-}
```
public static String getName(System.Type arg0, Object arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |

**Returns:**
java.lang.String
### getName(Class<?> arg0, long arg1) {#getName-java.lang.Class----long-}
```
public static String getName(Class<?> arg0, long arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |

**Returns:**
java.lang.String
### getNames(System.Type arg0) {#getNames-com.aspose.ms.System.Type-}
```
public static String[] getNames(System.Type arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |

**Returns:**
java.lang.String[]
### getNames(Class<?> arg0) {#getNames-java.lang.Class----}
```
public static Collection<String> getNames(Class<?> arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |

**Returns:**
java.util.Collection<java.lang.String>
### getUnderlyingType(System.Type arg0) {#getUnderlyingType-com.aspose.ms.System.Type-}
```
public static System.Type getUnderlyingType(System.Type arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |

**Returns:**
com.aspose.ms.System.Type
### getUnderlyingType(Class<?> arg0) {#getUnderlyingType-java.lang.Class----}
```
public static Class<? extends Number> getUnderlyingType(Class<?> arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |

**Returns:**
java.lang.Class<? extends java.lang.Number>
### getValue(Class<?> arg0, String arg1) {#getValue-java.lang.Class----java.lang.String-}
```
public static long getValue(Class<?> arg0, String arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | java.lang.String |  |

**Returns:**
long
### getValues(System.Type arg0) {#getValues-com.aspose.ms.System.Type-}
```
public static System.Array getValues(System.Type arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |

**Returns:**
com.aspose.ms.System.Array
### get_Caption() {#get-Caption--}
```
public String get_Caption()
```




**Returns:**
java.lang.String
### get_Value() {#get-Value--}
```
public long get_Value()
```




**Returns:**
long
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isDefined(System.Type arg0, Object arg1) {#isDefined-com.aspose.ms.System.Type-java.lang.Object-}
```
public static boolean isDefined(System.Type arg0, Object arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |

**Returns:**
boolean
### isDefined(System.Type arg0, String arg1) {#isDefined-com.aspose.ms.System.Type-java.lang.String-}
```
public static boolean isDefined(System.Type arg0, String arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.String |  |

**Returns:**
boolean
### isDefined(System.Type arg0, long arg1) {#isDefined-com.aspose.ms.System.Type-long-}
```
public static boolean isDefined(System.Type arg0, long arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | long |  |

**Returns:**
boolean
### isDefined(Class<?> arg0, long arg1) {#isDefined-java.lang.Class----long-}
```
public static boolean isDefined(Class<?> arg0, long arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |

**Returns:**
boolean
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### parse(System.Type arg0, String arg1) {#parse-com.aspose.ms.System.Type-java.lang.String-}
```
public static long parse(System.Type arg0, String arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.String |  |

**Returns:**
long
### parse(System.Type arg0, String arg1, Boolean arg2) {#parse-com.aspose.ms.System.Type-java.lang.String-java.lang.Boolean-}
```
public static long parse(System.Type arg0, String arg1, Boolean arg2)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.String |  |
| arg2 | java.lang.Boolean |  |

**Returns:**
long
### parse(Class<?> arg0, String arg1) {#parse-java.lang.Class----java.lang.String-}
```
public static long parse(Class<?> arg0, String arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | java.lang.String |  |

**Returns:**
long
### parse(Class<?> arg0, String arg1, Boolean arg2) {#parse-java.lang.Class----java.lang.String-java.lang.Boolean-}
```
public static long parse(Class<?> arg0, String arg1, Boolean arg2)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | java.lang.String |  |
| arg2 | java.lang.Boolean |  |

**Returns:**
long
### register(System.Enum.AbstractEnum arg0) {#register-com.aspose.ms.System.Enum.AbstractEnum-}
```
public static void register(System.Enum.AbstractEnum arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Enum.AbstractEnum |  |

### toObject(System.Type arg0, Object arg1) {#toObject-com.aspose.ms.System.Type-java.lang.Object-}
```
public static Object toObject(System.Type arg0, Object arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | com.aspose.ms.System.Type |  |
| arg1 | java.lang.Object |  |

**Returns:**
java.lang.Object
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### toString(Class<?> arg0, long arg1) {#toString-java.lang.Class----long-}
```
public static String toString(Class<?> arg0, long arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | java.lang.Class<?> |  |
| arg1 | long |  |

**Returns:**
java.lang.String
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

