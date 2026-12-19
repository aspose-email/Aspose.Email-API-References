---
title: "FindMessageTrackingReportOptions"
second_title: "Aspose.Email for Java API 参考"
description: "表示 FindMessageTrackingReport 操作的选项。"
type: docs
weight: 254
url: /zh/java/com.aspose.email/findmessagetrackingreportoptions/
---

**Inheritance:**
java.lang.Object
```
public final class FindMessageTrackingReportOptions
```

表示 FindMessageTrackingReport 操作的选项。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [FindMessageTrackingReportOptions(String scope, String domain)](#FindMessageTrackingReportOptions-java.lang.String-java.lang.String-) | 初始化 [FindMessageTrackingReportOptions](../../com.aspose.email/findmessagetrackingreportoptions) 类的新实例 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDiagnosticsLevel()](#getDiagnosticsLevel--) | 获取或设置诊断级别，指定跟踪报告的详细程度。 |
| [getDomain()](#getDomain--) | 获取或设置要搜索的域。 |
| [getEndDateTime()](#getEndDateTime--) | 获取或设置搜索时间段，指示消息在此值之前发送。 |
| [getFederatedDeliveryMailbox()](#getFederatedDeliveryMailbox--) | 获取或设置跨域消息发送到的邮箱。 |
| [getMessageId()](#getMessageId--) | 获取或设置要搜索的消息标识。 |
| [getRecipient()](#getRecipient--) | 获取或设置接收该消息的人的电子邮件地址。 |
| [getScope()](#getScope--) | 获取或设置搜索范围（非空字符串）。 |
| [getSender()](#getSender--) | 获取或设置发送该消息的人的电子邮件地址。 |
| [getStartDateTime()](#getStartDateTime--) | 获取或设置搜索时间段，指示消息在此值之后发送。 |
| [getSubject()](#getSubject--) | 获取或设置要搜索的主题过滤器。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDiagnosticsLevel(String value)](#setDiagnosticsLevel-java.lang.String-) | 获取或设置诊断级别，指定跟踪报告的详细程度。 |
| [setDomain(String value)](#setDomain-java.lang.String-) | 获取或设置要搜索的域。 |
| [setEndDateTime(Date value)](#setEndDateTime-java.util.Date-) | 获取或设置搜索时间段，指示消息在此值之前发送。 |
| [setFederatedDeliveryMailbox(MailAddress value)](#setFederatedDeliveryMailbox-com.aspose.email.MailAddress-) | 获取或设置跨域消息发送到的邮箱。 |
| [setMessageId(String value)](#setMessageId-java.lang.String-) | 获取或设置要搜索的消息标识。 |
| [setRecipient(MailAddress value)](#setRecipient-com.aspose.email.MailAddress-) | 获取或设置接收该消息的人的电子邮件地址。 |
| [setScope(String value)](#setScope-java.lang.String-) | 获取或设置搜索范围（非空字符串）。 |
| [setSender(MailAddress value)](#setSender-com.aspose.email.MailAddress-) | 获取或设置发送该消息的人的电子邮件地址。 |
| [setStartDateTime(Date value)](#setStartDateTime-java.util.Date-) | 获取或设置搜索时间段，指示消息在此值之后发送。 |
| [setSubject(String value)](#setSubject-java.lang.String-) | 获取或设置要搜索的主题过滤器。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### FindMessageTrackingReportOptions(String scope, String domain) {#FindMessageTrackingReportOptions-java.lang.String-java.lang.String-}
```
public FindMessageTrackingReportOptions(String scope, String domain)
```


初始化 [FindMessageTrackingReportOptions](../../com.aspose.email/findmessagetrackingreportoptions) 类的新实例

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 范围 | java.lang.String | 指定执行搜索的位置。 |
| 域 | java.lang.String | 指定要搜索的域。 |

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
### getDiagnosticsLevel() {#getDiagnosticsLevel--}
```
public final String getDiagnosticsLevel()
```


获取或设置诊断级别，指定跟踪报告的详细程度。

**Returns:**
java.lang.String
### getDomain() {#getDomain--}
```
public final String getDomain()
```


获取或设置要搜索的域。

**Returns:**
java.lang.String
### getEndDateTime() {#getEndDateTime--}
```
public final Date getEndDateTime()
```


获取或设置搜索时间段，指示消息在此值之前发送。

**Returns:**
java.util.Date
### getFederatedDeliveryMailbox() {#getFederatedDeliveryMailbox--}
```
public final MailAddress getFederatedDeliveryMailbox()
```


获取或设置跨域消息发送到的邮箱。

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getMessageId() {#getMessageId--}
```
public final String getMessageId()
```


获取或设置要搜索的消息标识。

**Returns:**
java.lang.String
### getRecipient() {#getRecipient--}
```
public final MailAddress getRecipient()
```


获取或设置接收该消息的人的电子邮件地址。

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getScope() {#getScope--}
```
public final String getScope()
```


获取或设置搜索范围（非空字符串）。

**Returns:**
java.lang.String
### getSender() {#getSender--}
```
public final MailAddress getSender()
```


获取或设置发送该消息的人的电子邮件地址。

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getStartDateTime() {#getStartDateTime--}
```
public final Date getStartDateTime()
```


获取或设置搜索时间段，指示消息在此值之后发送。

**Returns:**
java.util.Date
### getSubject() {#getSubject--}
```
public final String getSubject()
```


获取或设置要搜索的主题过滤器。

**Returns:**
java.lang.String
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




### setDiagnosticsLevel(String value) {#setDiagnosticsLevel-java.lang.String-}
```
public final void setDiagnosticsLevel(String value)
```


获取或设置诊断级别，指定跟踪报告的详细程度。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setDomain(String value) {#setDomain-java.lang.String-}
```
public final void setDomain(String value)
```


获取或设置要搜索的域。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setEndDateTime(Date value) {#setEndDateTime-java.util.Date-}
```
public final void setEndDateTime(Date value)
```


获取或设置搜索时间段，指示消息在此值之前发送。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.util.Date |  |

### setFederatedDeliveryMailbox(MailAddress value) {#setFederatedDeliveryMailbox-com.aspose.email.MailAddress-}
```
public final void setFederatedDeliveryMailbox(MailAddress value)
```


获取或设置跨域消息发送到的邮箱。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MailAddress](../../com.aspose.email/mailaddress) |  |

### setMessageId(String value) {#setMessageId-java.lang.String-}
```
public final void setMessageId(String value)
```


获取或设置要搜索的消息标识。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setRecipient(MailAddress value) {#setRecipient-com.aspose.email.MailAddress-}
```
public final void setRecipient(MailAddress value)
```


获取或设置接收该消息的人的电子邮件地址。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MailAddress](../../com.aspose.email/mailaddress) |  |

### setScope(String value) {#setScope-java.lang.String-}
```
public final void setScope(String value)
```


获取或设置搜索范围（非空字符串）。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setSender(MailAddress value) {#setSender-com.aspose.email.MailAddress-}
```
public final void setSender(MailAddress value)
```


获取或设置发送该消息的人的电子邮件地址。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MailAddress](../../com.aspose.email/mailaddress) |  |

### setStartDateTime(Date value) {#setStartDateTime-java.util.Date-}
```
public final void setStartDateTime(Date value)
```


获取或设置搜索时间段，指示消息在此值之后发送。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.util.Date |  |

### setSubject(String value) {#setSubject-java.lang.String-}
```
public final void setSubject(String value)
```


获取或设置要搜索的主题过滤器。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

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

