# game_demo
## 上手使用
- 将项目clone到本地
- 使用egret命令行egret build编译TypeScript代码，egret startserver启动httpServer后运行项目
- 或者使用egret Wing3或egret UI editor编辑器打开本项目， 点击调试运行项目。

## 一些说明
- 测试只演示了一种英雄，英雄具备的方法和行为，放在Hero类中(Hero.ts)内部，并根据team属性区分连个队伍的英雄不同行为。
- move方法是包含英雄的走动以及碰撞检测后的攻击。
- setTargetPosition方法得到目标敌人的位置
- Main.ts中新增代码相比较原始项目添加多在createGameScene函数中,setP函数交换双方英雄信息。
- 场景的切换与管理借助SceneManager实现.
- 编辑exml文件时，Scene场景中的子组件可直接设置如horizontalCenter水平居中，以及如top等效果实现自动适配布局(适配于这个Scene)。舞台的缩放另行处理。
