# SeShat 项目来源与许可

[项目主页](.github/README.md) · [English](#attribution-and-licensing)

SeShat 是我基于 [DSH Go](https://github.com/ccch1mneyyy/dsh-go) 进行的个人尝试，由我独立维护。DSH Go 的原作者是 [ccch1mneyyy](https://github.com/ccch1mneyyy)。原项目及各贡献者的版权和许可声明予以保留。SeShat 不代表 DSH Go 或 DeepSeek 官方。

起始版本：[DSH Go `ee03be9f5a72750c77372148007f22fa22af1e63`](https://github.com/ccch1mneyyy/dsh-go/tree/ee03be9f5a72750c77372148007f22fa22af1e63)。

## 修改说明

**2026-12-16**，我对上述版本的 Android 测试构建作了以下修改：

- [usage_net.dart](app/lib/usage/usage_net.dart) 和 [usage_stats.dart](app/lib/usage/usage_stats.dart)：关闭使用统计的收集与上报，默认关闭统计选项。
- [market_stats.dart](app/lib/state/market_stats.dart)：关闭市场安装统计上报。

测试构建另通过上游已有参数使用独立包名、停用外部更新检查并排除单独授权的 Live2D 角色包。伙伴小屋、记忆、语音和手机操作等功能沿用 DSH Go 的实现。

## 许可范围

- **主体源码**：SeShat 对 DSH Go 主体代码的修改继续采用 [GNU Affero General Public License 第 3 版](LICENSE)。原有版权、许可及无担保声明继续适用。
- **SDK 与示例**：上游 `sdk/` 和 `examples/` 采用 MIT 许可，保留各自的版权和许可声明。参见[上游授权说明](README.md#授权与致谢)和[插件 SDK 许可](sdk/plugin-kit/LICENSE)。
- **品牌与美术**：DSH Go 名称、标识、Deepy、鲸娘等素材不在主体源码的 AGPL 授权范围内。以 SeShat 名义发布衍生版本时使用独立名称和自有或获准分发的素材。Live2D 组件及角色模型分别适用各自的许可。详见 [ASSETS.md](ASSETS.md)。
- **第三方内容**：依赖库、字体、图标、模型和运行时组件等按各自许可使用。详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 及各组件随附的许可文件。

## Attribution and licensing

[SeShat](.github/README.en.md) is my independently maintained personal project based on [DSH Go](https://github.com/ccch1mneyyy/dsh-go) by [ccch1mneyyy](https://github.com/ccch1mneyyy), starting from [commit `ee03be9f5a72750c77372148007f22fa22af1e63`](https://github.com/ccch1mneyyy/dsh-go/tree/ee03be9f5a72750c77372148007f22fa22af1e63). It does not represent DSH Go or DeepSeek. Copyright and license notices from the original project and its contributors are retained.

### Modifications

**2026-12-16**: I disabled usage collection and reporting in [usage_net.dart](app/lib/usage/usage_net.dart) and [usage_stats.dart](app/lib/usage/usage_stats.dart), set the statistics preference to off by default, and disabled marketplace installation reporting in [market_stats.dart](app/lib/state/market_stats.dart).

The Android test build also uses upstream build options for a separate application ID, no external update checks, and no separately licensed Live2D character pack. The companion room, memory, voice, and phone controls are upstream implementations.

### License scope

- The main codebase, including my modifications to it, remains under the [GNU Affero General Public License, version 3](LICENSE). Existing copyright, license, and warranty notices remain in effect.
- Upstream `sdk/` and `examples/` retain their MIT terms and notices. See the [upstream README](README.en.md) and [plugin SDK license](sdk/plugin-kit/LICENSE).
- The DSH Go name, logos, Deepy, whale girl, and other designated artwork are outside the AGPL grant. SeShat releases will use independent branding and original or appropriately licensed assets. Live2D components and character models have separate terms. See [ASSETS.md](ASSETS.md).
- Libraries, fonts, icons, models, runtime components, and other third-party materials remain subject to their respective terms. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the notices supplied with each component.
