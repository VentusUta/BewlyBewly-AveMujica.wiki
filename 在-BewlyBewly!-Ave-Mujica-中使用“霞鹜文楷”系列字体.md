## 准备工作

您需要确保以下字体在您的电脑中已安装：

- [霞鹜文楷 GB](https://github.com/lxgw/LxgwWenkaiGB/releases/latest)
  - 此字体拥有 Light、Regular、Medium 三个字重版本，请全部安装。
- [霞鹜臻楷 GB](https://github.com/lxgw/LxgwZhenKai/releases/latest)

请务必**完整安装**以上两个字体，否则字体粗细可能显得突兀。

请勿安装 Mono（等宽）版本，它们和下面的代码不匹配。

## 进行设置

请启用设置 - 外观 - 自定义 CSS，并在其中加入以下代码：

```css
@font-face {
    font-family: "WenKaiZhenKai";
    font-weight: 300;
    src: local("LXGW WenKai GB Light");
}

@font-face {
    font-family: "WenKaiZhenKai";
    font-weight: 400;
    src: local("LXGW WenKai GB");
}

@font-face {
    font-family: "WenKaiZhenKai";
    font-weight: 500;
    src: local("LXGW WenKai GB Medium");
}

@font-face {
    font-family: "WenKaiZhenKai";
    font-weight: 600;
    src: local("LXGW ZhenKai GB");
}
```

接下来，请进入常规 - 语言和字体 - 自定义字体，选择“自定义”，输入以下内容：

```css
bilifont, Cantarell-BewlyInternalResource, WenKaiZhenKai
```

请勿移除最开头的 `bilifont`，它是 bilibili 的图标字体，移除可能导致部分页面图标不显示。

此时，您已可正常使用“霞鹜文楷”系列字体。