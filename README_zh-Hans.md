# Telegram Sticker Skill

[OpenClaw](https://github.com/nick1udwig/openclaw) 平台的 Telegram 贴纸技能包——支持贴纸搜索、发送与接收的完整工作流。

[English](./README.md)

## 功能概述

- **🔍 贴纸搜索** — 在本地贴纸缓存中按视觉描述关键词搜索贴纸
- **📤 贴纸发送** — 通过 Telegram 频道向指定对话发送贴纸
- **📥 贴纸接收** — 处理接收到的贴纸，优先使用缓存描述而非重复识别

## 前置条件

- 已部署 [OpenClaw](https://github.com/nick1udwig/openclaw) 平台
- 已配置 Telegram 频道
- 在 OpenClaw 配置中启用贴纸功能：

```json
{
  "channels": {
    "telegram": {
      "actions": {
        "sticker": true
      }
    }
  }
}
```

## 安装

将 `telegram-sticker/` 目录复制到 OpenClaw 的技能目录中（通常为 `~/.openclaw/skills/`），或通过 OpenClaw 的技能管理机制进行安装。

## 贴纸缓存

贴纸数据存储在 `~/.openclaw/telegram/sticker-cache.json`，结构如下：

| 字段 | 说明 |
|------|------|
| `fileUniqueId` | Telegram 贴纸稳定标识符，用作缓存键和去重 |
| `fileId` | 发送凭证，`sticker` 动作的必要参数。必须从缓存读取，不可硬编码 |
| `emoji` | 关联的表情符号，辅助匹配 |
| `setName` | 贴纸包名称，标识贴纸来源 |
| `description` | 多模态模型生成的英文视觉描述，是 `sticker-search` 的主要匹配字段 |
| `cachedAt` | ISO 8601 缓存时间戳 |
| `receivedFrom` | 引入该贴纸的来源频道和用户 |

## 工作流

### 发送贴纸

```
确定发送意图 → 构建英文关键词搜索 → sticker-search → 检查匹配结果
  ├── 匹配成功 → sticker 动作（使用缓存中的 fileId）
  └── 无合适匹配 → 回退为文字回复
```

### 接收贴纸

```
收到贴纸消息 → 检查 Sticker.cachedDescription
  ├── 有缓存描述 → 直接使用，自然回复
  └── 无缓存 → sticker-search 查找本地缓存
       └── 仍未找到 → 多模态识别（如平台支持）
```

## 搜索查询建议

由于缓存中的 `description` 字段由多模态模型以英文生成，推荐使用简短的英文视觉/情感关键词：

| 意图 | 推荐查询 |
|------|----------|
| 温和同意 | `gentle smile` |
| 开心打招呼 | `happy waving` |
| 害羞/尴尬 | `blushing shy` |
| 安慰回应 | `warm smile comforting` |
| 兴奋 | `excited sparkling eyes` |
| 难过/道歉 | `crying sorry` |

## 限制

- `sticker` 和 `sticker-search` 仅适用于 Telegram
- 静态 WEBP 贴纸支持完整流程（接收 → 缓存 → 搜索 → 发送）
- 动画 TGS 和视频 WEBM 贴纸在接收时会被跳过
- `fileId` 必须从缓存/搜索结果中读取，不可硬编码或猜测

## 许可证

MIT License © 2026 CnBarrier

详见 [LICENSE](./LICENSE)
