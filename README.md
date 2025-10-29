## 思维导航

* [前言](#_label0)
* [Avalonia介绍](#_label1)
* [可用控件](#_label2)
* [项目源代码](#_label3)
* [控件使用](#_label4)
* [可用控件演示](#_label5)
* [项目源码地址](#_label6)
* [优秀项目和框架精选](#_label7)

## 前言

今天大姚给大家分享一个开源免费（MIT license）、轻量级的 Avalonia UI 控件库：Aura.UI。可供大家学习、参考与借鉴使用。

![image](https://img2024.cnblogs.com/blog/1336199/202510/1336199-20251029202248372-1883202022.png)

:[悠兔机场](https://xinnongbo.com)

## Avalonia介绍

Avalonia是一个强大的框架，使开发人员能够使用.NET创建跨平台应用程序。它使用自己的渲染引擎绘制UI控件，确保在Windows、macOS、Linux、Android、iOS和WebAssembly等不同平台上具有一致的外观和行为。这意味着开发人员可以共享他们的UI代码，并在不同的目标平台上保持统一的外观和感觉。

## 可用控件

* FloatingButtonBar（浮动按钮栏）
* ModernSlider（现代滑块）
* ProgressRing（进度环）
* GroupBox（分组框）
* CardCollection（卡片集合）
* AuraTabView（Aura标签视图）
* NavigationView（导航视图）
* Ribbon（功能区）
* ContentDialog（内容对话框）
* MessageDialog（消息对话框）
* BlurryImage（模糊图像）
* Badge（徽章）
* RadialSlider（径向滑块）

## 项目源代码

![image](https://img2024.cnblogs.com/blog/1336199/202510/1336199-20251029202302174-1540490298.png)

## 控件使用

### 安装 NuGet 包

**UI核心包：**

```
dotnet add package Aura.UI --version 0.1.4.2
```

**样式包:**

```
dotnet add package Aura.UI.FluentTheme --version 0.1.4.2
```

### Fluent 主题样式设置

```
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"             x:Class="YourApp.App">         />      />    
```

## 可用控件演示

设置`Aura.UI.Gallery.NetCore`为启动项目，运行查看效果：

![image](https://img2024.cnblogs.com/blog/1336199/202510/1336199-20251029202322145-2066324948.png)

![image](https://img2024.cnblogs.com/blog/1336199/202510/1336199-20251029202248372-1883202022.png)

![image](https://img2024.cnblogs.com/blog/1336199/202510/1336199-20251029202333813-1771023678.png)

![image](https://img2024.cnblogs.com/blog/1336199/202510/1336199-20251029202342682-480011578.png)

![image](https://img2024.cnblogs.com/blog/1336199/202510/1336199-20251029202348598-909408248.png)

![image](https://img2024.cnblogs.com/blog/1336199/202510/1336199-20251029202355564-712725674.png)

![image](https://img2024.cnblogs.com/blog/1336199/202510/1336199-20251029202404536-1891193121.png)

![image](https://img2024.cnblogs.com/blog/1336199/202510/1336199-20251029202412124-382928492.png)

![image](https://img2024.cnblogs.com/blog/1336199/202510/1336199-20251029202418088-1325264925.png)

![image](https://img2024.cnblogs.com/blog/1336199/202510/1336199-20251029202424717-1700422622.png)

## 项目源码地址

更多项目实用功能和特性欢迎前往项目开源地址查看👀，别忘了给项目一个Star支持💖。

* **GitHub开源地址：**[https://github.com/PieroCastillo/Aura.UI](https://github.com)

## 优秀项目和框架精选

该项目已收录到C#/.NET/.NET Core优秀项目和框架精选中，关注优秀项目和框架精选能让你及时了解C#、.NET和.NET Core领域的最新动态和最佳实践，提高开发工作效率和质量。坑已挖，欢迎大家踊跃提交PR推荐或自荐（**让优秀的项目和框架不被埋没🤞**）。

* **GitHub开源地址：**[https://github.com/YSGStudyHards/DotNetGuide/blob/main/docs/DotNet/DotNetProjectPicks.md](https://github.com)
* **Gitee开源地址：**[https://gitee.com/ysgdaydayup/DotNetGuide/blob/main/docs/DotNet/DotNetProjectPicks.md](https://github.com)
