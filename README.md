# tdesign-ai-core

TDesign AIGC 领域框架无关的核心 SDK 集合。

## 定位

本仓库提供框架无关的 AIGC 核心能力。组件库可通过 npm 包或 Git Submodule 接入聊天引擎。

## 包结构

| 包                     | npm 名                    | 说明                                                                     |
| ---------------------- | ------------------------- | ------------------------------------------------------------------------ |
| `packages/chat-engine` | `@tdesign/ai-chat-engine` | 聊天引擎核心：消息管理、流式处理、协议适配（AG-UI / OpenClaw）、事件总线 |
| `packages/shared`      | `@tdesign/ai-shared`      | 跨引擎公共工具：EventEmitter、Logger、JSON Patch                         |

## 架构

```
tdesign-ai-core (本仓库, 框架无关)
├── @tdesign/ai-shared         ← 公共工具层
└── @tdesign/ai-chat-engine    ← 聊天引擎核心
    ├── ChatEngine (Facade)
    ├── EventBus (Pub/Sub)
    ├── Store (Reactive State, immer)
    ├── StreamHandlers (Strategy: Default / AGUI / OpenClaw)
    ├── Adapters (AGUI / OpenClaw / json-render / A2UI)
    └── Server (SSE Client / WebSocket Client / Batch)
```

## 使用聊天引擎

```bash
pnpm add @tdesign/ai-chat-engine immer@^10
```

```typescript
import ChatEngine, { type ChatServiceConfig } from '@tdesign/ai-chat-engine';
```

`@tdesign/ai-chat-engine` 的包入口统一指向 `dist`。默认导入使用 `dist/index.mjs`，类型声明为 `dist/index.d.mts`，`@tdesign/ai-chat-engine/iife` 指向浏览器脚本 `dist/index.iife.js`。

### 通过 Git Submodule 联调

```bash
git submodule add https://github.com/TDesignOteam/tdesign-ai-core.git packages/ai-core
```

将子模块的包目录加入宿主仓库的 `pnpm-workspace.yaml`，并在使用方将 `@tdesign/ai-chat-engine` 的依赖版本设为 `workspace:*`。

```yaml
packages:
  - 'packages/ai-core/packages/*'
```

首次使用和更新源码后，在子模块目录安装依赖并构建，再启动宿主项目。

```bash
pnpm -C packages/ai-core install
pnpm -C packages/ai-core build
```

如需直接联调源码，请在宿主项目的构建工具和 TypeScript 配置中将包名映射到 `packages/ai-core/packages/chat-engine/index.ts`。

## 开发

### 环境要求

- Node.js `^22.22.1 || >=24.11.0`（见 `.node-version`）
- pnpm `12.30.1`

### 常用命令

```bash
pnpm install        # 安装依赖
pnpm build          # 递归构建各 workspace 包（chat-engine）
pnpm type-check     # TypeScript 类型检查
pnpm lint           # ESLint 检查
pnpm lint:fix       # ESLint 自动修复
pnpm format         # Prettier 格式化
pnpm format:check   # Prettier 格式检查
pnpm verify         # 构建 + 类型 + lint + format 一键校验
```

### 打包

`prepack` 会重新构建聊天引擎。npm 和 pnpm 打包时均使用 `packages/chat-engine/package.json` 顶层声明的入口。

## License

MIT
