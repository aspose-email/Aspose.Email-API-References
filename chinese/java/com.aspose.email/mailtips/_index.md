---
title: "MailTips"
second_title: "Aspose.Email for Java API 参考"
description: "表示 Mail Tips 的值。"
type: docs
weight: 395
url: /zh/java/com.aspose.email/mailtips/
---

**Inheritance:**
java.lang.Object
```
public final class MailTips
```

表示 Mail Tips 的值。
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCustomMailTip()](#getCustomMailTip--) | 获取自定义邮件提示。 |
| [getDeliveryRestricted()](#getDeliveryRestricted--) | 获取一个值，指示投递限制是否会阻止发件人的邮件到达收件人。 |
| [getExternalMemberCnt()](#getExternalMemberCnt--) | 获取组中外部成员的数量。 |
| [getInvalidRecipient()](#getInvalidRecipient--) | 获取一个值，指示收件人是否无效。 |
| [getMailboxFull()](#getMailboxFull--) | 获取一个值，指示收件人的邮箱是否已满。 |
| [getMaxMsgSize()](#getMaxMsgSize--) | 获取收件人可接受的最大邮件大小。 |
| [getOutOfOffice()](#getOutOfOffice--) | 获取 OOF 的响应消息以及发送此消息的持续时间。 |
| [getPendingMailTips()](#getPendingMailTips--) | 获取一个值，指示在服务器处理超时之前，此元素中的邮件提示是否无法评估。 |
| [getRecipientAddress()](#getRecipientAddress--) | 获取收件人的邮箱。 |
| [getTotalMemberCnt()](#getTotalMemberCnt--) | 获取组中成员的总数。 |
| [hashCode()](#hashCode--) |  |
| [isDeliveryRestrictedSpecified()](#isDeliveryRestrictedSpecified--) | 获取一个值，指示是否已指定 DeliveryRestricted (\#getDeliveryRestricted.getDeliveryRestricted/\#setDeliveryRestricted(boolean).setDeliveryRestricted(boolean)) |
| [isInvalidRecipientSpecified()](#isInvalidRecipientSpecified--) | 获取一个值，指示是否已指定 InvalidRecipient (\#getInvalidRecipient.getInvalidRecipient/\#setInvalidRecipient(boolean).setInvalidRecipient(boolean)) |
| [isMailboxFullSpecified()](#isMailboxFullSpecified--) | 获取一个值，指示是否已指定 MailboxFull (\#getMailboxFull.getMailboxFull/\#setMailboxFull(boolean).setMailboxFull(boolean)) |
| [isModerated()](#isModerated--) | 获取一个值，指示收件人的邮箱是否正在被审核。 |
| [isModeratedSpecified()](#isModeratedSpecified--) | 获取一个值，指示是否已指定 IsModerated (\#isModerated.isModerated/\#setModerated(boolean).setModerated(boolean)) |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getCustomMailTip() {#getCustomMailTip--}
```
public final String getCustomMailTip()
```


获取自定义邮件提示。

**Returns:**
java.lang.String
### getDeliveryRestricted() {#getDeliveryRestricted--}
```
public final boolean getDeliveryRestricted()
```


获取一个值，指示投递限制是否会阻止发件人的邮件到达收件人。

**Returns:**
boolean
### getExternalMemberCnt() {#getExternalMemberCnt--}
```
public final int getExternalMemberCnt()
```


获取组中外部成员的数量。

**Returns:**
int
### getInvalidRecipient() {#getInvalidRecipient--}
```
public final boolean getInvalidRecipient()
```


获取一个值，指示收件人是否无效。

**Returns:**
boolean
### getMailboxFull() {#getMailboxFull--}
```
public final boolean getMailboxFull()
```


获取一个值，指示收件人的邮箱是否已满。

**Returns:**
boolean
### getMaxMsgSize() {#getMaxMsgSize--}
```
public final int getMaxMsgSize()
```


获取收件人可接受的最大邮件大小。

**Returns:**
int
### getOutOfOffice() {#getOutOfOffice--}
```
public final OutOfOfficeMailTip getOutOfOffice()
```


获取 OOF 的响应消息以及发送此消息的持续时间。

**Returns:**
[OutOfOfficeMailTip](../../com.aspose.email/outofofficemailtip)
### getPendingMailTips() {#getPendingMailTips--}
```
public final int getPendingMailTips()
```


获取一个值，指示在服务器处理超时之前，此元素中的邮件提示是否无法评估。

**Returns:**
int
### getRecipientAddress() {#getRecipientAddress--}
```
public final MailAddress getRecipientAddress()
```


获取收件人的邮箱。

**Returns:**
[MailAddress](../../com.aspose.email/mailaddress)
### getTotalMemberCnt() {#getTotalMemberCnt--}
```
public final int getTotalMemberCnt()
```


获取组中成员的总数。

**Returns:**
int
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isDeliveryRestrictedSpecified() {#isDeliveryRestrictedSpecified--}
```
public final boolean isDeliveryRestrictedSpecified()
```


获取一个值，指示是否已指定 DeliveryRestricted (\#getDeliveryRestricted.getDeliveryRestricted/\#setDeliveryRestricted(boolean).setDeliveryRestricted(boolean))

**Returns:**
boolean
### isInvalidRecipientSpecified() {#isInvalidRecipientSpecified--}
```
public final boolean isInvalidRecipientSpecified()
```


获取一个值，指示是否已指定 InvalidRecipient (\#getInvalidRecipient.getInvalidRecipient/\#setInvalidRecipient(boolean).setInvalidRecipient(boolean))

**Returns:**
boolean
### isMailboxFullSpecified() {#isMailboxFullSpecified--}
```
public final boolean isMailboxFullSpecified()
```


获取一个值，指示是否已指定 MailboxFull (\#getMailboxFull.getMailboxFull/\#setMailboxFull(boolean).setMailboxFull(boolean))

**Returns:**
boolean
### isModerated() {#isModerated--}
```
public final boolean isModerated()
```


获取一个值，指示收件人的邮箱是否正在被审核。

**Returns:**
boolean
### isModeratedSpecified() {#isModeratedSpecified--}
```
public final boolean isModeratedSpecified()
```


获取一个值，指示是否已指定 IsModerated (\#isModerated.isModerated/\#setModerated(boolean).setModerated(boolean))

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

