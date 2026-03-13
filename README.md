# 从零开始搭建OpenClaw私人助理 🚀

> 🔥 **新用户首月仅需18.8元！** 9.9元云服务器 + 8.9元CodePlan Lite，20分钟拥有7×24小时专属AI员工！

[![GitHub stars](https://img.shields.io/github/stars/libin4openclaw/openclaw-from-scratch?style=social)](https://github.com/libin4openclaw/openclaw-from-scratch/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/libin4openclaw/openclaw-from-scratch?style=social)](https://github.com/libin4openclaw/openclaw-from-scratch/network/members)
[![GitHub license](https://img.shields.io/github/license/libin4openclaw/openclaw-from-scratch)](https://github.com/libin4openclaw/openclaw-from-scratch/blob/main/LICENSE)
![GitHub last commit](https://img.shields.io/github/last-commit/libin4openclaw/openclaw-from-scratch)
![GitHub repo size](https://img.shields.io/github/repo-size/libin4openclaw/openclaw-from-scratch)

---

## 🌟 为什么这个教程会火？

### ✨ 三大痛点，一招解决

| 痛点 | 传统方案 | 我们的方案 |
|------|---------|-----------|
| **成本高** | 云服务器 + API Key，每月几百元 | **首月仅18.8元** |
| **部署难** | 手动安装配置，折腾半天 | **火山引擎一键部署** |
| **维护烦** | 自己运维，经常出问题 | **7×24小时稳定运行** |

---

## 📖 目录

- [✨ 亮点速览](#-亮点速览)
- [🚀 5分钟快速开始](#-5分钟快速开始)
- [📋 前置准备](#-前置准备)
- [🔧 详细教程](#-详细教程)
- [💡 使用示例](#-使用示例)
- [❓ 常见问题](#-常见问题)
- [🎯 进阶技巧](#-进阶技巧)
- [🤝 贡献指南](#-贡献指南)

---

## ✨ 亮点速览

### 🎯 成本极低
- 🔥 **云服务器**：首月仅需 9.9元
- 🔥 **CodePlan Lite**：首月仅需 8.9元
- 💰 **总计**：18.8元就能拥有专属AI员工！
- 💸 比一杯咖啡还便宜，却能帮你省无数时间！

### ⚡ 部署超快
- ☁️ 火山引擎**一键安装**OpenClaw
- 🤖 飞书机器人**5分钟配置**完成
- ⏱️ 全程**20分钟**即可开始使用
- 🚀 小白也能轻松上手！

### 🔧 功能强大
- 🧠 支持**豆包、GLM、DeepSeek、Kimi**等主流模型
- 💻 支持**Claude Code、Cursor、Cline**等编程工具
- 🌐 支持**飞书、钉钉、企业微信**等多个平台
- 🛠️ 拥有**100+技能**，可无限扩展
- ⏰ **7×24小时**在线，随时响应你的需求

---

## 🚀 5分钟快速开始

### 1️⃣ 购买云服务器（点击直达）

👉 **[火山引擎OpenClaw专属页面](https://www.volcengine.com/activity/clawdbot)**

- 选择：**2核2G**（个人使用足够）
- 选择：**预装OpenClaw**镜像
- 支付：**9.9元**（首月特惠）

### 2️⃣ 订阅CodePlan（点击直达）

👉 **[CodePlan Lite订阅页面](https://www.volcengine.com/activity/codingplan-feishu)**

- 选择：**Lite套餐**
- 支付：**8.9元**（首月特惠）
- 保存：**API Key**（后续配置需要）

### 3️⃣ 创建飞书机器人（5步）

1. 访问 [飞书开放平台](https://open.feishu.cn/)
2. 创建企业自建应用 → 添加机器人能力
3. 复制 **App ID** 和 **App Secret**
4. 开通消息权限 → 发布版本 1.0.0
5. 配置事件订阅 → 发布版本 1.1.0

### 4️⃣ 配置OpenClaw（3行命令）

```bash
# 1. 登录云服务器
# 2. 安装飞书插件
openclaw plugins install @m1heng-clawd/feishu

# 3. 编辑配置（填入App ID和Secret）
nano ~/.openclaw/openclaw.json

# 4. 重启网关
openclaw gateway restart
```

### 5️⃣ 完成配对（开始使用！）

1. 打开飞书 → 找到你的机器人
2. 发送任意消息 → 回到云服务器终端
3. 输入 `yes` 确认配对 → **完成！🎉**

---

## 📋 前置准备

在开始之前，请确保你已经：

- ✅ 注册火山引擎账号（https://www.volcengine.com/）
- ✅ 完成实名认证（需要身份证）
- ✅ 注册飞书账号（https://www.feishu.cn/）
- ✅ 准备好20分钟时间（全程约20分钟）
- ✅ 保持耐心，遇到问题看FAQ！

---

## 🔧 详细教程

### 第一步：购买火山引擎云服务器

#### 1.1 访问专属页面

打开浏览器，访问：**https://www.volcengine.com/activity/clawdbot**

#### 1.2 选择配置

| 配置 | 推荐选择 | 说明 |
|------|---------|------|
| **实例规格** | 2核2G | 个人使用完全足够，性价比最高 |
| **操作系统** | 预装OpenClaw | 省去手动安装的麻烦 |
| **地域** | 就近选择 | 选择离你最近的地域，延迟更低 |
| **带宽** | 默认即可 | 1Mbps或2Mbps都够用 |

#### 1.3 完成购买

1. 确认配置无误
2. 点击"立即购买"
3. 完成支付（首月9.9元）
4. 等待实例创建（约3-5分钟）

#### 1.4 获取登录信息

1. 在火山引擎控制台找到你的云服务器
2. 点击"远程连接"
3. 记录公网IP、用户名、密码
4. 或者直接使用VNC在线登录

---

### 第二步：订阅CodePlan Lite

#### 2.1 访问CodePlan页面

打开浏览器，访问：**https://www.volcengine.com/activity/codingplan-feishu**

#### 2.2 选择套餐

| 套餐 | 首月价格 | 适用人群 | 请求限额 |
|------|---------|---------|---------|
| **Lite** | 8.9元 | 个人开发者 | 每5小时约1200次 |
| Pro | 49.9元 | 重度用户 | 每5小时约6000次 |

**推荐：先选Lite套餐，不够用再升级！**

#### 2.3 完成订阅

1. 选择Lite套餐
2. 点击"立即订阅"
3. 完成支付（首月8.9元）
4. 进入控制台，获取API Key

#### 2.4 保存API Key

1. 在CodePlan控制台找到API Key
2. 复制并保存到安全的地方
3. 后续配置OpenClaw时需要用到

---

### 第三步：配置飞书机器人（详细版）

#### 3.1 登录飞书开放平台

1. 打开浏览器，访问：**https://open.feishu.cn/**
2. 使用飞书App扫码登录
3. 进入开发者后台

#### 3.2 创建企业自建应用

1. 点击"创建企业自建应用"
2. 填写应用信息：
   - **应用名称**：我的AI助手（或你喜欢的名字）
   - **应用描述**：基于OpenClaw的智能助手
   - **应用图标**：可以上传一个可爱的图标
3. 点击"创建"按钮

#### 3.3 添加机器人能力

1. 在应用详情页面，找到"添加应用能力"
2. 点击"机器人"卡片
3. 配置机器人信息：
   - **机器人名称**：同上，或叫"小助手"
   - **机器人头像**：可以用应用图标
4. 点击"添加"按钮

#### 3.4 获取应用凭证

1. 在左侧菜单，点击"凭证与基础信息"
2. 你会看到：
   - **App ID**：类似 `cli_xxxxxxxxxxxxx`
   - **App Secret**：点击"查看"获取
3. **重要**：把这两个值复制保存好！

#### 3.5 配置权限（关键步骤！）

1. 在左侧菜单，点击"权限管理"
2. 点击"批量导入/导出权限"按钮
3. 在弹出的编辑器中，粘贴以下JSON：

```json
[
  "im:message",
  "im:message.group_at_msg",
  "im:message.group_at_msg:readonly",
  "im:message.p2p_msg",
  "im:message.p2p_msg:readonly",
  "im:message:send_as_bot"
]
```

4. 点击"确认"按钮
5. 确认所有权限都已开通（状态显示"已开通"）

#### 3.6 首次发布应用

1. 在左侧菜单，点击"版本管理与发布"
2. 点击"创建版本"按钮
3. 填写版本信息：
   - **版本号**：`1.0.0`
   - **更新说明**：初始版本，添加机器人能力
4. 点击"保存"按钮
5. 点击"申请发布"按钮
6. **飞书个人版应用免审核**，提交后立即通过！

---

### 第四步：配置OpenClaw（详细版）

#### 4.1 登录云服务器

**方式一：VNC在线登录（推荐新手）**
1. 在火山引擎控制台找到你的实例
2. 点击"远程连接" → "VNC连接"
3. 输入用户名和密码登录

**方式二：SSH登录（推荐老手）**
```bash
ssh root@你的公网IP
# 输入密码
```

#### 4.2 检查OpenClaw状态

登录后，先检查OpenClaw是否已安装：

```bash
openclaw status
```

如果显示OpenClaw正在运行，说明预装成功！

#### 4.3 安装飞书插件

在终端执行：

```bash
openclaw plugins install @m1heng-clawd/feishu
```

等待安装完成，看到"Successfully installed"表示成功。

#### 4.4 编辑配置文件

打开配置文件：

```bash
nano ~/.openclaw/openclaw.json
```

如果文件不存在，会自动创建。添加以下配置：

```json
{
  "channels": {
    "feishu": {
      "default": {
        "appId": "这里填入你的App ID",
        "appSecret": "这里填入你的App Secret"
      }
    }
  }
}
```

**注意**：
- 把"这里填入你的App ID"替换成你复制的App ID
- 把"这里填入你的App Secret"替换成你复制的App Secret
- 保留引号和逗号，JSON格式要正确！

编辑完成后：
- 按 `Ctrl+O` 保存
- 按 `Enter` 确认
- 按 `Ctrl+X` 退出

#### 4.5 重启OpenClaw网关

```bash
openclaw gateway restart
```

等待重启完成，看到类似输出表示成功：

```
feishu[default]: bot open_id resolved: ou_xxxxxxxxxxxxx
feishu[default]: starting WebSocket connection...
feishu[default]: WebSocket client started
```

**恭喜！OpenClaw已经连接到飞书了！**

---

### 第五步：完成飞书事件订阅

#### 5.1 配置事件订阅方式

1. 回到飞书开放平台
2. 在左侧菜单，点击"事件与回调"
3. 点击"订阅方式"按钮
4. 选择 **"使用长连接接收事件（推荐）"**
5. 点击"保存"按钮

#### 5.2 添加消息接收事件

1. 点击"添加事件"按钮
2. 在搜索框输入"接收消息"
3. 勾选 **"接收消息 v2.0 (im.message.receive_v1)"**
4. 点击"确认添加"按钮

#### 5.3 重新发布应用

1. 在左侧菜单，点击"版本管理与发布"
2. 点击"创建版本"按钮
3. 填写版本信息：
   - **版本号**：`1.1.0`
   - **更新说明**：添加事件订阅，接收用户消息
4. 点击"保存"按钮
5. 点击"申请发布"按钮
6. 再次确认发布

---

### 第六步：配对与激活（激动人心的时刻！）

#### 6.1 在飞书中找到机器人

1. 打开飞书客户端（手机或电脑都可以）
2. 点击"搜索"框
3. 输入你给机器人起的名字
4. 点击机器人，进入对话窗口

#### 6.2 发送第一条消息

随便发送什么，比如：
- "你好"
- "测试"
- "在吗"

#### 6.3 确认配对

1. 回到云服务器终端
2. 你会看到类似这样的输出：
   ```
   feishu[default]: incoming pairing request from ou_xxxxxxxxxxxxx
   feishu[default]: pairing code: 123456
   feishu[default]: type 'yes' to approve, or anything else to reject
   ```
3. 在终端输入 `yes`，然后按回车

#### 6.4 完成！🎉

回到飞书，你会看到机器人回复你了！

**恭喜！你现在拥有了专属AI员工！**

---

## 💡 使用示例

### 📝 日常办公

#### 写邮件
```
帮我写一封正式的商务邮件：
- 收件人：客户
- 主题：项目进度汇报
- 内容：本周完成了A功能，修复了B bug，下周计划开发C功能
- 语气：专业、友好
```

#### 写周报
```
帮我写一份周报，格式用Markdown：
- 本周工作：完成用户登录模块，修复3个bug
- 遇到的问题：数据库查询性能优化
- 下周计划：开发订单管理模块
```

#### 整理会议纪要
```
帮我整理会议纪要：
会议内容：
1. 讨论了项目进度，目前完成60%
2. 决定使用React作为前端框架
3. 分配了任务：张三负责后端，李四负责前端

请整理成清晰的纪要格式，包括：会议主题、时间、参会人、会议内容、 action items
```

---

### 💻 编程开发

#### 写Python爬虫
```
帮我写一个Python爬虫：
- 目标网站：https://example.com/blog
- 要抓取的数据：文章标题、链接、发布时间、摘要
- 保存到：CSV文件，命名为articles.csv
- 使用：requests + BeautifulSoup
- 要求：加上异常处理和延迟，避免被封
```

#### 写Shell脚本
```
帮我写一个Shell脚本：
- 功能：自动备份/home/user/data目录
- 备份到：/backup/目录，文件名带日期，如backup-2026-03-13.tar.gz
- 保留最近7天的备份，删除7天前的
- 每天凌晨2点执行（帮忙写个crontab）
```

#### Code Review
```
帮我Review这段代码，找出问题并提供优化建议：

function calculateTotal(items) {
  let total = 0;
  for (let i = 0; i < items.length; i++) {
    total += items[i].price;
  }
  return total;
}
```

---

### 🤖 更多示例

想看更多使用示例？查看 [examples.md](./examples.md) 文件！

---

## ❓ 常见问题

### Q: 云服务器配置怎么选？

**A:** 
- 👤 **个人使用**：2核2G足够，首月9.9元最划算
- 👥 **小团队**：建议2核4G，性能更好
- 🏢 **企业使用**：4核8G或更高，支持更多并发
- 💰 **预算有限**：先选2核2G，不够用再升级配置

### Q: CodePlan Lite够用吗？

**A:** 
- ✅ **Lite套餐**：每5小时最多约1200次请求，个人开发者完全够用
- ⚠️ **重度用户**：如果每天都要大量调用，建议升级到Pro套餐
- 🔄 **灵活切换**：可以随时升级或降级套餐，不用担心选错

### Q: 飞书配置失败怎么办？

**A:** 按以下步骤排查：

1. **检查凭证**：确认App ID和App Secret是否正确复制，没有多余空格
2. **检查权限**：确认所有im开头的权限都已开通，状态是"已开通"
3. **查看日志**：执行 `openclaw gateway logs` 查看具体错误信息
4. **重启网关**：执行 `openclaw gateway restart` 重启试试
5. **重新发布**：确认飞书应用已经发布到最新版本

### Q: 如何切换模型？

**A:** 在OpenClaw中，你有多种选择：

- 🔄 **手动切换**：在配置中指定模型，如豆包、GLM、DeepSeek、Kimi等
- 🤖 **Auto模式**：让OpenClaw根据任务自动选择最合适的模型
- 💡 **按需选择**：
  - 写代码：选Doubao或DeepSeek-Coder
  - 写文章：选GLM或Kimi
  - 通用对话：都可以，选你喜欢的

### Q: 成本会一直这么低吗？

**A:** 
- 🎉 **首月特惠**：9.9 + 8.9 = 18.8元，仅限新用户
- 💸 **后续月份**：会恢复原价，但性价比依然很高
- 🔧 **成本控制**：可以根据使用情况随时调整套餐，不用就暂停
- 📊 **实时监控**：在火山引擎控制台可以查看实时消费情况

### Q: 机器人没有回复怎么办？

**A:** 检查清单：

- [ ] 确认云服务器正在运行，没有关机
- [ ] 确认OpenClaw网关正在运行：`openclaw status`
- [ ] 确认飞书应用已经发布到最新版本
- [ ] 确认事件订阅已经配置并发布
- [ ] 查看网关日志：`openclaw gateway logs`
- [ ] 尝试重启网关：`openclaw gateway restart`

### Q: 可以在多个平台使用吗？

**A:** 可以！

- ✅ **飞书**：本教程介绍的平台
- ✅ **钉钉**：OpenClaw也支持钉钉机器人
- ✅ **企业微信**：同样支持企业微信
- ✅ **Telegram**：支持Telegram Bot
- 🔧 **同时使用**：可以配置多个渠道，同一个OpenClaw服务多个平台！

---

## 🎯 进阶技巧

### 技巧1：让AI帮你安装技能

```
帮我安装几个有用的技能：
1. github技能 - 管理GitHub仓库
2. tavily搜索技能 - 联网搜索
3. image-generate技能 - 生成图片
```

### 技巧2：创建自定义工作流

```
帮我创建一个写博客的工作流：
以后我说"写博客"，你就按这个流程：
1. 先问我主题和目标字数
2. 然后列出详细大纲
3. 等我确认大纲后，再开始写正文
4. 写完后让我检查，根据反馈修改
```

### 技巧3：批量处理任务

```
我有这些任务需要处理，请按顺序完成：

任务1：在workspace创建一个叫"my-project"的文件夹
任务2：在里面创建src、docs、tests三个子文件夹
任务3：创建一个README.md文件，写项目说明
任务4：初始化git仓库并提交

每完成一个任务告诉我一声。
```

### 技巧4：让AI自我优化

```
根据我们之前的对话，帮我分析一下：
1. 我的提问方式有什么可以改进的地方？
2. 你的回答方式有什么可以优化的地方？
3. 给出3个具体的改进建议，让我们配合更高效
```

### 技巧5：使用提示词模板

```
帮我创建几个提示词模板，保存到workspace：

1. 代码优化模板 - 用于优化现有代码
2. 文章写作模板 - 用于写技术文章
3. 邮件回复模板 - 用于回复各种邮件
4. 会议纪要模板 - 用于整理会议记录

每个模板要有清晰的结构和占位符。
```

---

## 🌟 成功案例

### 案例1：独立开发者小王

**背景**：小王是一名独立开发者，平时要写代码、写文档、回复邮件，时间不够用。

**使用OpenClaw后**：
- 写代码效率提升3倍，AI帮他写了60%的代码
- 文档自动生成，节省了大量时间
- 邮件交给AI处理，只需要确认发送
- **每月节省50+小时**，可以专注更有价值的工作

### 案例2：小团队创业公司

**背景**：一个5人的创业团队，没有预算招专职运营。

**使用OpenClaw后**：
- 客服工作交给AI机器人，7×24小时在线
- 社交媒体内容自动生成和发布
- 日常报表自动整理和发送
- **相当于招聘了一个24小时工作的实习生**，成本却只有几分之一

### 案例3：学生小李

**背景**：小李是计算机专业学生，要写作业、做项目、准备考试。

**使用OpenClaw后**：
- 作业遇到问题，AI可以详细讲解思路
- 项目代码，AI帮他review和优化
- 考试复习，AI帮他整理知识点
- **学习效率大幅提升**，成绩也提高了！

---

## 🤝 贡献指南

欢迎贡献！让这个教程更好！

### 如何贡献

1. 🍴 Fork本项目
2. 🔧 创建你的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 💾 提交你的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 📤 推送到分支 (`git push origin feature/AmazingFeature`)
5. 🔛 开启一个Pull Request

### 可以贡献什么

- 📝 修正错别字或语法错误
- 💡 添加新的使用示例
- ❓ 补充常见问题和解答
- 🔧 优化教程步骤，让更清晰
- 🌟 分享你的使用经验和案例

### 贡献者名单

感谢所有为这个项目做出贡献的人！

---

## 📄 许可证

本项目采用 **MIT 许可证** - 查看 [LICENSE](LICENSE) 文件了解详情

简单说：你可以自由使用、修改、分发，包括商业用途，只需要保留版权声明。

---

## 🙏 致谢

- [OpenClaw](https://github.com/openclaw/openclaw) - 强大的AI助手框架，让这一切成为可能
- [火山引擎](https://www.volcengine.com/) - 提供稳定、实惠的云服务
- [飞书](https://www.feishu.cn/) - 优秀的企业协作平台，机器人体验很棒
- 所有OpenClaw社区的贡献者 - 感谢你们的付出！

---

## 📞 联系方式

- 📧 **邮箱**：libin_zgc@163.com
- 💬 **飞书**：可以通过飞书联系我
- 🐛 **Issue**：有问题？提交 [GitHub Issue](../../issues)
- 💭 **讨论**：想交流？来 [Discussions](../../discussions)

---

## 🎉 最后

如果这个教程对你有帮助，请：

1. ⭐ **给个Star** - 让更多人看到这个教程
2. 🔗 **分享给朋友** - 好东西要和朋友分享
3. 💬 **留下你的使用体验** - 你的反馈对我很重要
4. 🤝 **参与贡献** - 让这个教程越来越好

---

**祝你使用OpenClaw愉快！愿AI帮你省下更多时间，去做更重要的事！** 🚀

---

*Last updated: 2026-03-13*

*如果本文过时了，欢迎提交PR更新！*
