---
title: "SendGridClient"
second_title: "Aspose.Email for Java API 参考"
description: "表示 SendGrid 客户端"
type: docs
weight: 659
url: /zh/java/com.aspose.email/sendgridclient/
---

**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.email.IDeliveryServiceClient](../../com.aspose.email/ideliveryserviceclient)
```
public class SendGridClient implements IDeliveryServiceClient
```

表示 SendGrid 客户端
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [SendGridClient(String apiKey)](#SendGridClient-java.lang.String-) | 初始化一个新的 [SendGridClient](../../com.aspose.email/sendgridclient) 类实例 |
| [SendGridClient(String apiKey, boolean sandBoxMode)](#SendGridClient-java.lang.String-boolean-) | 初始化一个新的 [SendGridClient](../../com.aspose.email/sendgridclient) 类实例 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [dispose()](#dispose--) | 执行应用程序定义的任务，以释放、释放或重置非托管资源。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [send(MailMessage message)](#send-com.aspose.email.MailMessage-) | 同步发送电子邮件 |
| [send(MailMessage message, List<String> tags, CancellationToken token)](#send-com.aspose.email.MailMessage-java.util.List-java.lang.String--com.aspose.email.CancellationToken-) | 同步发送电子邮件 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### SendGridClient(String apiKey) {#SendGridClient-java.lang.String-}
```
public SendGridClient(String apiKey)
```


初始化一个新的 [SendGridClient](../../com.aspose.email/sendgridclient) 类实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| apiKey | java.lang.String |  |

### SendGridClient(String apiKey, boolean sandBoxMode) {#SendGridClient-java.lang.String-boolean-}
```
public SendGridClient(String apiKey, boolean sandBoxMode)
```


初始化一个新的 [SendGridClient](../../com.aspose.email/sendgridclient) 类实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| apiKey | java.lang.String |  |
| sandBoxMode | boolean |  |

### dispose() {#dispose--}
```
public void dispose()
```


执行应用程序定义的任务，以释放、释放或重置非托管资源。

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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### send(MailMessage message) {#send-com.aspose.email.MailMessage-}
```
public final DeliveryServiceResponse send(MailMessage message)
```


同步发送电子邮件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 表示电子邮件的 MailMessage 对象。 |

**Returns:**
[DeliveryServiceResponse](../../com.aspose.email/deliveryserviceresponse) - 
### send(MailMessage message, List<String> tags, CancellationToken token) {#send-com.aspose.email.MailMessage-java.util.List-java.lang.String--com.aspose.email.CancellationToken-}
```
public final DeliveryServiceResponse send(MailMessage message, List<String> tags, CancellationToken token)
```


同步发送电子邮件

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| message | [MailMessage](../../com.aspose.email/mailmessage) | 表示电子邮件的 MailMessage 对象。 |
| tags | java.util.List<java.lang.String> |  |
| token | com.aspose.email.CancellationToken |  |

**Returns:**
[DeliveryServiceResponse](../../com.aspose.email/deliveryserviceresponse) - 
### toString() {#toString--}
```
public String toString()
```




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

