---
title: "MsgLoadOptions"
second_title: "Aspose.Email for Java API 参考"
description: "允许在从 Msg 格式加载 MailMessage 时指定附加选项。"
type: docs
weight: 550
url: /zh/java/com.aspose.email/msgloadoptions/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.LoadOptions](../../com.aspose.email/loadoptions)
```
public class MsgLoadOptions extends LoadOptions
```

允许在从 Msg 格式加载 MailMessage 时指定附加选项。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [MsgLoadOptions()](#MsgLoadOptions--) | 初始化此类的新实例，可用于从 Msg 格式加载 MailMessage。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getDecodeSignedContent()](#getDecodeSignedContent--) | 获取或设置一个值，指示是否对已签名的消息进行解码。 |
| [getKeepOriginalEmailAddresses()](#getKeepOriginalEmailAddresses--) | 获取或设置一个值，指示是否需要保留原始电子邮件地址。 |
| [getLeaveOpen()](#getLeaveOpen--) | 获取或设置一个值，指示在加载后是否保持底层流打开。 |
| [getMessageFormat()](#getMessageFormat--) | 表示邮件消息的格式。它可以是 eml、msg 或 mhtml 格式。 |
| [getPreferredTextEncoding()](#getPreferredTextEncoding--) | 获取或设置消息的首选编码。 |
| [getPreserveEmbeddedMessageFormat()](#getPreserveEmbeddedMessageFormat--) | 获取或设置一个值，指示在加载时是否需要保留嵌入式消息的格式。 |
| [getPreserveRtfContent()](#getPreserveRtfContent--) | 获取或设置一个值，指示是否需要在 MailMessage 中保留 RTF 正文。 |
| [getPreserveTnefAttachments()](#getPreserveTnefAttachments--) | 控制加载 TNEF 附件的行为。 |
| [getRemoveSignature()](#getRemoveSignature--) | 获取或设置一个值，指示在加载时是否会移除签名。 |
| [getTimeout()](#getTimeout--) | 限制在转换期间格式化消息的时间（毫秒）。 |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setDecodeSignedContent(boolean value)](#setDecodeSignedContent-boolean-) | 获取或设置一个值，指示是否对已签名的消息进行解码。 |
| [setKeepOriginalEmailAddresses(boolean value)](#setKeepOriginalEmailAddresses-boolean-) | 获取或设置一个值，指示是否需要保留原始电子邮件地址。 |
| [setLeaveOpen(boolean value)](#setLeaveOpen-boolean-) | 获取或设置一个值，指示在加载后是否保持底层流打开。 |
| [setPreferredTextEncoding(Charset value)](#setPreferredTextEncoding-java.nio.charset.Charset-) | 获取或设置消息的首选编码。 |
| [setPreserveEmbeddedMessageFormat(boolean value)](#setPreserveEmbeddedMessageFormat-boolean-) | 获取或设置一个值，指示在加载时是否需要保留嵌入式消息的格式。 |
| [setPreserveRtfContent(boolean value)](#setPreserveRtfContent-boolean-) | 获取或设置一个值，指示是否需要在 MailMessage 中保留 RTF 正文。 |
| [setPreserveTnefAttachments(boolean value)](#setPreserveTnefAttachments-boolean-) | 控制加载 TNEF 附件的行为。 |
| [setRemoveSignature(boolean value)](#setRemoveSignature-boolean-) | 获取或设置一个值，指示在加载时是否会移除签名。 |
| [setTimeout(int value)](#setTimeout-int-) | 限制在转换期间格式化消息的时间（毫秒）。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### MsgLoadOptions() {#MsgLoadOptions--}
```
public MsgLoadOptions()
```


初始化此类的新实例，可用于从 Msg 格式加载 MailMessage。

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
### getDecodeSignedContent() {#getDecodeSignedContent--}
```
public final boolean getDecodeSignedContent()
```


获取或设置一个值，指示是否对已签名的消息进行解码。

值：如果已签名的消息将被解码，则为 true；否则为 false。

**Returns:**
boolean
### getKeepOriginalEmailAddresses() {#getKeepOriginalEmailAddresses--}
```
public final boolean getKeepOriginalEmailAddresses()
```


获取或设置一个值，指示是否需要保留原始电子邮件地址。

**Returns:**
boolean
### getLeaveOpen() {#getLeaveOpen--}
```
public final boolean getLeaveOpen()
```


获取或设置一个值，指示在加载后是否保持底层流打开。默认值为 false。

**Returns:**
boolean
### getMessageFormat() {#getMessageFormat--}
```
public final MessageFormat getMessageFormat()
```


表示邮件消息的格式。它可以是 eml、msg 或 mhtml 格式。默认值为 Eml。

**Returns:**
[MessageFormat](../../com.aspose.email/messageformat)
### getPreferredTextEncoding() {#getPreferredTextEncoding--}
```
public final Charset getPreferredTextEncoding()
```


获取或设置消息的首选编码。强制设置消息主题和正文的首选编码。默认值为 null。

**Returns:**
java.nio.charset.Charset
### getPreserveEmbeddedMessageFormat() {#getPreserveEmbeddedMessageFormat--}
```
public final boolean getPreserveEmbeddedMessageFormat()
```


获取或设置一个值，指示在加载时是否需要保留嵌入式消息的格式。默认值为 false。

--------------------

通常，嵌入式消息的格式（EML 或 MSG）与其所在的消息相同。默认情况下，在将 EML 转换为 MSG 或相反转换时，嵌入式消息也会被转换为目标格式。将该属性设置为 true 可保留嵌入式消息的原始格式。

**Returns:**
boolean
### getPreserveRtfContent() {#getPreserveRtfContent--}
```
public final boolean getPreserveRtfContent()
```


获取或设置一个值，指示是否需要在 MailMessage 中保留 RTF 正文。

**Returns:**
boolean
### getPreserveTnefAttachments() {#getPreserveTnefAttachments--}
```
public final boolean getPreserveTnefAttachments()
```


控制加载 TNEF 附件的行为。默认值为 false。

--------------------

如果消息包含 TNEF 附件（winmail.dat），则此属性定义是否对 TNEF 中的文件进行解码和提取。如果属性值为 true，则 winmail.dat 附件保持原样。

**Returns:**
boolean
### getRemoveSignature() {#getRemoveSignature--}
```
public final boolean getRemoveSignature()
```


获取或设置一个值，指示在加载时是否会移除签名。

值：如果将被删除则为 true；否则为 false。

**Returns:**
boolean
### getTimeout() {#getTimeout--}
```
public final int getTimeout()
```


限制在转换期间格式化消息的时间（毫秒）。默认值为 3 秒。

**Returns:**
int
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




### setDecodeSignedContent(boolean value) {#setDecodeSignedContent-boolean-}
```
public final void setDecodeSignedContent(boolean value)
```


获取或设置一个值，指示是否对已签名的消息进行解码。

值：如果已签名的消息将被解码，则为 true；否则为 false。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setKeepOriginalEmailAddresses(boolean value) {#setKeepOriginalEmailAddresses-boolean-}
```
public final void setKeepOriginalEmailAddresses(boolean value)
```


获取或设置一个值，指示是否需要保留原始电子邮件地址。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setLeaveOpen(boolean value) {#setLeaveOpen-boolean-}
```
public final void setLeaveOpen(boolean value)
```


获取或设置一个值，指示在加载后是否保持底层流打开。默认值为 false。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setPreferredTextEncoding(Charset value) {#setPreferredTextEncoding-java.nio.charset.Charset-}
```
public final void setPreferredTextEncoding(Charset value)
```


获取或设置消息的首选编码。强制设置消息主题和正文的首选编码。默认值为 null。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.nio.charset.Charset |  |

### setPreserveEmbeddedMessageFormat(boolean value) {#setPreserveEmbeddedMessageFormat-boolean-}
```
public final void setPreserveEmbeddedMessageFormat(boolean value)
```


获取或设置一个值，指示在加载时是否需要保留嵌入式消息的格式。默认值为 false。

--------------------

通常，嵌入式消息的格式（EML 或 MSG）与其所在的消息相同。默认情况下，在将 EML 转换为 MSG 或相反转换时，嵌入式消息也会被转换为目标格式。将该属性设置为 true 可保留嵌入式消息的原始格式。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setPreserveRtfContent(boolean value) {#setPreserveRtfContent-boolean-}
```
public final void setPreserveRtfContent(boolean value)
```


获取或设置一个值，指示是否需要在 MailMessage 中保留 RTF 正文。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setPreserveTnefAttachments(boolean value) {#setPreserveTnefAttachments-boolean-}
```
public final void setPreserveTnefAttachments(boolean value)
```


控制加载 TNEF 附件的行为。默认值为 false。

--------------------

如果消息包含 TNEF 附件（winmail.dat），则此属性定义是否对 TNEF 中的文件进行解码和提取。如果属性值为 true，则 winmail.dat 附件保持原样。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setRemoveSignature(boolean value) {#setRemoveSignature-boolean-}
```
public final void setRemoveSignature(boolean value)
```


获取或设置一个值，指示在加载时是否会移除签名。

值：如果将被删除则为 true；否则为 false。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setTimeout(int value) {#setTimeout-int-}
```
public final void setTimeout(int value)
```


限制在转换期间格式化消息的时间（毫秒）。默认值为 3 秒。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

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

