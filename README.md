# NEON STRIKE

浏览器 3D FPS 小游戏，单文件 `index.html`，Three.js CDN，其余逻辑与音效全部程序化生成。

玩法：点击开始锁定鼠标，WASD 移动、Shift 冲刺、Space 跳跃，鼠标瞄准射击；1/2 或滚轮切换步枪/霰弹枪，R 换弹，Esc 暂停。三类敌人（近战冲锋、射击、无人机）按波次进攻，第 5 波 Boss；爆头更高伤害，最高分存 localStorage。

## 来源

- 主体代码由 OpenMinds `gpt-6.1-sol` 一次生成（原始回复 `sol-raw-1.md`），枪械 viewmodel 缩小补丁由 Sol 第二次调用生成（`sol-raw-2.md`）。
- 人工小修：后坐力更新保留枪械基础偏移；Three.js CDN 由 unpkg 换 jsdelivr。
- 验证：JS 语法检查通过；无头 Chromium 实机打开、点开始、移动、步枪连发、切霰弹枪射击均正常，HUD/波次/弹药正确，无页面报错（截图 `shot-menu.png`、`shot-play.png`）。
