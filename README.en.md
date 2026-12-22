# Tuotuo

<!-- series:head 由 syydaniel/skills 生成，请到那边改 -->
<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/syydaniel/syydaniel/main/assets/banner/tuotuo-dark.svg"><img src="https://raw.githubusercontent.com/syydaniel/syydaniel/main/assets/banner/tuotuo-light.svg" width="100%" alt="坨坨：把网络热词当真的 Mac 桌宠"></picture>
<!-- /series:head -->

[中文](README.md)

Other people keep a cat on their desktop. I keep a blob.

<p align="center">
  <img src="docs/montage.gif" width="300" alt="Tuotuo acting out four slang words">
  &nbsp;
  <img src="docs/feed.gif" width="300" alt="Tuotuo spits out a thesis called final version">
</p>

Click it and it acts out a piece of Chinese internet slang, always literally. The word for slacking off is 摸鱼, "touching fish", so it turns into a fish and swims away. 内卷, the rat race, means "rolling inward", and it rolls itself into a Swiss roll. It knows twenty-five of these.

It also eats files. Drop one on it and it has a chew. Anything with "final version" in the name gets spat out, because nobody believes that. It's only acting, and your file stays where it was.

## Download

Get `Tuotuo-1.0-mac.dmg` from [Releases](../../releases/latest). It runs on macOS 11 and later, on Apple silicon and Intel. Everything it says is in Chinese.

The first time, macOS will refuse to open it, because I don't pay for an Apple developer certificate. Go to System Settings, Privacy & Security, scroll down and click "Open Anyway". Or run this:

```bash
xattr -dr com.apple.quarantine /Applications/坨坨.app
```

## Other things to try

- Rest your cursor on it. It reaches out and pats the cursor.
- Pick it up and throw it at a wall.
- Leave it alone for a while and it tosses you a ball to fetch.
- Try to quit. The button dodges you twice.

It can see where your cursor is, where the window edges are, the time and the battery level. That's all. It doesn't read what's in your windows or what you type, never goes online, and asks for no permissions. It uses about 6% of one CPU when idle.

## Build it

```bash
(cd app && ./build.sh)                 # makes app/build/坨坨.app
pip install dmgbuild
(cd dist && dmgbuild -s dmg_settings.py "坨坨" Tuotuo-1.0-mac.dmg)
```

To work on the pet itself you only need a browser. This opens it on a fake desktop, with a button for each act:

```bash
python3 -m http.server 8000 -d web
```

The acts are in [`web/pet.js`](web/pet.js), one `def(...)` each, and the lines are in [`web/lines.js`](web/lines.js). `video/` has the scripts for the promo. They have paths from my own machine in them, so they won't run on yours.

## License

[MIT](LICENSE). The font is ZCOOL KuaiLe, [SIL OFL 1.1](web/OFL.txt).
