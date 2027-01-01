# 自我信息插件 (Self Identity)

为 MaiBot 提供 Bot 自我信息检索、人设图库浏览、自我人设图片返回，以及自己的 QQ 头像获取能力。

## 功能

- **自我信息检索**：有人问起 Bot 的名字、人设、外貌、穿搭等设定信息时，Bot 会自动检索配置好的自我信息来回答。
- **人设图库**：把人设图片放进插件目录，Bot 就能浏览图库缩略图，并在需要展示自己形象时取出对应原图。
- **自我头像**：Bot 可以获取并展示自己的 QQ 头像。

## 安装

- 推荐方式：在 MaiBot WebUI 的「插件市场」中搜索 `自我信息插件` 或 `Self Identity`，一键安装。
- 手动方式：把本仓库克隆或下载到 MaiBot 的 `plugins` 目录，然后在 WebUI 的「插件管理」页重新加载即可（插件支持热加载，一般无需重启 MaiBot）。

需要 MaiBot 1.3.0 或更高版本；插件 ID 为 `valleywinds.self-identity`。

## 从旧版迁移（sengokucola.self-identity-plugin）

> ⚠️ 新版配置文件与旧版不兼容（`infos` 从顶层移到了 `infos_section` 节内）。**请先不要卸载旧插件**，等迁移完成后再卸载。

1. 安装本插件（此时旧插件暂时保留）。
2. 参考旧插件 `config.toml` 里你写的 `[[infos]]` 内容，把自我信息填到新插件配置页（或新配置的 `[[infos_section.infos]]`）；人设图片复制到新插件目录的 `self_image` 文件夹。
3. 确认新插件工作正常后，禁用或卸载旧插件（新旧版本三个工具同名，同时启用会冲突）。

## 配置

安装后在 WebUI 的插件配置页中修改（配置文件 `config.toml` 由主程序自动生成，一般无需手动编辑）：

- **自我信息**：`infos` 列表中每条包含标题、关键词和完整内容。默认内容只是示例，请按自己 Bot 的人设修改。
- **人设图片**：把图片放进插件目录的 `self_image` 文件夹即可，支持 `.jpg`、`.jpeg`、`.png`、`.webp`、`.gif`、`.bmp`，缩略图由插件自动生成。

**头像功能不可用？** 请在主程序配置中把 `bot.qq_account` 设置为 Bot 自己的 QQ 号，留空或为 `0` 时头像功能会提示失败。注意 MaiBot 1.5 起该项在配置页显示为「备用 QQ 账号」——即使适配器已经上报了 Bot 身份，本插件的头像功能仍只读取这一项，需要单独填写。

**让自我信息检索更可靠（建议）**：Bot 不一定每次都主动调用自我信息检索。如果发现它经常凭空编自己的设定，可以在人格配置的「行为风格」里加一句引导，例如：

> 问到她自己的细节（长相、经历、口味、在写什么），先用 `search_self_information` 查一下再答。

加上这句后，插件工具会被更稳定地调用。

## 致谢

本项目基于 [self_identity_plugin](https://github.com/SengokuCola/self_identity_plugin) 修改而来，感谢原作者 [SengokuCola](https://github.com/SengokuCola) 的原始工作。

## 许可证

本项目以 GPL-3.0-or-later（GNU 通用公共许可证第 3 版或更新版本）发布，全文见本仓库的 `LICENSE` 文件。

其中源自上游的原始代码部分，依原作者 SengokuCola 的 MIT 许可证条款保留版权声明，全文见本仓库的 `LICENSE-upstream` 文件。
