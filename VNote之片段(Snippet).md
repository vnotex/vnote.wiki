# 1. VNote 1.10之Snippet片段
VNote `1.10`版本发布啦！`1.10`包含了很多重要的更新，带来了几个非常方便的功能。今天给大家介绍一下 **片段 (Snippet)** 功能。

## 1.1. 什么是片段
在我们写笔记的过程中，往往需要重复输入很多信息，特别是Markdown这种标记语言。例如针对C++高亮的代码块、插入一个颜色标记或者一个HTML注释等等。**片段** 就是为了方便这种重复输入而设计的。

![image.png](http://upload-images.jianshu.io/upload_images/1790862-425526c133537520.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 1.2. 片段在哪里
VNote中，在右侧`工具`窗口中进行管理，和`大纲`窗口并列。

![image.png](http://upload-images.jianshu.io/upload_images/1790862-ece3b765ed1d70fc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


在这个窗口里面，我们可以进行的操作包括：

1. 新建片段；
2. 打开片段文件夹；  
VNote在配置文件夹里面使用一个子文件夹`snippets`来存放所有的片段，并使用配置文件`snippet.json`进行管理。每一个片段对应一个文件。
3. 查看并编辑片段的信息；
4. 排序、删除片段；
5. 插入片段到编辑器中；

![image.png](http://upload-images.jianshu.io/upload_images/1790862-f42a623841dbb64a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 1.3. 片段是个啥
![image.png](http://upload-images.jianshu.io/upload_images/1790862-320423c9cb91b1ac.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


一个片段包含以下内容：

- 名字  
用于标识该片段的一个名字。在片段文件夹中，会有一个对应名字的文件。
- 类型  
纯文本或Html，当前只支持纯文本。
- 快捷键  
快捷键是26个字母中的一个，用于快速插入该片段。当然也可以不分配。
- 光标标记  
用于在`内容`中标记插入片段后光标位置的一个符号，只能在`内容`里面出现一次。
- 选择标记  
用于在`内容`中标记插入片段后插入前所选文本的一个符号，可以出现多次。即在插入片段后，所有的选择标记都会被替换成插入前所选择的文本。
- 内容  
片段的内容，在插入片段时会被插入到光标所在位置。

## 1.4. 片段怎么用
### 1.4.1. 双击应用
1. 编辑一个笔记；
2. 把光标放在合适的位置，或者选择指定的文本；
3. 在`工具`面板中的`片段`列表里面，双击对应的片段以应用片段；
4. 此时该片段会插入在当前光标所在位置；

### 1.4.2. 快捷键
可以通过**舰长模式**来使用片段的快捷键来快速插入一个片段。在编辑模式中，通过`Ctrl+E S`来激活片段功能，此时会提示所有定义了快捷键的片段，按照提示的快捷键，按下指定按键以应用该片段。

![image.png](http://upload-images.jianshu.io/upload_images/1790862-c07b7c41ce9f1026.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 1.5. 例子来仨
### 1.5.1. 插入CPP代码块
定义片段如下：

![_1511100393_29362.png](http://upload-images.jianshu.io/upload_images/1790862-3fe3008e759a116c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


插入片段后如下（光标会停留在第64行）：

![image.png](http://upload-images.jianshu.io/upload_images/1790862-b0407dba14eff5db.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


### 1.5.2. 注释所选文字
定义片段如下：

![image.png](http://upload-images.jianshu.io/upload_images/1790862-4139d1b4b536a98e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


选定要注释的文本，如下：

![image.png](http://upload-images.jianshu.io/upload_images/1790862-eeca9705413f96f2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


通过快捷键激活片段模式：

![image.png](http://upload-images.jianshu.io/upload_images/1790862-fe67463b360b004f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


按`h`应用该片段：

![image.png](http://upload-images.jianshu.io/upload_images/1790862-07b62526cec60884.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


### 1.5.3. 标记颜色
定义片段如下：

![image.png](http://upload-images.jianshu.io/upload_images/1790862-169d8950779f6523.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)