# IINA++

IINA++ 是 [IINA+](https://github.com/xjbeta/iina-plus) 的 plus 版本，又增加了一些个人觉得提升 UE 的 feature

### 1. 斗鱼回放（直播录像）

### 2. 回放缓存（离线保存）

### 3. 回放弹幕

## 安装

```sh
brew tap crayonlu/iina-plus
brew trust crayonlu/iina-plus
brew install --cask iina-plus-plus
```

装到 `/Applications/IINA+.app`（ad-hoc 签名，cask 会自动移除 quarantine 隔离属性；已关闭 Sparkle 自动更新，用 `brew upgrade --cask iina-plus-plus` 更新）。也可直接下载 [Releases](https://github.com/crayonlu/iina-plus-plus/releases)。

## 构建

与上游一致：

```bash
bash InstallDeps.sh
open IINA+.xcodeproj
```

下载、使用说明、支持列表与致谢见上游 [IINA+](https://github.com/xjbeta/iina-plus) 的 README 与 Wiki。
