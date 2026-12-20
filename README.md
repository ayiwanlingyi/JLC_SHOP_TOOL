# JLC_SHOP_TOOL_2026

立创商城（`*.szlcsc.com`）油猴脚本：**全站自动领券**、**列表页品牌高亮+已领券筛选按钮**、**购物车凑单满减/快速加购/一键删除**。

- 当前发布版本：`2026.12.20_1555`
- 适用环境：Chrome / Edge + 暴力猴（Violentmonkey）或 Tampermonkey（兼容油猴扩展）
- 脚本许可：MIT License
- 原脚本：JLC_SHOP_TOOL 作者 Lx（MIT License）；本版本由 `ayiwanlingyi` 改写维护

## 安装 / 更新

1. 先在浏览器安装扩展（任选其一）：
   - [暴力猴 Violentmonkey（Chrome 应用商店）](https://chromewebstore.google.com/detail/violentmonkey/jinjaccalgkegednnccohejagnlnfdag)
   - 已安装 Tampermonkey 也可直接使用
2. 点击下方脚本链接安装 / 更新（浏览器油猴扩展会自动识别 `.user.js`）：

   **[点击安装 / 更新 JLC_SHOP_TOOL.user.js](https://raw.githubusercontent.com/ayiwanlingyi/JLC_SHOP_TOOL/main/JLC_SHOP_TOOL.user.js)**

3. 首次安装后打开任意 `*.szlcsc.com` 页面（非购物车页）即可看到右下角「领券」按钮。
4. 脚本已经内置 `@updateURL` / `@downloadURL` 自动更新；也可以在领券面板点击「刷新券列表」时手动检查更新（见下文）。

## 三个功能模块与按钮位置

### 1. 全站自动领券

在任意 `*.szlcsc.com` 非购物车页面右下角固定显示蓝色「领券」按钮：

![领券按钮位置](screenshots/01_coupon_button.png)

点击「领券」打开右侧面板。面板顶部工具栏依次是：

- **刷新券列表**：重新加载券列表；**同时检查脚本更新**。如有新版本，按钮文字会变为 **前往更新**，再点一次会打开 GitHub 仓库主页 `https://github.com/ayiwanlingyi/JLC_SHOP_TOOL`。
- 可领取统计、全部领取、隐藏已领取开关；下方可按「排除类型 → 首页分类 → 门槛组合 + 实付上限」筛选。

![刷新券列表按钮位置](screenshots/02_coupon_panel_refresh.png)

主要行为：

- 进入页面时静默预加载券列表；点击「领券」打开面板时才提示加载统计。
- 排除类型（商城新人 / 品牌新人 / 学生认证 / PLUS / 工业品）默认全勾，命中优先排除。
- 首页分类按首页分类目录品牌归属判断；门槛组合按接口结果动态生成并分色（运费券置顶、大额券置底且默认不选）。
- 「隐藏已领取」默认勾选；已领取张数独立统计，不会因隐藏已领完组合而清零。
- 点击「全部领取」会按当前筛选领取全部未领取券；间隔随机 0.3-1 秒，每 20 张休息 1-3 秒。

### 2. 购物车凑单满减 / 快速加购 / 一键删除

仅在购物车页 `cart.szlcsc.com` 右下角显示；这里不显示「领券」：

![购物车按钮位置](screenshots/03_cart_buttons.png)

- **￥ 凑单满减**：自动读取已勾选商品与已领取未使用优惠券，按品牌聚合显示可用/可凑单券和每组券后实付，底部显示 `合计 - 优惠 = 实付`；全场通用券与品牌券互斥（有可用品牌券时全场券不能叠加）。修改购物车数量或勾选后自动重算。
- **+ 快速加购**：粘贴 Excel 的「商品编号 + 数量」两列（支持 Tab/逗号/分号/空白，自动忽略表头、合并重复编号），自动加购；不足起订量/不符合倍数会自动修正后重试。购物车中已存在的料号只修改数量，不重复累加；按输入倒序执行，使新加购行在顶部保持输入顺序。
- **- 一键删除**：第一次点击进入确认状态（橙色，6 秒内有效），再次点击才删除**所有已勾选的行**；删除成功后自动刷新。

### 3. 列表页品牌高亮+已领券筛选按钮

作用于 `list.szlcsc.com` 的分类目录/品牌页及快速筛选弹层：

- 已领取**常规商品满减券**的品牌主列表/品牌页节点会显示底色高亮（运费券/大额券/未领取券品牌不算）。
- 点击品牌筛选行「更多」打开快速筛选弹层后，品牌选项同样按已领券品牌高亮；「品牌」标题旁有 **已领券** 按钮，点击会自动勾选已领取优惠券的品牌（不会取消已有勾选），之后点击应用筛选即可。

![已领券按钮位置](screenshots/04_brand_claimed_button.png)

## 自动更新说明

- 发布版脚本头部已写入自己的 `@downloadURL` / `@updateURL`，暴力猴 / Tampermonkey 会按扩展自身周期检查更新。
- 另外，点击领券面板的 **刷新券列表** 时会同时请求远端脚本 `@version`：
  - 远端版本更高 → 按钮文字变成 **前往更新**，日志记录 `发现新版本：...`；
  - 再点 **前往更新** 会打开 GitHub 仓库主页 `https://github.com/ayiwanlingyi/JLC_SHOP_TOOL`（可在仓库主页/README 中点击安装或更新）；
  - 未检测到更新或网络失败不影响刷新券列表。
- 如果刚发布新版后点击未立即检测到，可能是 GitHub raw/CDN 缓存，稍等片刻再试或刷新页面。
- 更新地址为公开仓库 `https://github.com/ayiwanlingyi/JLC_SHOP_TOOL` 的根目录；请保持仓库为 Public。

## 仓库根目录文件

本仓库根目录即本地 `Release/` 目录的内容（不再多套一层 `Release/` 目录）：

| 文件/目录 | 说明 |
|---|---|
| `JLC_SHOP_TOOL.user.js` | 最新发布脚本（UTF-8，已去除代码注释） |
| `LICENSE` | MIT 许可文件 |
| `icon.png` | 脚本图标资源 |
| `jquery-351.js` | `@require` jQuery 3.5.1 资源 |
| `Qmsg.js` | `@require` Qmsg 资源 |
| `message.min.css` | `@resource` Qmsg 样式资源 |
| `screenshots/` | README 说明截图 |
| `old/` | 历史版本归档（旧版本带版本号重命名，便于回滚） |

## 注意事项

- 脚本仅在 `*.szlcsc.com` 页面运行，不收集账号密码或 Cookie；领券、购物车操作使用你当前登录态直接请求官网接口和 GitHub raw 更新地址。
- 「全部领取」「快速加购」「一键删除」会改变账号/购物车数据；操作前请确认筛选条件与勾选状态，删除只影响已勾选行且需二次确认。
- 立创商城页面/接口改版可能导致功能暂时失效；请下载仓库 `old/` 中旧版本或等待新版本更新。
- 本脚本为个人维护的第三方工具，与立创商城官方无关；使用风险自负。

## License

MIT License。原脚本 `JLC_SHOP_TOOL` 作者 Lx（MIT License）；本版本由 `ayiwanlingyi` 改写维护。
