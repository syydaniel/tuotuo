# 坨坨 Tuotuo

<!-- series:head 由 syydaniel/skills 生成，请到那边改 -->
<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/syydaniel/syydaniel/main/assets/banner/tuotuo-dark.svg"><img src="https://raw.githubusercontent.com/syydaniel/syydaniel/main/assets/banner/tuotuo-light.svg" width="100%" alt="坨坨：把网络热词当真的 Mac 桌宠"></picture>
<!-- /series:head -->

[English](README.en.md)

别人的桌宠是猫猫狗狗，我养的是一坨。

<p align="center">
  <img src="docs/montage.gif" width="300" alt="坨坨在演摸鱼、躺平、内卷、上头">
  &nbsp;
  <img src="docs/feed.gif" width="300" alt="把最终版论文拖给坨坨，它吐了出来">
</p>

点它一下，它就演一个网络热词，而且每个都当真。摸鱼，它真的变成一条鱼游走了；内卷，它把自己卷成一个蛋卷在地上滚。这样的词它现在会二十五个。

它还会尝文件。随便拖一个到它身上，它嚼两下，文件名里带「最终版」的它不信，会吐出来。放心，只是演一下，文件还在原来的地方。

## 下载

到 [Releases](../../releases/latest) 下载 `Tuotuo-1.0-mac.dmg`，2.3 MB，打开以后把坨坨拖进「应用程序」。macOS 11 以上都可以，Apple 芯片和 Intel 都能跑。

第一次打开会说「无法验证开发者」，因为我没有买苹果的开发者签名。去「系统设置 → 隐私与安全性」，往下拉，点「仍要打开」就好。或者在终端里跑这一行：

```bash
xattr -dr com.apple.quarantine /Applications/坨坨.app
```

## 还可以怎么逗它

- 连点四下，它会满屏发疯，落地以后跟你说「刚才那个不是我」。
- 抓着它甩，它会飞出去撞墙。
- 鼠标停在它身上不动，它会反过来伸手摸你的鼠标：「乖，辛苦了」。
- 晾它一会儿，它扔个球出来，让你去捡。
- 右键可以点名让它演某个词，也能换颜色、调大小，或者让它闭嘴三十分钟。
- 菜单里点「真的走」可以退出，不过那个按钮会躲你两次。

它会看时间。周五下午特别爱摸鱼，工作日六点准时下班，半夜催你睡觉，电量低于 20% 就躺平。平时在 Dock 上散步，也会跳到窗口顶上坐着，你拖窗口，它就跟着走。

![二十五个热词](docs/acts.png)

想让它学新词的话，提个 Issue 告诉我。

## 它看得到什么

鼠标在哪、窗口的边框在哪、现在几点、还剩多少电，就这些。它看不到窗口里的内容，也不知道你在打字。装的时候不会跟你要任何权限，也不联网。闲着的时候大概占 6% 的 CPU，睡着了更低。

## 自己改

热词全在 [`web/pet.js`](web/pet.js) 里，一个词就是一段 `def(...)`：

```js
def('moyu', {
  word: '摸鱼', col: '#2f9cf0', auto: true, click: true,   // 卡片上的字和颜色；会不会自己演、点它时会不会演
  start(p, a) { ... },            // 开始：出声音、说话
  update(p, a, dt) { ... },       // 每一帧怎么动，返回 true 就是演完了
  pose(p, a, rs) { ... },         // 身体怎么变：拉伸、换眼睛嘴巴、加道具
});
```

台词在 [`web/lines.js`](web/lines.js)。改完不用打包，在浏览器里就能看，里面有假桌面和每个动作的按钮：

```bash
python3 -m http.server 8000 -d web    # 打开 http://localhost:8000/
```

要打包成 App，先装好 Xcode 命令行工具：

```bash
(cd app && ./build.sh)                # 出来的是 app/build/坨坨.app
pip install dmgbuild
(cd dist && dmgbuild -s dmg_settings.py "坨坨" Tuotuo-1.0-mac.dmg)
```

我是怎么琢磨它为什么好笑的，写在 [DESIGN.md](DESIGN.md) 里。大意是纯随机并不好笑，得是「摸鱼」两个字刚出来，半秒以后它真变成了一条鱼。

`video/` 是宣传片的制作脚本，里面写死了我电脑上的路径，放着给你参考，直接跑不了。

## 许可

代码是 [MIT](LICENSE)，字体是站酷快乐体（[SIL OFL 1.1](web/OFL.txt)）。
