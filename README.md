# 从零开始答OpenClaw 🚀

> 新用户首月仅需 **18.8元**（9.9元云服务器 + 8.9元CodePlan Lite），20分钟拥有专属AI员工！

[![GitHub stars](https://img.shields.io/github/stars/libin4openclaw/从零开始答openclaw?style=social)](https://github.com/libin4openclaw/从零开始答openclaw/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/libin4openclaw/从零开始答openclaw?style=social)](https://github.com/libin4openclaw/从零开始答openclaw/network/members)
[![GitHub license](https://img.shields.io/github/license/libin4openclaw/从零开始答openclaw)](https://github.com/libin4openclaw/从零开始答openclaw/blob/main/LICENSE)

---

## 📖 目录

- [为什么选择这个方案？](#-为什么选择这个方案)
- [前置准备](#-前置准备)
- [详细教程](#-详细教程)
- [常见问题](#-常见问题)
- [使用技巧](#-使用技巧)
- [贡献指南](#-贡献指南)

---

## 💡 为什么选择这个方案？

### 🎯 成本极低
- **云服务器**：首月仅需 9.9元
- **CodePlan Lite**：首月仅需 8.9元
- **总计**：18.8元就能拥有专属AI员工！

### ⚡ 部署超快
- 火山引擎一键安装OpenClaw
- 飞书机器人5分钟配置完成
- 全程20分钟即可开始使用

### 🔧 功能强大
- 支持豆包、GLM、DeepSeek、Kimi等主流模型
- 支持Claude Code、Cursor、Cline等编程工具
- 7×24小时在线，随时响应你的需求

---

## 📋 前置准备

在开始之前，请确保你已经：

1. ✅ 注册火山引擎账号（https://www.volcengine.com/）
2. ✅ 注册飞书账号（https://www.feishu.cn/）
3. ✅ 准备好身份证（用于实名认证）

---

## 🚀 详细教程

### 第一步：购买火山引擎云服务器

1. 访问火山引擎OpenClaw专属页面：https://www.volcengine.com/activity/clawdbot
2. 选择配置：
   - **推荐配置**：2核2G（个人使用足够）
   - **操作系统**：选择预装OpenClaw的镜像
3. 完成支付（首月9.9元）
4. 等待云服务器创建完成（约3-5分钟）

### 第二步：订阅CodePlan Lite

1. 访问CodePlan页面：https://www.volcengine.com/activity/codingplan-feishu
2. 选择 **Lite套餐**
3. 完成支付（首月8.9元）
4. 获取API Key（后续配置需要）

### 第三步：配置飞书机器人

#### 3.1 创建飞书应用

1. 登录飞书开放平台：https://open.feishu.cn/
2. 点击"创建企业自建应用"
3. 填写应用名称（如"我的AI助手"）
4. 点击"创建"

#### 3.2 启用机器人能力

1. 在应用页面，点击"添加应用能力"
2. 选择"机器人"
3. 配置机器人名称和头像
4. 点击"添加"

#### 3.3 获取应用凭证

1. 进入"凭证与基础信息"页面
2. 复制 **App ID** 和 **App Secret**（保存好，后续需要）

#### 3.4 配置权限

1. 进入"权限管理"页面
2. 点击"批量导入/导出权限"
3. 粘贴以下JSON：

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

4. 点击"确认"

#### 3.5 首次发布应用

1. 进入"版本管理与发布"页面
2. 点击"创建版本"
3. 填写版本号：`1.0.0`
4. 填写更新说明："初始版本"
5. 点击"保存"
6. 点击"申请发布"
7. 飞书个人版应用免审核，提交后自动通过

### 第四步：配置OpenClaw

#### 4.1 登录云服务器

1. 在火山引擎控制台找到你的云服务器
2. 点击"远程连接"
3. 使用VNC或SSH登录

#### 4.2 安装飞书插件

在终端中执行：

```bash
openclaw plugins install @m1heng-clawd/feishu
```

#### 4.3 编辑配置文件

编辑 `~/.openclaw/openclaw.json`：

```bash
nano ~/.openclaw/openclaw.json
```

添加以下配置：

```json
{
  "channels": {
    "feishu": {
      "default": {
        "appId": "你的App ID",
        "appSecret": "你的App Secret"
      }
    }
  }
}
```

#### 4.4 重启OpenClaw网关

```bash
openclaw gateway restart
```

看到类似输出表示成功：

```
feishu[default]: bot open_id resolved: ou_xxxxxxxxxxxxx
feishu[default]: starting WebSocket connection...
feishu[default]: WebSocket client started
```

### 第五步：完成飞书事件订阅

#### 5.1 配置事件订阅

1. 返回飞书开放平台
2. 进入"事件与回调"页面
3. 点击"订阅方式"
4. 选择"使用长连接接收事件（推荐）"
5. 点击"保存"

#### 5.2 添加消息接收事件

1. 点击"添加事件"
2. 搜索"接收消息"
3. 勾选"接收消息 v2.0 (im.message.receive_v1)"
4. 点击"确认添加"

#### 5.3 重新发布应用

1. 进入"版本管理与发布"页面
2. 点击"创建版本"
3. 填写版本号：`1.1.0`
4. 填写更新说明："添加事件订阅"
5. 点击"保存"
6. 点击"申请发布"

### 第六步：配对与激活

1. 打开飞书客户端
2. 找到你创建的机器人
3. 发送任意消息
4. 回到云服务器终端
5. 你会看到一个配对码
6. 在终端输入 `yes` 确认配对
7. 完成！🎉

---

## ❓ 常见问题

### Q: 云服务器配置怎么选？

**A:** 
- 个人使用：2核2G足够
- 团队使用：建议2核4G或4核8G
- 预算有限：2核2G首月9.9元最划算

### Q: CodePlan Lite够用吗？

**A:** 
- Lite套餐：每5小时最多约1200次请求
- 个人开发者：完全够用
- 重度用户：建议升级到Pro套餐

### Q: 飞书配置失败怎么办？

**A:** 
1. 检查App ID和App Secret是否正确
2. 确认权限是否都已开通
3. 查看OpenClaw日志：`openclaw gateway logs`
4. 重启网关：`openclaw gateway restart`

### Q: 如何切换模型？

**A:** 
在OpenClaw配置中，你可以：
- 自由切换豆包、GLM、DeepSeek、Kimi等模型
- 开启Auto模式让OpenClaw自动选择
- 根据任务类型选择最合适的模型

### Q: 成本会一直这么低吗？

**A:** 
- 首月是新用户特惠：9.9 + 8.9 = 18.8元
- 后续月份会恢复原价，但性价比依然很高
- 可以根据使用情况随时调整套餐

---

## 💪 使用技巧

### 技巧1：让AI帮你写代码

```
帮我用Python写一个爬虫，抓取某某网站的数据
```

### 技巧2：让AI帮你管理文件

```
在workspace目录下创建一个项目文件夹，然后初始化git
```

### 技巧3：让AI帮你搜索资料

```
搜索一下OpenClaw的最新教程
```

### 技巧4：让AI帮你写邮件

```
帮我写一封正式的商务邮件，主题是XXX
```

### 技巧5：安装更多技能

```
安装github技能
安装tavily搜索技能
安装image-generate技能
```

---

## 🤝 贡献指南

欢迎提交Issue和Pull Request！

1. Fork本项目
2. 创建你的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交你的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启一个Pull Request

---

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

---

## 🙏 致谢

- [OpenClaw](https://github.com/openclaw/openclaw) - 强大的AI助手框架
- [火山引擎](https://www.volcengine.com/) - 提供稳定的云服务
- [飞书](https://www.feishu.cn/) - 优秀的企业协作平台

---

## 📞 联系方式

如有问题，欢迎提交Issue！

---

**如果这个教程对你有帮助，请给个Star ⭐ 支持一下！**

---

*Last updated: 2026-03-13*
