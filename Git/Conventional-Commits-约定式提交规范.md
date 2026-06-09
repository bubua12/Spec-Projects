# Conventional Commits 约定式提交规范

> 官方网站：https://www.conventionalcommits.org/
> 当前版本：v1.0.0

---

## 一、什么是约定式提交

约定式提交是一种基于提交信息的轻量级约定。它提供了一组简单的规则来创建清晰的提交历史，使得自动化工具（如 changelog 生成器、版本管理工具）能够更容易地工作。

提交信息格式：

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

完整示例：

```
fix(parser): 修复数组解析时的空指针异常

当输入为空数组时，parser 未做空值检查导致 panic。

Closes #123
```

---

## 二、提交类型（Type）

### 核心类型

| 类型 | 英文 | 含义 | 示例 |
|------|------|------|------|
| `feat` | Feature | **新功能** | `feat(auth): 新增 OAuth2.0 认证模块` |
| `fix` | Bug Fix | **修复 Bug** | `fix(redis): 修复连接池泄漏问题` |
| `docs` | Documentation | **文档变更** | `docs: 更新 README 安装说明` |
| `style` | Style | **代码格式**（不影响逻辑） | `style: 统一缩进为 4 空格` |
| `refactor` | Refactor | **重构**（既不修 Bug 也不加功能） | `refactor(mysql): 提取公共查询方法` |
| `perf` | Performance | **性能优化** | `perf(k8s): 优化 Pod 列表查询缓存` |
| `test` | Test | **测试相关** | `test: 新增 loki 查询单元测试` |
| `build` | Build | **构建系统/依赖变更** | `build: 升级 mcp-go 到 v0.43.2` |
| `ci` | CI/CD | **CI 配置变更** | `ci: 新增 GitHub Actions 自动构建` |
| `chore` | Chore | **杂务**（不修改 src 或 test） | `chore: 更新 .gitignore` |
| `revert` | Revert | **回滚** | `revert: 回滚 feat(auth) 认证模块` |

### 如何选择类型

```
是否新增了功能？
  → 是 → feat
  → 否 → 是否修复了 Bug？
              → 是 → fix
              → 否 → 是否改了代码逻辑？
                        → 是 → refactor / perf
                        → 否 → 是否改了测试？
                                  → 是 → test
                                  → 否 → 是否改了文档？
                                            → 是 → docs
                                            → 否 → chore / style / build / ci
```

---

## 三、作用域（Scope）

可选，用于说明提交影响的范围，用括号括起来：

```
feat(kubernetes-mcp-server): 新增 DaemonSet 管理工具
fix(redis-mcp-server): 修复连接超时未生效的问题
docs(security): 更新认证架构文档
```

作用域通常是：

- **模块名**：`feat(loki-mcp-server)`, `fix(mysql-mcp-server)`
- **功能区域**：`feat(auth)`, `refactor(connection-pool)`
- **文件/目录**：`docs(README)`, `chore(Dockerfile)`

---

## 四、描述（Description）

紧跟在 `type(scope):` 后面，是一句话的简短描述：

### 规则

1. **使用祈使语气**（动词开头，像命令一样）
   - ✅ `fix: 修复连接超时问题`
   - ❌ `fix: 修复了连接超时问题`
   - ❌ `fix: 修复连接超时的问题中`

2. **首字母小写**（英文场景）
   - ✅ `fix: resolve connection timeout`
   - ❌ `fix: Resolve connection timeout`

3. **不加句号**
   - ✅ `feat: 新增 Redis 集群支持`
   - ❌ `feat: 新增 Redis 集群支持。`

4. **控制在 50 个字符以内**（建议，不是强制）

---

## 五、正文（Body）

可选，用于详细描述提交的内容和动机：

```
fix(redis): 修复连接池耗尽问题

连接池在高并发场景下未正确释放空闲连接，
导致连接数逐渐增长直到耗尽。

增加空闲连接超时回收机制，超过 30 秒未使用的连接自动关闭。
```

### 写作建议

- 说明 **为什么** 做这个改动（动机）
- 说明 **怎么做** 的（实现方式，如果有意义的话）
- 与改动前的行为做对比

---

## 六、页脚（Footer）

可选，用于关联 Issue、标注破坏性变更等：

### 关联 Issue

```
fix: 修复内存泄漏

Closes #123
Fixes #456
Resolves #789
```

常用关键词（不区分大小写）：

| 关键词 | 含义 |
|--------|------|
| `Closes #123` | 合并后自动关闭 Issue #123 |
| `Fixes #123` | 同上 |
| `Resolves #123` | 同上 |
| `Refs #123` | 关联但不关闭 |

### 破坏性变更（Breaking Changes）

用 `BREAKING CHANGE:` 标注，或者在 type 后加 `!`：

```
feat!: 重构认证接口，移除旧版 API

BREAKING CHANGE: 移除了 /auth/legacy 接口，
所有客户端需迁移到 /auth/v2。
```

```
fix(api)!: 变更响应格式

BREAKING CHANGE: 响应体从 {data: ...} 改为 {code, data, message}
```

---

## 七、完整示例

### 最简单

```
feat: 新增 health_check 工具
```

### 带作用域

```
fix(mysql-mcp-server): 修复慢查询超时未生效
```

### 带正文

```
refactor(kubernetes-mcp-server): 提取 Pod 诊断逻辑到独立模块

将原先散落在 handler 中的 Pod 健康检查逻辑
统一提取到 tools/diagnose.go 中，便于复用和测试。
```

### 带 Issue 关联

```
fix(prometheus-mcp-server): 修复 PromQL 查询特殊字符转义

URL 编码未处理花括号 {}，导致包含标签过滤的查询失败。

Fixes #42
```

### 破坏性变更

```
feat(auth-gateway)!: 重构权限模型

BREAKING CHANGE: 权限检查从二级(Server→Tool)改为三级(Server→Tool→参数)，
已注册的客户端需重新配置 permissions 字段。
```

### 多行页脚

```
fix: 修复多处内存泄漏

Refs #100
Refs #102
Reviewed-by: Zhang San
```

---

## 八、与语义化版本（SemVer）的配合

约定式提交天然支持 SemVer 版本管理：

| 提交类型 | SemVer 影响 | 版本变更 |
|----------|-------------|----------|
| `feat` | MINOR（新功能，向后兼容） | `1.0.0` → `1.1.0` |
| `fix` | PATCH（Bug 修复） | `1.0.0` → `1.0.1` |
| `BREAKING CHANGE` | MAJOR（破坏性变更） | `1.0.0` → `2.0.0` |
| `docs` / `chore` / `style` 等 | 无版本变更 | — |

常用自动化工具：

- **standard-version** / **release-please**：根据提交记录自动生成 changelog 和版本号
- **commitlint**：在 git hook 中校验提交信息格式
- **husky**：管理 git hooks

---

## 九、常见问题

### Q: chore 和 refactor 怎么区分？

- `refactor`：改了代码，但功能行为不变
- `chore`：没改业务代码（改配置、改 CI、清文件等）

### Q: 中文还是英文？

两种都行，团队统一即可。中文项目用中文描述更直观：

```
feat: 新增 Redis 集群监控工具
fix: 修复连接池泄漏
```

### Q: scope 一定要写吗？

不是必须的。如果改动影响整个项目或者不好归类，可以省略：

```
fix: 修复全局日志格式问题
```

### Q: 一个提交可以包含多个 type 吗？

不建议。一个提交做一件事，保持原子性。如果同时有 feat 和 fix，拆成两个提交。

---

## 十、快速参考卡片

```
┌──────────────────────────────────────────────────────┐
│  <type>[optional scope]: <description>               │
│                                                      │
│  type:                                               │
│    feat     新功能                                    │
│    fix      Bug 修复                                  │
│    docs     文档                                      │
│    style    格式（不影响逻辑）                          │
│    refactor 重构（不改功能）                            │
│    perf     性能优化                                   │
│    test     测试                                      │
│    build    构建/依赖                                  │
│    ci       CI/CD                                    │
│    chore    杂务                                      │
│    revert   回滚                                      │
│                                                      │
│  scope: 模块名 / 功能区域（可选）                       │
│                                                      │
│  description: 祈使语气，首字母小写，不加句号             │
│                                                      │
│  BREAKING CHANGE: 破坏性变更用 ! 或 footer 标注        │
└──────────────────────────────────────────────────────┘
```
