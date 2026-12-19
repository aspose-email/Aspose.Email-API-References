---
title: "IMapiMessageItem"
second_title: "Aspose.Email for Java API 参考"
description: "Outlook 中所有消息项的基础接口"
type: docs
weight: 785
url: /zh/java/com.aspose.email/imapimessageitem/
---
```
public interface IMapiMessageItem
```

Outlook 中所有邮件项的基础接口
## 方法

| 方法 | 描述 |
| --- | --- |
| [getBody()](#getBody--) | 获取消息正文 |
| [getMessageClass()](#getMessageClass--) | 获取消息类 |
| [getSubject()](#getSubject--) | 获取消息主题 |
| [getSupportedType()](#getSupportedType--) | 获取支持的项目类型。 |
| [setBody(String value)](#setBody-java.lang.String-) | 获取消息正文 |
| [setSubject(String value)](#setSubject-java.lang.String-) | 获取消息主题 |
### getBody() {#getBody--}
```
public abstract String getBody()
```


获取消息正文

**Returns:**
java.lang.String
### getMessageClass() {#getMessageClass--}
```
public abstract String getMessageClass()
```


获取消息类

**Returns:**
java.lang.String
### getSubject() {#getSubject--}
```
public abstract String getSubject()
```


获取消息主题

**Returns:**
java.lang.String
### getSupportedType() {#getSupportedType--}
```
public abstract int getSupportedType()
```


获取支持的项目类型。

值： [MapiItemType](../../com.aspose.email/mapiitemtype)。

**Returns:**
int
### setBody(String value) {#setBody-java.lang.String-}
```
public abstract void setBody(String value)
```


获取消息正文

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setSubject(String value) {#setSubject-java.lang.String-}
```
public abstract void setSubject(String value)
```


获取消息主题

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

