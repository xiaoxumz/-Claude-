# DDS Hub - 呆呆兽 Claude 中转站 | Claude API 国内加速中转

[![DDS Hub](https://img.shields.io/badge/官网-ddshub.cc-blue)](https://www.ddshub.cc/)
[![Claude Max 号池](https://img.shields.io/badge/Claude%20Max-满血支持-brightgreen)](https://www.ddshub.cc/)
[![低延迟](https://img.shields.io/badge/延迟-极低-orange)](https://www.ddshub.cc/)

**DDS Hub（ddshub.cc）** —— 专注 **Claude** 的国内专业 API 中转站  
提供稳定、高速、低延迟的 **Claude Max 号池**，专为企业与个人开发者打造。

> **解决国内访问 Claude 的所有痛点**：网络限制、高延迟、账号易封、价格高昂  
> **官方原价体验**，价格更亲民，支持开发票！

---

## ✨ 为什么选择 DDS Hub？

- **Claude Max 满血号池**：稳定使用 Claude 3.5 / 4 / Opus / Sonnet 等顶级模型
- **国内直连加速**：极低延迟，无需魔法工具，直连 Anthropic 官方
- **不封号保障**：高质量号池 + 智能负载均衡，大幅降低封号风险
- **兼容官方 API**：完全兼容 Anthropic Claude 官方格式，可无缝接入 Cursor、Claude Code、自定义项目等
- **企业/个人皆宜**：支持高并发、企业级使用，也适合个人开发者
- **支持开发票**：正规发票（增值税普通/专用发票），方便企业报销
- **支付便捷**：支付宝、微信、爱发电等多种方式

**官网地址**： [https://www.ddshub.cc/](https://www.ddshub.cc/)

---

## 🚀 核心优势

| 功能               | DDS Hub          | 其他中转站       |
|--------------------|------------------|------------------|
| Claude Max 支持    | ✅ 满血稳定      | 部分限制        |
| 国内访问延迟       | ✅ 极低          | 中高            |
| 封号风险           | ✅ 极低          | 较高            |
| 官方 API 兼容性    | ✅ 完美          | 一般            |
| 支持开发票         | ✅ 支持          | 大多不支持      |
| 并发支持           | ✅ 企业级        | 有限            |

---

## 📋 如何开始使用

1. 访问官网注册账号 → [ddshub.cc](https://www.ddshub.cc/)
2. 充值后获取专属 **API Key**
3. 在你的项目中将 base_url 改为 `https://www.ddshub.cc/v1`（或按照官网文档配置）
4. 正常调用 Claude 官方 Messages API 即可

**示例（Python）**：

```python
# 呆呆兽 Hub - Claude Code 加速配置
export ANTHROPIC_AUTH_TOKEN="sk-ant-xxxxxxxxxxxxxxxx"   # 替换为你的 API Key
export ANTHROPIC_BASE_URL="https://www.ddshub.cc"
