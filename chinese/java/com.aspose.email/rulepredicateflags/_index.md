---
title: "RulePredicateFlags"
second_title: "Aspose.Email for Java API 参考"
description: "表示 RulePredicate 标志"
type: docs
weight: 645
url: /zh/java/com.aspose.email/rulepredicateflags/
---

**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class RulePredicateFlags extends System.Enum
```

表示 RulePredicate 标志
## 字段

| 字段 | 描述 |
| --- | --- |
| [ApprovalRequest](#ApprovalRequest) | 只有当传入的消息是批准请求时，条件或异常才会适用。 |
| [AutomaticForward](#AutomaticForward) | 传入的邮件必须是自动转发，以使条件或例外生效。 |
| [AutomaticReply](#AutomaticReply) | 传入的邮件必须是自动回复，以使条件或例外生效。 |
| [Encrypted](#Encrypted) | 传入的邮件必须是 S/MIME 加密的，以使条件或例外生效。 |
| [EnumSeparatorCharArray](#EnumSeparatorCharArray) |  |
| [HasAttachment](#HasAttachment) | 传入的邮件必须包含附件，以使条件或例外生效 |
| [HasNotAttachment](#HasNotAttachment) | 传入的邮件必须没有附件，以使条件或例外生效 |
| [MeetingRequest](#MeetingRequest) | 传入的邮件必须是会议请求，以使条件或例外生效。 |
| [MeetingResponse](#MeetingResponse) | 传入的邮件必须是会议响应，以使条件或例外生效。 |
| [Ndr](#Ndr) | 传入的邮件必须是未投递报告 (NDRs)，以使条件或例外生效。 |
| [None](#None) | 未指定标志 |
| [NotApprovalRequest](#NotApprovalRequest) | 传入的邮件必须不是批准请求，以使条件或例外生效。 |
| [NotAutomaticForward](#NotAutomaticForward) | 传入的邮件必须不是自动转发，以使条件或例外生效。 |
| [NotAutomaticReply](#NotAutomaticReply) | 传入的邮件必须不是自动回复，以使条件或例外生效。 |
| [NotEncrypted](#NotEncrypted) | 传入的邮件必须不是 S/MIME 加密的，以使条件或例外生效。 |
| [NotMeetingRequest](#NotMeetingRequest) | 传入的邮件必须不是会议请求，以使条件或例外生效。 |
| [NotMeetingResponse](#NotMeetingResponse) | 传入的邮件必须不是会议响应，以使条件或例外生效。 |
| [NotNdr](#NotNdr) | 传入的邮件必须不是未投递报告 (NDRs)，以使条件或例外生效。 |
| [NotPermissionControlled](#NotPermissionControlled) | 传入的邮件必须不是受权限控制 (RMS 受保护) 的，以使条件或例外生效。 |
| [NotReadReceipt](#NotReadReceipt) | 传入的邮件必须不是已读回执，以使条件或例外生效 |
| [NotSentCcMe](#NotSentCcMe) | 邮箱所有者不能出现在传入邮件的 CcRecipients 属性中，以使条件或例外生效。 |
| [NotSentOnlyToMe](#NotSentOnlyToMe) | 邮箱所有者不能是传入邮件的 ToRecipients 属性中唯一的收件人，以使条件或例外生效。 |
| [NotSentToMe](#NotSentToMe) | 邮箱所有者不能出现在传入邮件的 ToRecipients 属性中，以使条件或例外生效。 |
| [NotSigned](#NotSigned) | 传入的邮件必须不是 S/MIME 签名的，以使条件或例外生效。 |
| [NotVoicemail](#NotVoicemail) | 传入的邮件不能是语音邮件，以使条件或例外生效。 |
| [PermissionControlled](#PermissionControlled) | 传入的邮件必须是受权限控制 (RMS 受保护) 的，以使条件或例外生效。 |
| [ReadReceipt](#ReadReceipt) | 传入的邮件必须是已读回执，以使条件或例外生效 |
| [SentCcMe](#SentCcMe) | 邮箱的所有者必须位于传入邮件的 CcRecipients 属性中，条件或例外才会生效。 |
| [SentOnlyToMe](#SentOnlyToMe) | 邮箱的所有者必须是传入邮件的 ToRecipients 属性中唯一的收件人，条件或例外才会生效。 |
| [SentToMe](#SentToMe) | 邮箱的所有者必须位于传入邮件的 ToRecipients 属性中，条件或例外才会生效。 |
| [SentToOrCcMe](#SentToOrCcMe) | 邮箱的所有者必须位于传入邮件的 ToRecipients 或 CcRecipients 属性中，条件或例外才会生效 |
| [Signed](#Signed) | 传入的邮件必须使用 S/MIME 签名，条件或例外才会生效。 |
| [Voicemail](#Voicemail) | 传入的邮件必须是语音邮件，条件或例外才会生效。 |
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
### ApprovalRequest {#ApprovalRequest}
```
public static final int ApprovalRequest
```


只有当传入的消息是批准请求时，条件或异常才会适用。

### AutomaticForward {#AutomaticForward}
```
public static final int AutomaticForward
```


传入的邮件必须是自动转发，以使条件或例外生效。

### AutomaticReply {#AutomaticReply}
```
public static final int AutomaticReply
```


传入的邮件必须是自动回复，以使条件或例外生效。

### Encrypted {#Encrypted}
```
public static final int Encrypted
```


传入的邮件必须是 S/MIME 加密的，以使条件或例外生效。

### EnumSeparatorCharArray {#EnumSeparatorCharArray}
```
public static final char[] EnumSeparatorCharArray
```


### HasAttachment {#HasAttachment}
```
public static final int HasAttachment
```


传入的邮件必须包含附件，以使条件或例外生效

### HasNotAttachment {#HasNotAttachment}
```
public static final int HasNotAttachment
```


传入的邮件必须没有附件，以使条件或例外生效

### MeetingRequest {#MeetingRequest}
```
public static final int MeetingRequest
```


传入的邮件必须是会议请求，以使条件或例外生效。

### MeetingResponse {#MeetingResponse}
```
public static final int MeetingResponse
```


传入的邮件必须是会议响应，以使条件或例外生效。

### Ndr {#Ndr}
```
public static final int Ndr
```


传入的邮件必须是未投递报告 (NDRs)，以使条件或例外生效。

### None {#None}
```
public static final int None
```


未指定标志

### NotApprovalRequest {#NotApprovalRequest}
```
public static final int NotApprovalRequest
```


传入的邮件必须不是批准请求，以使条件或例外生效。

### NotAutomaticForward {#NotAutomaticForward}
```
public static final int NotAutomaticForward
```


传入的邮件必须不是自动转发，以使条件或例外生效。

### NotAutomaticReply {#NotAutomaticReply}
```
public static final int NotAutomaticReply
```


传入的邮件必须不是自动回复，以使条件或例外生效。

### NotEncrypted {#NotEncrypted}
```
public static final int NotEncrypted
```


传入的邮件必须不是 S/MIME 加密的，以使条件或例外生效。

### NotMeetingRequest {#NotMeetingRequest}
```
public static final int NotMeetingRequest
```


传入的邮件必须不是会议请求，以使条件或例外生效。

### NotMeetingResponse {#NotMeetingResponse}
```
public static final int NotMeetingResponse
```


传入的邮件必须不是会议响应，以使条件或例外生效。

### NotNdr {#NotNdr}
```
public static final int NotNdr
```


传入的邮件必须不是未投递报告 (NDRs)，以使条件或例外生效。

### NotPermissionControlled {#NotPermissionControlled}
```
public static final int NotPermissionControlled
```


传入的邮件必须不是受权限控制 (RMS 受保护) 的，以使条件或例外生效。

### NotReadReceipt {#NotReadReceipt}
```
public static final int NotReadReceipt
```


传入的邮件必须不是已读回执，以使条件或例外生效

### NotSentCcMe {#NotSentCcMe}
```
public static final int NotSentCcMe
```


邮箱所有者不能出现在传入邮件的 CcRecipients 属性中，以使条件或例外生效。

### NotSentOnlyToMe {#NotSentOnlyToMe}
```
public static final int NotSentOnlyToMe
```


邮箱所有者不能是传入邮件的 ToRecipients 属性中唯一的收件人，以使条件或例外生效。

### NotSentToMe {#NotSentToMe}
```
public static final int NotSentToMe
```


邮箱所有者不能出现在传入邮件的 ToRecipients 属性中，以使条件或例外生效。

### NotSigned {#NotSigned}
```
public static final int NotSigned
```


传入的邮件必须不是 S/MIME 签名的，以使条件或例外生效。

### NotVoicemail {#NotVoicemail}
```
public static final int NotVoicemail
```


传入的邮件不能是语音邮件，以使条件或例外生效。

### PermissionControlled {#PermissionControlled}
```
public static final int PermissionControlled
```


传入的邮件必须是受权限控制 (RMS 受保护) 的，以使条件或例外生效。

### ReadReceipt {#ReadReceipt}
```
public static final int ReadReceipt
```


传入的邮件必须是已读回执，以使条件或例外生效

### SentCcMe {#SentCcMe}
```
public static final int SentCcMe
```


邮箱的所有者必须位于传入邮件的 CcRecipients 属性中，条件或例外才会生效。

### SentOnlyToMe {#SentOnlyToMe}
```
public static final int SentOnlyToMe
```


邮箱的所有者必须是传入邮件的 ToRecipients 属性中唯一的收件人，条件或例外才会生效。

### SentToMe {#SentToMe}
```
public static final int SentToMe
```


邮箱的所有者必须位于传入邮件的 ToRecipients 属性中，条件或例外才会生效。

### SentToOrCcMe {#SentToOrCcMe}
```
public static final int SentToOrCcMe
```


邮箱的所有者必须位于传入邮件的 ToRecipients 或 CcRecipients 属性中，条件或例外才会生效

### Signed {#Signed}
```
public static final int Signed
```


传入的邮件必须使用 S/MIME 签名，条件或例外才会生效。

### Voicemail {#Voicemail}
```
public static final int Voicemail
```


传入的邮件必须是语音邮件，条件或例外才会生效。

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

