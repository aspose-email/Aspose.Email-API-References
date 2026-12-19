---
title: "ReferenceAttachmentOptions"
second_title: "Aspose.Email for Java API 参考"
description: "表示向 MAPI 消息添加引用附件的配置选项。"
type: docs
weight: 623
url: /zh/java/com.aspose.email/referenceattachmentoptions/
---

**Inheritance:**
java.lang.Object
```
public class ReferenceAttachmentOptions
```

表示向 MAPI 消息添加引用附件的配置选项。
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [ReferenceAttachmentOptions(String sharedLink, String url, String providerName)](#ReferenceAttachmentOptions-java.lang.String-java.lang.String-java.lang.String-) | 使用指定的共享链接、URL 和提供程序名称初始化 [ReferenceAttachmentOptions](../../com.aspose.email/referenceattachmentoptions) 类的新实例。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getOriginalPermissionType()](#getOriginalPermissionType--) | 获取或设置引用附件的原始权限类型。 |
| [getPermissionType()](#getPermissionType--) | 获取或设置引用附件的权限类型。 |
| [getPreviewUrl()](#getPreviewUrl--) | 获取或设置引用附件的预览 URL。 |
| [getProviderEndpointUrl()](#getProviderEndpointUrl--) | 获取或设置提供程序端点 URL。 |
| [getProviderName()](#getProviderName--) | 获取或设置引用附件的提供程序名称。 |
| [getSharedLink()](#getSharedLink--) | 获取或设置引用附件的共享链接。 |
| [getThumbnailUrl()](#getThumbnailUrl--) | 获取或设置引用附件的缩略图 URL。 |
| [getUrl()](#getUrl--) | 获取或设置访问引用附件的直接 URL。 |
| [hashCode()](#hashCode--) |  |
| [isFolder()](#isFolder--) | 获取或设置一个值，指示引用附件是否为文件夹。 |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setFolder(boolean value)](#setFolder-boolean-) | 获取或设置一个值，指示引用附件是否为文件夹。 |
| [setOriginalPermissionType(int value)](#setOriginalPermissionType-int-) | 获取或设置引用附件的原始权限类型。 |
| [setPermissionType(int value)](#setPermissionType-int-) | 获取或设置引用附件的权限类型。 |
| [setPreviewUrl(String value)](#setPreviewUrl-java.lang.String-) | 获取或设置引用附件的预览 URL。 |
| [setProviderEndpointUrl(String value)](#setProviderEndpointUrl-java.lang.String-) | 获取或设置提供程序端点 URL。 |
| [setProviderName(String value)](#setProviderName-java.lang.String-) | 获取或设置引用附件的提供程序名称。 |
| [setSharedLink(String value)](#setSharedLink-java.lang.String-) | 获取或设置引用附件的共享链接。 |
| [setThumbnailUrl(String value)](#setThumbnailUrl-java.lang.String-) | 获取或设置引用附件的缩略图 URL。 |
| [setUrl(String value)](#setUrl-java.lang.String-) | 获取或设置访问引用附件的直接 URL。 |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ReferenceAttachmentOptions(String sharedLink, String url, String providerName) {#ReferenceAttachmentOptions-java.lang.String-java.lang.String-java.lang.String-}
```
public ReferenceAttachmentOptions(String sharedLink, String url, String providerName)
```


使用指定的共享链接、URL 和提供程序名称初始化 [ReferenceAttachmentOptions](../../com.aspose.email/referenceattachmentoptions) 类的新实例。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sharedLink | java.lang.String | 引用附件的共享链接。 |
| url | java.lang.String | 访问引用附件的直接 URL。 |
| providerName | java.lang.String | 引用附件的提供程序名称。 |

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
### getOriginalPermissionType() {#getOriginalPermissionType--}
```
public final int getOriginalPermissionType()
```


获取或设置引用附件的原始权限类型。用于指定在任何修改之前的原始权限级别。默认值为  **None**。

**Returns:**
int
### getPermissionType() {#getPermissionType--}
```
public final int getPermissionType()
```


获取或设置引用附件的权限类型。指示授予的访问级别。默认值为  **AnyoneCanEdit**。

**Returns:**
int
### getPreviewUrl() {#getPreviewUrl--}
```
public final String getPreviewUrl()
```


获取或设置引用附件的预览 URL。若提供程序支持，此 URL 可用于生成资源的预览。默认值为  **Empty**。

**Returns:**
java.lang.String
### getProviderEndpointUrl() {#getProviderEndpointUrl--}
```
public final String getProviderEndpointUrl()
```


获取或设置提供程序端点 URL。通常用于指定云提供程序 API 的基础 URL。默认值为  **Empty**。

**Returns:**
java.lang.String
### getProviderName() {#getProviderName--}
```
public final String getProviderName()
```


获取或设置引用附件的提供程序名称。例如包括 "GoogleDrive"、"OneDrive" 等。

**Returns:**
java.lang.String
### getSharedLink() {#getSharedLink--}
```
public final String getSharedLink()
```


获取或设置引用附件的共享链接。这是指向共享资源的 URL，例如云存储提供程序上的文件。

**Returns:**
java.lang.String
### getThumbnailUrl() {#getThumbnailUrl--}
```
public final String getThumbnailUrl()
```


获取或设置引用附件的缩略图 URL。该 URL 指向资源的缩略图图像，以进行可视化表示。默认值为  **Empty**。

**Returns:**
java.lang.String
### getUrl() {#getUrl--}
```
public final String getUrl()
```


获取或设置访问引用附件的直接 URL。这可能指向提供程序界面中的特定资源。

**Returns:**
java.lang.String
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isFolder() {#isFolder--}
```
public final boolean isFolder()
```


获取或设置一个值，指示引用附件是否为文件夹。默认值为 **false** 。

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




### setFolder(boolean value) {#setFolder-boolean-}
```
public final void setFolder(boolean value)
```


获取或设置一个值，指示引用附件是否为文件夹。默认值为 **false** 。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | boolean |  |

### setOriginalPermissionType(int value) {#setOriginalPermissionType-int-}
```
public final void setOriginalPermissionType(int value)
```


获取或设置引用附件的原始权限类型。用于指定在任何修改之前的原始权限级别。默认值为  **None**。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setPermissionType(int value) {#setPermissionType-int-}
```
public final void setPermissionType(int value)
```


获取或设置引用附件的权限类型。指示授予的访问级别。默认值为  **AnyoneCanEdit**。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | int |  |

### setPreviewUrl(String value) {#setPreviewUrl-java.lang.String-}
```
public final void setPreviewUrl(String value)
```


获取或设置引用附件的预览 URL。若提供程序支持，此 URL 可用于生成资源的预览。默认值为  **Empty**。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setProviderEndpointUrl(String value) {#setProviderEndpointUrl-java.lang.String-}
```
public final void setProviderEndpointUrl(String value)
```


获取或设置提供程序端点 URL。通常用于指定云提供程序 API 的基础 URL。默认值为  **Empty**。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setProviderName(String value) {#setProviderName-java.lang.String-}
```
public final void setProviderName(String value)
```


获取或设置引用附件的提供程序名称。例如包括 "GoogleDrive"、"OneDrive" 等。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setSharedLink(String value) {#setSharedLink-java.lang.String-}
```
public final void setSharedLink(String value)
```


获取或设置引用附件的共享链接。这是指向共享资源的 URL，例如云存储提供程序上的文件。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setThumbnailUrl(String value) {#setThumbnailUrl-java.lang.String-}
```
public final void setThumbnailUrl(String value)
```


获取或设置引用附件的缩略图 URL。该 URL 指向资源的缩略图图像，以进行可视化表示。默认值为  **Empty**。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | java.lang.String |  |

### setUrl(String value) {#setUrl-java.lang.String-}
```
public final void setUrl(String value)
```


获取或设置访问引用附件的直接 URL。这可能指向提供程序界面中的特定资源。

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

