---
title: "MapiJournal"
second_title: "Aspose.Email for Java API 参考"
description: "表示一个 MAPI 日志项。"
type: docs
weight: 463
url: /zh/java/com.aspose.email/mapijournal/
---

**Inheritance:**
java.lang.Object, [com.aspose.email.MapiPropertyContainer](../../com.aspose.email/mapipropertycontainer), [com.aspose.email.MapiMessageItemBase](../../com.aspose.email/mapimessageitembase)
```
public final class MapiJournal extends MapiMessageItemBase
```

表示一个 MAPI 日志项。

此类作为 [MapiMessage](../../com.aspose.email/mapimessage) 的包装器，以简化从 MAPI 属性处理日志信息的过程。它提供了更直观的界面，用于访问和操作 MAPI 消息中的日志数据。

示例：

```

 // Load the MAPI message from a file
 MapiMessage msg = MapiMessage.load("journal.msg");

 // Check if the loaded message is a supported journal type
 if (msg.getSupportedType() == MapiItemType.Journal) {
     // Convert the MAPI message to a MapiJournal object
     MapiJournal mapiJournal = (MapiJournal) msg.toMapiMessageItem();

     // Display some journal info
     System.out.println(mapiJournal.getStartTime());
     System.out.println(mapiJournal.getDescription());
 }
 
```
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [MapiJournal()](#MapiJournal--) | 初始化 [MapiJournal](../../com.aspose.email/mapijournal) 类的新实例。 |
| [MapiJournal(String subject, String body, String description, String briefDescription)](#MapiJournal-java.lang.String-java.lang.String-java.lang.String-java.lang.String-) | 初始化 [MapiJournal](../../com.aspose.email/mapijournal) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [close()](#close--) |  |
| [createMapiNode(String key)](#createMapiNode-java.lang.String-) | 创建 mapi 节点。 |
| [dispose()](#dispose--) | 执行应用程序定义的任务，以释放、释放或重置非托管资源。 |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAttachments()](#getAttachments--) | 获取消息中的附件。 |
| [getBilling()](#getBilling--) | 包含与项目关联的计费信息。 |
| [getBody()](#getBody--) | 获取消息文本。 |
| [getBodyHtml()](#getBodyHtml--) | 获取消息的 BodyRtf (\\#getBodyRtf.getBodyRtf/\\#setBodyRtf(String).setBodyRtf(String))，如果存在则转换为 HTML，否则返回空字符串。 |
| [getBodyRtf()](#getBodyRtf--) | 获取或设置 RTF 格式的消息文本。 |
| [getBodyType()](#getBodyType--) | 获取正文的类型。 |
| [getBriefDescription()](#getBriefDescription--) | 获取或设置正在记录的活动的简要描述。 |
| [getCategories()](#getCategories--) | 包含消息对象的关键字或类别。 |
| [getClass()](#getClass--) |  |
| [getCodePage()](#getCodePage--) | 获取代码页。 |
| [getCompanies()](#getCompanies--) | 包含与项目关联的公司的名称。 |
| [getDescription()](#getDescription--) | 获取或设置正在记录的活动的描述。 |
| [getDocumentStatus()](#getDocumentStatus--) | 获取或设置文档的状态。 |
| [getDuration()](#getDuration--) | 获取活动的持续时间。 |
| [getEndTime()](#getEndTime--) | 获取或设置活动结束的时间。 |
| [getFlags()](#getFlags--) | 获取或设置包含关于 Journal 对象元数据的标志。 |
| [getItemId()](#getItemId--) | 该项 ID 用于服务器。 |
| [getMessageClass()](#getMessageClass--) | 获取区分大小写的字符串，用于标识发送者定义的邮件类，例如 IPM.Note。 |
| [getMileage()](#getMileage--) | 包含与项关联的里程信息。 |
| [getNamedProperties()](#getNamedProperties--) | 获取消息的命名属性。 |
| [getNamedPropertyMapping()](#getNamedPropertyMapping--) | 获取命名属性映射。 |
| [getProperties()](#getProperties--) | 获取属性集合。 |
| [getProperty(PropertyDescriptor pd)](#getProperty-com.aspose.email.PropertyDescriptor-) | 通过属性描述符获取 MAPI 属性。 |
| [getPropertyBoolean(long tag)](#getPropertyBoolean-long-) | 以 Boolean 类型获取由标签指定的属性值。 |
| [getPropertyBytes(long tag)](#getPropertyBytes-long-) | 获取由标签指定的属性的字符串值。 |
| [getPropertyDateTime(long key)](#getPropertyDateTime-long-) | 以 DateTime 类型获取由标签指定的属性值。 |
| [getPropertyInt32(long tag)](#getPropertyInt32-long-) | 获取由标签指定的属性的 int32 值。 |
| [getPropertyLong(long tag)](#getPropertyLong-long-) | 以 Long（int64）类型获取由标签指定的属性值。 |
| [getPropertyShort(long tag)](#getPropertyShort-long-) | 以 Short 类型获取由标签指定的属性值。 |
| [getPropertyStream()](#getPropertyStream--) | 获取属性流。 |
| [getPropertyString(long tag)](#getPropertyString-long-) | 获取由标签指定的属性的字符串值。 |
| [getPropertyString(long tag, int codepage)](#getPropertyString-long-int-) | 获取由标签指定的属性的字符串值。 |
| [getRecipients()](#getRecipients--) | 获取消息的收件人。 |
| [getSensitivity()](#getSensitivity--) | 获取敏感度。 |
| [getStartTime()](#getStartTime--) | 获取或设置活动开始的时间。 |
| [getSubStorages()](#getSubStorages--) | 获取子存储。 |
| [getSubject()](#getSubject--) | 获取或设置消息的主题。 |
| [getSubjectPrefix()](#getSubjectPrefix--) | 获取主题前缀，通常指示对消息的某些操作，例如转发的 "FW: "。 |
| [getSupportedType()](#getSupportedType--) | 获取支持的项目类型。 |
| [getUnderlyingMessage()](#getUnderlyingMessage--) | 检索底层的 MapiMessage 对象。 |
| [hashCode()](#hashCode--) |  |
| [isStoreUnicodeOk()](#isStoreUnicodeOk--) | 确定字符串属性是否为 Unicode 编码。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeProperty(long tag)](#removeProperty-long-) | 提供正确地从所有集合中删除属性。 |
| [save(OutputStream stream)](#save-java.io.OutputStream-) | 保存指定的流。 |
| [save(String fileName)](#save-java.lang.String-) | 保存指定的文件名。 |
| [setBilling(String value)](#setBilling-java.lang.String-) | 包含与项目关联的计费信息。 |
| [setBody(String value)](#setBody-java.lang.String-) | 获取消息文本。 |
| [setBodyContent(String content, int contentType)](#setBodyContent-java.lang.String-int-) | 设置正文的内容。 |
| [setBodyContent(String content, int contentType, boolean compression)](#setBodyContent-java.lang.String-int-boolean-) | 设置正文的内容。 |
| [setBodyRtf(String value)](#setBodyRtf-java.lang.String-) | 获取或设置 RTF 格式的消息文本。 |
| [setBodyRtf(String value, boolean compression)](#setBodyRtf-java.lang.String-boolean-) | 获取或设置 RTF 格式的消息文本。 |
| [setBriefDescription(String value)](#setBriefDescription-java.lang.String-) | 获取或设置正在记录的活动的简要描述。 |
| [setCategories(String[] value)](#setCategories-java.lang.String---) | 包含消息对象的关键字或类别。 |
| [setCompanies(String[] value)](#setCompanies-java.lang.String---) | 包含与项目关联的公司的名称。 |
| [setDescription(String value)](#setDescription-java.lang.String-) | 获取或设置正在记录的活动的描述。 |
| [setDocumentStatus(int value)](#setDocumentStatus-int-) | 获取或设置文档的状态。 |
| [setEndTime(Date value)](#setEndTime-java.util.Date-) | 获取或设置活动结束的时间。 |
| [setFlags(int value)](#setFlags-int-) | 获取或设置包含关于 Journal 对象元数据的标志。 |
| [setMessageClass(String value)](#setMessageClass-java.lang.String-) | 获取区分大小写的字符串，用于标识发送者定义的邮件类，例如 IPM.Note。 |
| [setMessageFlags(long flags)](#setMessageFlags-long-) | 设置消息标志。 |
| [setMileage(String value)](#setMileage-java.lang.String-) | 包含与项关联的里程信息。 |
| [setNamedPropertyMapping(MapiNamedPropertyMappingStorage value)](#setNamedPropertyMapping-com.aspose.email.MapiNamedPropertyMappingStorage-) | 设置已命名属性的映射。 |
| [setProperty(MapiProperty value)](#setProperty-com.aspose.email.MapiProperty-) | 设置属性。 |
| [setProperty(PropertyDescriptor pd, Object value)](#setProperty-com.aspose.email.PropertyDescriptor-java.lang.Object-) | 设置 MAPI 属性。 |
| [setRecipients(MapiRecipientCollection value)](#setRecipients-com.aspose.email.MapiRecipientCollection-) | 获取消息的收件人。 |
| [setSensitivity(int value)](#setSensitivity-int-) | 获取敏感度。 |
| [setStartTime(Date value)](#setStartTime-java.util.Date-) | 获取或设置活动开始的时间。 |
| [setSubject(String value)](#setSubject-java.lang.String-) | 获取或设置消息的主题。 |
| [toString()](#toString--) |  |
| [tryGetPropertyData(long tag)](#tryGetPropertyData-long-) | 尝试使用指定的标签键获取属性数据。 |
| [tryGetPropertyDateTime(long tag, Date[] value)](#tryGetPropertyDateTime-long-java.util.Date---) | 获取指定属性的值，类型为 DateTime。 |
| [tryGetPropertyInt32(long tag, int[] value)](#tryGetPropertyInt32-long-int---) | 获取指定属性的值，类型为 Int32。 |
| [tryGetPropertyLong(long tag, long[] value)](#tryGetPropertyLong-long-long---) | 获取指定属性的值，类型为 Long。 |
| [tryGetPropertyString(long tag)](#tryGetPropertyString-long-) | 尝试使用指定标签获取属性数据为字符串。 |
| [tryGetPropertyString(long tag, int codepage)](#tryGetPropertyString-long-int-) | 尝试使用指定标签和代码页获取属性数据为字符串。 |
| [tryGetPropertyString(long tag, String[] value)](#tryGetPropertyString-long-java.lang.String---) | 获取指定属性的值，类型为 String。 |
| [tryGetPropertyString(long tag, String[] value, int codepage)](#tryGetPropertyString-long-java.lang.String---int-) | 获取指定属性的值，类型为 String。 |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### MapiJournal() {#MapiJournal--}
```
public MapiJournal()
```


初始化 [MapiJournal](../../com.aspose.email/mapijournal) 类的新实例。

### MapiJournal(String subject, String body, String description, String briefDescription) {#MapiJournal-java.lang.String-java.lang.String-java.lang.String-java.lang.String-}
```
public MapiJournal(String subject, String body, String description, String briefDescription)
```


初始化 [MapiJournal](../../com.aspose.email/mapijournal) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 主题 | java.lang.String | 主题。 |
| 正文 | java.lang.String | 邮件正文。 |
| 描述 | java.lang.String | 描述。 |
| briefDescription | java.lang.String | 简要描述。 |

### close() {#close--}
```
public void close()
```




### createMapiNode(String key) {#createMapiNode-java.lang.String-}
```
public IMapiNode createMapiNode(String key)
```


创建 mapi 节点。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 键 | java.lang.String | 节点键。 |

**Returns:**
com.aspose.email.IMapiNode - IMapiNode 接口。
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
### getAttachments() {#getAttachments--}
```
public final MapiAttachmentCollection getAttachments()
```


获取消息中的附件。

值：附件集合。

**Returns:**
[MapiAttachmentCollection](../../com.aspose.email/mapiattachmentcollection)
### getBilling() {#getBilling--}
```
public final String getBilling()
```


包含与项目关联的计费信息。

**Returns:**
java.lang.String
### getBody() {#getBody--}
```
public String getBody()
```


获取消息文本。

值：表示邮件正文的字符串。

**Returns:**
java.lang.String
### getBodyHtml() {#getBodyHtml--}
```
public final String getBodyHtml()
```


获取消息的 BodyRtf (\\#getBodyRtf.getBodyRtf/\\#setBodyRtf(String).setBodyRtf(String))，如果存在则转换为 HTML，否则返回空字符串。

**Returns:**
java.lang.String
### getBodyRtf() {#getBodyRtf--}
```
public final String getBodyRtf()
```


获取或设置 RTF 格式的消息文本。

值：表示邮件正文 RTF 的字符串。

--------------------

设置值时，PR\_RTF\_COMPRESSED、PR\_RTF\_DECOMPRESSES、PR\_BODY 属性的值会被更新。被设置的字符串值必须为 RTF 格式。因此，如果需要以 HTML 格式设置值，必须先根据 RTF 扩展规范将该值编码为 RTF。要快速以 HTML 或纯文本格式设置邮件正文内容，请使用 SetBodyContent 方法。设置 null 值或空字符串时，BodyRtf 和 Body 属性的值会被设为 null。

**Returns:**
java.lang.String
### getBodyType() {#getBodyType--}
```
public final int getBodyType()
```


获取正文的类型。

值：正文的类型。

**Returns:**
int
### getBriefDescription() {#getBriefDescription--}
```
public final String getBriefDescription()
```


获取或设置正在记录的活动的简要描述。

值：表示活动的字符串。

**Returns:**
java.lang.String
### getCategories() {#getCategories--}
```
public final String[] getCategories()
```


包含消息对象的关键字或类别。

**Returns:**
java.lang.String[]
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCodePage() {#getCodePage--}
```
public int getCodePage()
```


获取代码页。

值：代码页。

**Returns:**
int
### getCompanies() {#getCompanies--}
```
public final String[] getCompanies()
```


包含与项目关联的公司的名称。

**Returns:**
java.lang.String[]
### getDescription() {#getDescription--}
```
public final String getDescription()
```


获取或设置正在记录的活动的描述。

值：表示活动的字符串。

**Returns:**
java.lang.String
### getDocumentStatus() {#getDocumentStatus--}
```
public final int getDocumentStatus()
```


获取或设置文档的状态。

值：文档状态。

**Returns:**
int
### getDuration() {#getDuration--}
```
public final double getDuration()
```


获取活动的持续时间。

值：表示活动持续时间的值。

**Returns:**
double
### getEndTime() {#getEndTime--}
```
public final Date getEndTime()
```


获取或设置活动结束的时间。

**Returns:**
java.util.Date
### getFlags() {#getFlags--}
```
public final int getFlags()
```


获取或设置包含关于 Journal 对象元数据的标志。

值：日志标志。

**Returns:**
int
### getItemId() {#getItemId--}
```
public String getItemId()
```


该项 ID 用于服务器。

**Returns:**
java.lang.String
### getMessageClass() {#getMessageClass--}
```
public final String getMessageClass()
```


获取区分大小写的字符串，用于标识发送者定义的消息类，例如 IPM.Note。消息类指定消息的类型、用途或内容。

值：表示消息类的字符串。

**Returns:**
java.lang.String
### getMileage() {#getMileage--}
```
public final String getMileage()
```


包含与项关联的里程信息。

**Returns:**
java.lang.String
### getNamedProperties() {#getNamedProperties--}
```
public final MapiPropertyCollection getNamedProperties()
```


获取消息的命名属性。

值：已命名属性的集合。

**Returns:**
[MapiPropertyCollection](../../com.aspose.email/mapipropertycollection)
### getNamedPropertyMapping() {#getNamedPropertyMapping--}
```
public final MapiNamedPropertyMappingStorage getNamedPropertyMapping()
```


获取命名属性映射。

值：已命名属性映射。

**Returns:**
[MapiNamedPropertyMappingStorage](../../com.aspose.email/mapinamedpropertymappingstorage)
### getProperties() {#getProperties--}
```
public MapiPropertyCollection getProperties()
```


获取属性集合。

值：属性。

**Returns:**
[MapiPropertyCollection](../../com.aspose.email/mapipropertycollection)
### getProperty(PropertyDescriptor pd) {#getProperty-com.aspose.email.PropertyDescriptor-}
```
public MapiProperty getProperty(PropertyDescriptor pd)
```


通过属性描述符获取 MAPI 属性。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pd | [PropertyDescriptor](../../com.aspose.email/propertydescriptor) | 已查找属性的属性描述符 |

**Returns:**
[MapiProperty](../../com.aspose.email/mapiproperty) - Mapi property if it is found, otherwise null.
### getPropertyBoolean(long tag) {#getPropertyBoolean-long-}
```
public final Boolean getPropertyBoolean(long tag)
```


以 Boolean 类型获取由标签指定的属性值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |

**Returns:**
java.lang.Boolean - 属性的值。如果属性不存在，返回 NULL；否则，返回该值。
### getPropertyBytes(long tag) {#getPropertyBytes-long-}
```
public final byte[] getPropertyBytes(long tag)
```


获取由标签指定的属性的字符串值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |

**Returns:**
byte[] - 属性的值。如果属性不存在，返回 NULL；否则，返回该值。
### getPropertyDateTime(long key) {#getPropertyDateTime-long-}
```
public final Date getPropertyDateTime(long key)
```


以 DateTime 类型获取由标签指定的属性值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 键 | long | MAPI 属性标签。 |

**Returns:**
java.util.Date - 属性的值。如果属性不存在，返回 NULL；否则，返回该值。
### getPropertyInt32(long tag) {#getPropertyInt32-long-}
```
public final Integer getPropertyInt32(long tag)
```


获取由标签指定的属性的 int32 值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |

**Returns:**
java.lang.Integer - 属性的值。如果属性不存在，返回 NULL；否则，返回该值。
### getPropertyLong(long tag) {#getPropertyLong-long-}
```
public final Long getPropertyLong(long tag)
```


以 Long（int64）类型获取由标签指定的属性值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |

**Returns:**
java.lang.Long - 属性的值。如果属性不存在，返回 NULL；否则，返回该值。
### getPropertyShort(long tag) {#getPropertyShort-long-}
```
public final Short getPropertyShort(long tag)
```


以 Short 类型获取由标签指定的属性值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |

**Returns:**
java.lang.Short - 属性的值。如果属性不存在，返回 NULL；否则，返回该值。
### getPropertyStream() {#getPropertyStream--}
```
public final MapiPropertyStream getPropertyStream()
```


获取属性流。

值：属性流。

**Returns:**
[MapiPropertyStream](../../com.aspose.email/mapipropertystream)
### getPropertyString(long tag) {#getPropertyString-long-}
```
public final String getPropertyString(long tag)
```


获取由标签指定的属性的字符串值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |

**Returns:**
java.lang.String - 属性的值。如果属性不存在，返回 NULL；否则，返回该值。
### getPropertyString(long tag, int codepage) {#getPropertyString-long-int-}
```
public final String getPropertyString(long tag, int codepage)
```


获取由标签指定的属性的字符串值。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |
| 代码页 | int | 用于获取字符串值的指定代码页。 |

**Returns:**
java.lang.String - 属性的值。如果属性不存在，返回 NULL；否则，返回该值。
### getRecipients() {#getRecipients--}
```
public final MapiRecipientCollection getRecipients()
```


获取消息的收件人。

值：收件人集合。

**Returns:**
[MapiRecipientCollection](../../com.aspose.email/mapirecipientcollection)
### getSensitivity() {#getSensitivity--}
```
public final int getSensitivity()
```


获取敏感度。

值：敏感度。

**Returns:**
int
### getStartTime() {#getStartTime--}
```
public final Date getStartTime()
```


获取或设置活动开始的时间。

**Returns:**
java.util.Date
### getSubStorages() {#getSubStorages--}
```
public final MapiPropertyCollection getSubStorages()
```


获取子存储。

值：子存储。

**Returns:**
[MapiPropertyCollection](../../com.aspose.email/mapipropertycollection)
### getSubject() {#getSubject--}
```
public final String getSubject()
```


获取或设置消息的主题。

值：表示邮件主题的字符串。

--------------------

设置值时，SubjectPrefix（PR\_SUBJECT\_PREFIX）和 NormalizedSubject（PR\_NORMALIZED\_SUBJECT）属性的值也会被更新。如果 Subject 没有前缀，SubjectPrefix 属性的值将设为 null。设置 null 值或空字符串时，Subject、SubjectPrefix、NormalizedSubject 属性的值都将设为 null。

**Returns:**
java.lang.String
### getSubjectPrefix() {#getSubjectPrefix--}
```
public final String getSubjectPrefix()
```


获取主题前缀，通常指示对消息的某些操作，例如转发的 "FW: "。

值：表示主题前缀的字符串。

**Returns:**
java.lang.String
### getSupportedType() {#getSupportedType--}
```
public final int getSupportedType()
```


获取支持的项目类型。

值： [MapiItemType](../../com.aspose.email/mapiitemtype)。

**Returns:**
int
### getUnderlyingMessage() {#getUnderlyingMessage--}
```
public final MapiMessage getUnderlyingMessage()
```


检索底层的 MapiMessage 对象。

**Returns:**
[MapiMessage](../../com.aspose.email/mapimessage) - The [MapiMessage](../../com.aspose.email/mapimessage) object.

检索来自 MapiJournal 对象的底层 MAPI 消息并打印其消息类。

```

 // Retrieve the underlying MAPI message from the MapiJournal object
 MapiMessage msg = mapiJournal.getUnderlyingMessage();

 // Print out the message class of the MAPI message
 // Will output "IPM.Activity"
 System.out.println(msg.getMessageClass());
 
```
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isStoreUnicodeOk() {#isStoreUnicodeOk--}
```
public final boolean isStoreUnicodeOk()
```


确定字符串属性是否为 Unicode 编码。

**Returns:**
boolean - 如果字符串属性为 Unicode 编码，则为 True。
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### removeProperty(long tag) {#removeProperty-long-}
```
public final void removeProperty(long tag)
```


提供正确地从所有集合中删除属性。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MapiProperty 的标签。 |

### save(OutputStream stream) {#save-java.io.OutputStream-}
```
public final void save(OutputStream stream)
```


保存指定的流。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| stream | java.io.OutputStream | 该流。 |

### save(String fileName) {#save-java.lang.String-}
```
public final void save(String fileName)
```


保存指定的文件名。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileName | java.lang.String | 文件名。 |

### setBilling(String value) {#setBilling-java.lang.String-}
```
public final void setBilling(String value)
```


包含与项目关联的计费信息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setBody(String value) {#setBody-java.lang.String-}
```
public void setBody(String value)
```


获取消息文本。

值：表示邮件正文的字符串。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setBodyContent(String content, int contentType) {#setBodyContent-java.lang.String-int-}
```
public void setBodyContent(String content, int contentType)
```


设置正文的内容。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| content | java.lang.String | 内容。 |
|  | contentType | int | 内容的类型。 |

--------------------

它用于在 RTF、HTML 或纯文本格式中设置正文消息的内容。设置值时，PR\_RTF\_COMPRESSED、PR\_RTF\_DECOMPRESSES、PR\_BODY 属性的值也会被更新。注意，在设置 HTML 格式的值后，BodyRtf 属性返回在 RTF 中编码的值。 |

### setBodyContent(String content, int contentType, boolean compression) {#setBodyContent-java.lang.String-int-boolean-}
```
public void setBodyContent(String content, int contentType, boolean compression)
```


设置正文的内容。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| content | java.lang.String | 内容。 |
| contentType | int | 内容的类型。 |
|  | 压缩 | boolean | 指定内容应被压缩。 |

--------------------

它用于在 RTF、HTML 或纯文本格式中设置正文消息的内容。设置值时，PR\_RTF\_COMPRESSED、PR\_RTF\_DECOMPRESSES、PR\_BODY 属性的值也会被更新。注意，在设置 HTML 格式的值后，BodyRtf 属性返回在 RTF 中编码的值。 |

### setBodyRtf(String value) {#setBodyRtf-java.lang.String-}
```
public final void setBodyRtf(String value)
```


获取或设置 RTF 格式的消息文本。

值：表示邮件正文 RTF 的字符串。

--------------------

设置值时，PR\_RTF\_COMPRESSED、PR\_RTF\_DECOMPRESSES、PR\_BODY 属性的值会被更新。被设置的字符串值必须为 RTF 格式。因此，如果需要以 HTML 格式设置值，必须先根据 RTF 扩展规范将该值编码为 RTF。要快速以 HTML 或纯文本格式设置邮件正文内容，请使用 SetBodyContent 方法。设置 null 值或空字符串时，BodyRtf 和 Body 属性的值会被设为 null。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setBodyRtf(String value, boolean compression) {#setBodyRtf-java.lang.String-boolean-}
```
public final void setBodyRtf(String value, boolean compression)
```


获取或设置 RTF 格式的消息文本。

值：表示邮件正文 RTF 的字符串。

--------------------

设置值时，PR\_RTF\_COMPRESSED、PR\_RTF\_DECOMPRESSES、PR\_BODY 属性的值会被更新。被设置的字符串值必须为 RTF 格式。因此，如果需要以 HTML 格式设置值，必须先根据 RTF 扩展规范将该值编码为 RTF。要快速以 HTML 或纯文本格式设置邮件正文内容，请使用 SetBodyContent 方法。设置 null 值或空字符串时，BodyRtf 和 Body 属性的值会被设为 null。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |
| 压缩 | boolean | 指定内容应被压缩。 |

### setBriefDescription(String value) {#setBriefDescription-java.lang.String-}
```
public final void setBriefDescription(String value)
```


获取或设置正在记录的活动的简要描述。

值：表示活动的字符串。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setCategories(String[] value) {#setCategories-java.lang.String---}
```
public final void setCategories(String[] value)
```


包含消息对象的关键字或类别。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String[] |  |

### setCompanies(String[] value) {#setCompanies-java.lang.String---}
```
public final void setCompanies(String[] value)
```


包含与项目关联的公司的名称。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String[] |  |

### setDescription(String value) {#setDescription-java.lang.String-}
```
public final void setDescription(String value)
```


获取或设置正在记录的活动的描述。

值：表示活动的字符串。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setDocumentStatus(int value) {#setDocumentStatus-int-}
```
public final void setDocumentStatus(int value)
```


获取或设置文档的状态。

值：文档状态。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setEndTime(Date value) {#setEndTime-java.util.Date-}
```
public final void setEndTime(Date value)
```


获取或设置活动结束的时间。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.util.Date |  |

### setFlags(int value) {#setFlags-int-}
```
public final void setFlags(int value)
```


获取或设置包含关于 Journal 对象元数据的标志。

值：日志标志。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setMessageClass(String value) {#setMessageClass-java.lang.String-}
```
public final void setMessageClass(String value)
```


获取区分大小写的字符串，用于标识发送者定义的消息类，例如 IPM.Note。消息类指定消息的类型、用途或内容。

值：表示消息类的字符串。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setMessageFlags(long flags) {#setMessageFlags-long-}
```
public final void setMessageFlags(long flags)
```


设置消息标志。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 标志 | long | 消息标志。 |

### setMileage(String value) {#setMileage-java.lang.String-}
```
public final void setMileage(String value)
```


包含与项关联的里程信息。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setNamedPropertyMapping(MapiNamedPropertyMappingStorage value) {#setNamedPropertyMapping-com.aspose.email.MapiNamedPropertyMappingStorage-}
```
public final void setNamedPropertyMapping(MapiNamedPropertyMappingStorage value)
```


设置已命名属性的映射。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MapiNamedPropertyMappingStorage](../../com.aspose.email/mapinamedpropertymappingstorage) | MapiNamedPropertyMappingStorage。 |

### setProperty(MapiProperty value) {#setProperty-com.aspose.email.MapiProperty-}
```
public void setProperty(MapiProperty value)
```


设置属性。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MapiProperty](../../com.aspose.email/mapiproperty) | 属性。 |

### setProperty(PropertyDescriptor pd, Object value) {#setProperty-com.aspose.email.PropertyDescriptor-java.lang.Object-}
```
public void setProperty(PropertyDescriptor pd, Object value)
```


设置 MAPI 属性。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| pd | [PropertyDescriptor](../../com.aspose.email/propertydescriptor) | 属性描述符。 |
| value | java.lang.Object | 属性数据。 |

### setRecipients(MapiRecipientCollection value) {#setRecipients-com.aspose.email.MapiRecipientCollection-}
```
public final void setRecipients(MapiRecipientCollection value)
```


获取消息的收件人。

值：收件人集合。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | [MapiRecipientCollection](../../com.aspose.email/mapirecipientcollection) |  |

### setSensitivity(int value) {#setSensitivity-int-}
```
public final void setSensitivity(int value)
```


获取敏感度。

值：敏感度。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setStartTime(Date value) {#setStartTime-java.util.Date-}
```
public final void setStartTime(Date value)
```


获取或设置活动开始的时间。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.util.Date |  |

### setSubject(String value) {#setSubject-java.lang.String-}
```
public final void setSubject(String value)
```


获取或设置消息的主题。

值：表示邮件主题的字符串。

--------------------

设置值时，SubjectPrefix（PR\_SUBJECT\_PREFIX）和 NormalizedSubject（PR\_NORMALIZED\_SUBJECT）属性的值也会被更新。如果 Subject 没有前缀，SubjectPrefix 属性的值将设为 null。设置 null 值或空字符串时，Subject、SubjectPrefix、NormalizedSubject 属性的值都将设为 null。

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
### tryGetPropertyData(long tag) {#tryGetPropertyData-long-}
```
public final byte[] tryGetPropertyData(long tag)
```


尝试使用指定的标签键获取属性数据。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | 标签键。 |

**Returns:**
byte[] - 属性数据。
### tryGetPropertyDateTime(long tag, Date[] value) {#tryGetPropertyDateTime-long-java.util.Date---}
```
public final boolean tryGetPropertyDateTime(long tag, Date[] value)
```


获取指定属性的值，类型为 DateTime。返回值指示操作是否成功。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |
| value | java.util.Date[] | 当此方法返回时，包含指定属性的值（如果属性存在）。此参数以未初始化状态传递。 |

**Returns:**
boolean - 如果 s 成功转换则为 true；否则为 false。
### tryGetPropertyInt32(long tag, int[] value) {#tryGetPropertyInt32-long-int---}
```
public final boolean tryGetPropertyInt32(long tag, int[] value)
```


获取指定属性的值，类型为 Int32。返回值指示操作是否成功。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |
| value | int[] | 当此方法返回时，包含指定属性的值（如果属性存在）。此参数以未初始化状态传递。 |

**Returns:**
boolean - 如果 s 成功转换则为 true；否则为 false。
### tryGetPropertyLong(long tag, long[] value) {#tryGetPropertyLong-long-long---}
```
public final boolean tryGetPropertyLong(long tag, long[] value)
```


获取指定属性的值，类型为 Long。返回值指示操作是否成功。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |
| value | long[] | 当此方法返回时，包含指定属性的值（如果属性存在）。此参数以未初始化状态传递。 |

**Returns:**
boolean - 如果 s 成功转换则为 true；否则为 false。
### tryGetPropertyString(long tag) {#tryGetPropertyString-long-}
```
public final String tryGetPropertyString(long tag)
```


尝试使用指定标签获取属性数据为字符串。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | 属性标签键。 |

**Returns:**
java.lang.String - 包含属性数据内容的字符串。
### tryGetPropertyString(long tag, int codepage) {#tryGetPropertyString-long-int-}
```
public final String tryGetPropertyString(long tag, int codepage)
```


尝试使用指定标签和代码页获取属性数据为字符串。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | 属性标签键。 |
| 代码页 | int | 代码页。 |

**Returns:**
java.lang.String - 包含属性数据内容的字符串。
### tryGetPropertyString(long tag, String[] value) {#tryGetPropertyString-long-java.lang.String---}
```
public final boolean tryGetPropertyString(long tag, String[] value)
```


获取指定属性的值，类型为 String。返回值指示操作是否成功。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |
| value | java.lang.String[] | 当此方法返回时，包含指定属性的值（如果属性存在）。此参数以未初始化状态传递。 |

**Returns:**
boolean - 如果 s 成功转换则为 true；否则为 false。
### tryGetPropertyString(long tag, String[] value, int codepage) {#tryGetPropertyString-long-java.lang.String---int-}
```
public final boolean tryGetPropertyString(long tag, String[] value, int codepage)
```


获取指定属性的值，类型为 String。返回值指示操作是否成功。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tag | long | MAPI 属性标签。 |
| value | java.lang.String[] | 当此方法返回时，包含指定属性的值（如果属性存在）。此参数以未初始化状态传递。 |
| 代码页 | int | 用于获取字符串值的指定代码页。 |

**Returns:**
boolean - 如果 s 成功转换则为 true；否则为 false。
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

