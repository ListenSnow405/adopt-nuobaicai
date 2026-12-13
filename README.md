<h1 align="center">领养诺白菜</h1>

<p align="center">
  <img src="assets/preview.webp" width="192" height="208" alt="诺白菜顶着嫩绿菜叶，挥手、跳跃、转头张望的循环动画">
</p>

<p align="center">一诺的梦叽「诺白菜」，顶着嫩绿菜叶，踩着橙色小脚，来陪你写代码。</p>

用这个 Codex 技能，你可以先[看动画](assets/preview.webp)，再通过 **ChatGPT Pets** 把诺白菜领回家。它会挥手、跳跃、歪头思考，一共能做 9 种动作，朝 16 个方向张望。

## 安装到 Codex

将下面的安装请求发给 Codex。

```text
请用 $skill-installer 从 https://github.com/ListenSnow405/adopt-nuobaicai 安装诺白菜技能。
SKILL.md 位于仓库根目录，请使用参数 --path . --name adopt-nuobaicai
```

<details>
<summary>手动安装</summary>

1. [下载 ZIP](https://github.com/ListenSnow405/adopt-nuobaicai/archive/refs/heads/main.zip) 并解压。
2. 将包含 `SKILL.md` 和 `assets` 的文件夹改名为 `adopt-nuobaicai`，放入[个人技能目录](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) `$HOME/.agents/skills/`。
3. 确认 `$HOME/.agents/skills/adopt-nuobaicai/SKILL.md` 存在。如果 Codex 没有识别到技能，重启后再试。

</details>

## 领养和启用

预览只需本地文件。领养和切换桌宠需要在当前账号中启用 **Pets** 插件。

| 在 Codex 中说 | 会发生什么 |
| --- | --- |
| `预览诺白菜的动画` | 播放动画，宠物列表保持不变。 |
| `帮我领养诺白菜` | 将诺白菜添加到宠物列表，保留当前桌宠。 |
| `帮我领养诺白菜，并设为当前桌宠` | 领养后立即选用诺白菜。 |
| `启用诺白菜` | 切换到已经领养的诺白菜。 |

如果列表中已有同名且描述相同的自定义宠物，技能会优先复用。找到多只时，会先请你选择。

如果 Codex 没有识别你的请求，可以直接指定技能，例如 `$adopt-nuobaicai 帮我领养诺白菜`。

## 随包文件

- [SKILL.md](SKILL.md) 说明如何预览、检查已有宠物、领养和选用。
- [assets/preview.webp](assets/preview.webp) 是 73 帧循环动画，可直接打开查看。
- [assets/nuobaicai.png](assets/nuobaicai.png) 是 Pets 使用的透明 v2 动画图集（1536 × 2288）。创建宠物时，技能会校验并上传这张原图。
