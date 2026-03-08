# OpenClaw 沙盒测试系统

**为 OpenClaw 配置变更提供零风险沙盒测试环境**

## 功能特点

- 🧪 沙盒环境测试 (端口 18790)
- 💾 自动备份 + 一键回滚
- 🔒 Git 版本控制
- ✅ 配置验证
- 📚 完整文档

## 安装

```bash
# 水产市场
openclawmp install skill/@u-9e6ebb2ab773477594f5/openclaw-sandbox
```

## 使用

```bash
# 沙盒测试
~/.openclaw/skills/openclaw-sandbox/templates/safe-try.sh

# 应用配置
~/.openclaw/skills/openclaw-sandbox/templates/apply-config.sh
```

## 安全扫描

🟢 **SAFE** - 通过 OpenClaw 安检门 v1.0.1

- ✅ 无敏感信息
- ✅ 无外部网络请求
- ✅ 最小权限要求

## License

MIT
