# 安装 Microsoft Visual C++ 14.0

安装依赖时，你可能会遇到下图中的错误。

![依赖安装报错](../images/error.png)

仔细查看报错信息，可以看到系统缺少 C++ 编译工具。书中用到的一些软件包需要这些工具。

![缺少 C++ 编译工具的提示](../images/error1.png)

要避免这个错误，可以按照 [Conda 指南](README.cn.md) 使用 Conda 安装软件包，也可以单独安装 Visual C++。

打开 [Visual Studio 生成工具下载页](https://visualstudio.microsoft.com/visual-cpp-build-tools/)，点击“下载生成工具”（*Download Build Tools*）。

![下载生成工具](../images/build_tools_1.png)

运行下载好的程序，点击“继续”（*Continue*）。程序会下载一些小文件，为安装程序做好准备。

![准备安装程序](../images/build_tools_2.png)

准备完成后，安装程序会列出可下载和安装的组件。

这里我们只需要 C++。选择“使用 C++ 的桌面开发”（*Desktop development with C++*），查看所需组件的列表。

![选择使用 C++ 的桌面开发](../images/build_tools_3.png)

此时会看到几个组件已自动勾选。点击“安装”（*Install*），即可安装配置环境所需的组件。

![安装选中的组件](../images/build_tools_4.png)
