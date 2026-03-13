# 快速开始指南 ⚡

> 本文档提供最精简的步骤，帮你在20分钟内快速上手！

---

## 🚀 超快速版（5步搞定）

### 1️⃣ 购买云服务器（5分钟）

访问：https://www.volcengine.com/activity/clawdbot

- 选择：2核2G配置
- 选择：预装OpenClaw镜像
- 支付：9.9元（首月）

### 2️⃣ 订阅CodePlan（2分钟）

访问：https://www.volcengine.com/activity/codingplan-feishu

- 选择：Lite套餐
- 支付：8.9元（首月）
- 保存：API Key

### 3️⃣ 创建飞书机器人（5分钟）

1. 访问 https://open.feishu.cn/
2. 创建企业自建应用
3. 添加机器人能力
4. 复制 App ID 和 App Secret
5. 开通权限：`im:message` 等
6. 发布版本 1.0.0

### 4️⃣ 配置OpenClaw（5分钟）

```bash
# 登录云服务器
# 安装飞书插件
openclaw plugins install @m1heng-clawd/feishu

# 编辑配置文件
nano ~/.openclaw/openclaw.json
# 添加你的 App ID 和 App Secret

# 重启网关
openclaw gateway restart
```

### 5️⃣ 完成配对（3分钟）

1. 在飞书中找到机器人
2. 发送任意消息
3. 在云服务器终端确认配对
4. 完成！🎉

---

## ✅ 检查清单

在开始之前，请确认：

- [ ] 已注册火山引擎账号
- [ ] 已完成实名认证
- [ ] 已注册飞书账号
- [ ] 准备好20分钟时间

---

## 💡 提示

- 如果遇到问题，先看 [常见问题](./README.md#-常见问题)
- 详细步骤请查看 [主README](./README.md)
- 需要帮助？提交 Issue！

---

**祝你使用愉快！🚀**
