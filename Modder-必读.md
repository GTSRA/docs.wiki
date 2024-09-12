> [!WARNING]
> 重要，开搞之前请先看一下注意事项！！

## 设置开发环境
> [!TIP]
> 不要像一开始的颂汐一样直接抄起记事本开始干（笑）

> [!IMPORTANT]
> 以下的所有工具都可以免费获取，切记不要被百度的广告骗了。

### InteliJ IDEA
在这里下载： https://www.jetbrains.com.cn/idea/download/ 
> 往下滑动就能看到免费的 Community Edition ，如果你有正在用的 IntelliJ IDEA Ultimate 也可以。

然后下载[Paradox Language Support](https://plugins.jetbrains.com/plugin/16825-paradox-language-support) 插件，你在 IDEA 的设置中也可以搜索这个名字安装插件。

安装完毕后，请转到`设置-语言与框架-Paradox Language Support`，点击 `Default Game Directories` 旁的 Configure，定位到你群星的安装目录。
以及把下面的`Preferred Locale`改成 `Simplified Chinese` 以隐藏缺少英文本地化文件的警告。

![](https://github.com/GTSRA/docs/blob/main/_assets/Idea_configuration.png)

### Visual Studio Code
在这里下载：https://code.visualstudio.com/
> 这个网站没有中文是正常的，假如你在下载到地方看到了任何的中文，那很有可能你已经（或是）将要被骗了。

下载和安装完成之后，在扩展中搜索 [CWTools](https://marketplace.visualstudio.com/items?itemName=tboby.cwtools-vscode) 然后安装。

扩展安装完成之后，请转到[设置 - 用户 - 扩展 - CWTools Configuration - Cache:Stellaris](vscode://settings/cwtools.cache.stellaris)，填入你群星的安装目录。
![](https://github.com/GTSRA/docs/blob/main/_assets/VScode_configuration.png)

### Git
> [!TIP]
> 只有你拥有对 Mod 仓库的写入权限时， Git 才是必要的。
安装 Git 或者 GitHub Desktop 都可以。
* [设置 Git](https://docs.github.com/zh/get-started/getting-started-with-git/set-up-git)
* [设置 GitHub Desktop](https://docs.github.com/zh/desktop/installing-and-authenticating-to-github-desktop/setting-up-github-desktop)


## 命名规范（草案）
* 任何文件:避免mod冲突，一律以gts_为前缀，gts_后面可以跟作者名/项目名，加载顺序问题可以再前面加0或者z：000_gts_
* common:如果你的项目包含大量新内容，建议新建一个txt，替换原版内容**必须**单独放在新的txt中，并加上_replace后缀
* events:替换原版事件**必须**单独放在新的txt中，并加上_replace后缀
* gfx/interface/sound:不要重名即可
* localisation: 你的mod围绕什么展开就用什么前缀，比如起源、领袖、国策、事件链
  * gts_civ（国策） gts_ap(遗珍) 如果你要围绕一个法令写一堆文案的话可以再开个gts_edict
  * gts_o(起源)>gts_i(领袖)>gts_evt(事件链)>gts_com(其他) 前者优先于后者，起源里有领袖的话，文件应该命名为gts_o
  * 原版本地化文本中的 :0 一类的数字是给它们自己翻译用的，并不需要。

## 典型流程
* 给你的mod想一个代号，这个代号一定要特殊，最好根据mod的主要内容来确定。
  mod的代号不要叫submod或者extension，没有特殊性，有导致mod冲突的风险。
  mod文件的命名格式  gts_mod代号_xxxx
  mod内事件，flag等变量的命名格式  gts_mod代号_xxxx

* 做mod的时候可以修改原版的文本或者贴图，但是尽量不要改原版的代码逻辑。

* mod发布前，记得写一个说明文件介绍一下你的mod增加了什么内容
  说明内容尽量全面一些，方便玩家体验新内容