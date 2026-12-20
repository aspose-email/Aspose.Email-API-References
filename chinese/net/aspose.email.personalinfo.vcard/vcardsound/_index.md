---
title: "类 VCardSound"
second_title: "Aspose.Email 的 .NET API 参考"
description: "Aspose.Email.PersonalInfo.VCard.VCardSound 类。表示 vCard 的声音属性，通常保存联系人的姓名发音。"
type: docs
weight: 18760
url: /zh/net/aspose.email.personalinfo.vcard/vcardsound/
---
## VCardSound class

表示 vCard 的声音属性，通常保存联系人的姓名发音。

```csharp
public sealed class VCardSound
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [VCardSound](vcardsound/)() | 使用无音频初始化 `VCardSound` 类的新实例。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [Data](../../aspose.email.personalinfo.vcard/vcardsound/data/) { get; set; } | 获取或设置嵌入在 vCard 中的音频数据。 |
| [SoundType](../../aspose.email.personalinfo.vcard/vcardsound/soundtype/) { get; set; } | 获取或设置声音的音频格式。 |
| [Uri](../../aspose.email.personalinfo.vcard/vcardsound/uri/) { get; set; } | 获取或设置音频存储的地址。 |
| [ValueLocation](../../aspose.email.personalinfo.vcard/vcardsound/valuelocation/) { get; set; } | 获取或设置音频是存储在 vCard 中还是引用自 vCard。 |

## 备注

联系人的声音存储在 [`Sound`](../vcardexplanatoryinfo/sound/) 中。

音频要么嵌入在 vCard 中，此时位于 [`Data`](./data/)，要么放在外部并由 [`Uri`](./uri/) 指向。[`ValueLocation`](./valuelocation/) 指示适用哪种情况。

## 示例

[C#]

```csharp
var sound = new VCardSound();
sound.SoundType = VCardSoundType.WAVE;
sound.ValueLocation = VCardValueLocation.INLINE;
sound.Data = File.ReadAllBytes("john-doe.wav");
```

### 另请参见

* namespace [Aspose.Email.PersonalInfo.VCard](../../aspose.email.personalinfo.vcard/)
* assembly [Aspose.Email](../../)


