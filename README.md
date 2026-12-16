<p align="center">
  <img src="icons/128.png" alt="MLPick" width="112" height="112">
</p>

<h1 align="center">MLPick</h1>

<p align="center">
  <strong>在PC浏览器游玩M.LEAGUE 官方卡牌，一键进行每日顺位预测</strong><br>
</p>

<p align="center">
  <a href="https://github.com/5h1nRyu/MLPick/releases/latest/download/MLPick.user.js">油猴脚本</a> ·
  <a href="https://github.com/5h1nRyu/MLPick/releases/latest/download/MLPick-extension.zip">浏览器扩展</a> ·
  <a href="https://github.com/5h1nRyu/MLPick/releases">更新日志</a>
</p>

## 功能介绍

- **电脑游玩**　在PC浏览器中游玩 M.LEAGUE 官方卡牌
- **一键填入**　自动获取官网首发名单，为每位选手匹配倍率最高的可用卡牌
- **多种排序**　支持按选手排名、队伍排名、卡牌倍率排序，也可随机排序
- **快捷换位**　支持长按卡牌快捷换位，自行调整卡牌顺序
- **智能筛选**　预测卡库种只显示本桌参赛选手在当前顺位可用的卡牌

## 截图展示

<table width="100%">
  <tr>
    <th width="50%">预测助手</th>
    <th width="50%">偏好设置</th>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/assistant.png" width="100%" alt="MLPick 首页，含一键填入和设置入口"></td>
    <td width="50%"><img src="docs/screenshots/settings.png" width="100%" alt="设置界面，含覆盖开关、默认排序策略和版本号"></td>
  </tr>
</table>

## 安装方法

推荐使用油猴脚本，Tampermonkey 可自动检查并安装更新。

### 油猴脚本

1. 安装 [Tampermonkey](https://www.tampermonkey.net/)，开启「允许用户脚本」。如无此选项，请在扩展管理页开启「开发者模式」。
2. [点击安装 MLPick](https://js.slice(8)})，在 Tampermonkey 中确认安装。

### 浏览器扩展

1. [下载最新版本](https://github.com/5h1nRyu/MLPick/releases/latest/download/MLPick-extension.zip)并解压。
2. 打开 `chrome://extensions` 或 `edge://extensions`。
3. 开启「开发者模式」，点击「加载已解压的扩展程序」。
4. 选择解压后包含 `manifest.json` 的文件夹。

安装完成后，即可游玩 [M.LEAGUE 官方卡牌](https://m-league.orical.jp/)，点击页面右侧的 **MLPick** 即可使用一键预测功能。

## 许可证

本项目基于 [MIT License](LICENSE) 开源。
