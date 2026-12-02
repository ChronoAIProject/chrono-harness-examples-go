# chrono-harness-examples-go

可实际运行的宿主接入样例，用不同语言和目录检验显式登记、DELTA 选测和统一入口。

`engine/rates/` 是 Go 库；`verification/contracts/` 是独立测试 module。两个项目均没有 go.sum，也没有根工作区。

## 运行

### Copier 组件

新检出使用 `mise trust`，再运行以下任务：

```sh
mise run harness-setup
mise run harness-check
```

`harness-setup` 先通过 Copier 渲染的 `.chrono-harness/install-tools.sh` 和两份 mise 配方校验安装 21 个默认组件，再运行本仓 `all` bootstrap profile。组件版本与平台摘要由 mise 配方固定。仓库答案由 Copier 9.19.1 从 `chrono-harness/chrono-harness-copier@584769f3403d332c9c3851380082ad36b5ba70a2` 生成，详见 `.chrono-harness/template-answers.yml`。

`harness-check` 直接转发本仓的 `.chrono-harness/bin/chrono-harness check`。CI 通过该二进制的单元和汇总参数按需安装并执行现有检查。组件的 mise 安装与 scoped 检查的预构建发行各有固定版本，后者的机器入口仍由两套平台政策选择。

Copier 的 `generate_check` 设为 false，由 `.github/workflows/chrono-ci.yml` 提供 `chrono / collection`。通用 scaffold 的单作业检查会与目前的 `rates`、`harness` 和汇总绑定冲突。宿主的指令 manifest 由本仓的 `chrono-instructions generate` 消费，安装任务沿用这个所有权，避开会拒绝本地 manifest 的 `sync-rules`。此样例继续由现有工作流提供验证，Copier 答案关闭了额外的 Dependabot 和路线图自动化。

FILEMAP 将安装器和两份可执行 mise 配方登记为安装实现。安装器读取版本、平台、URL、摘要和已有工具选择，运行 mise 并验证执行物。动态选版写入 `.chrono-harness/state/tool-selection/versions.toml`，由选版配方读取。其生成准入逻辑归 Copier 的 `verification/install_target.rs` 整 crate 证明和 `tests/check.sh`，范围是组件选择、平台和路径观察、摘要比较及发布选择判据。本仓通过实际安装和 scoped 检查验收接入，Go、Python、宿主转发及 workflow 的验证归本仓的原生测试与生成器。[固定 Copier 实施合同](https://github.com/chrono-harness/chrono-harness-copier/blob/584769f3403d332c9c3851380082ad36b5ba70a2/docs/template-implementation.md)

Copier 的 `pr.json` 为选装的 `chrono-pr` 指定 `dev` 与 `chrono / collection`。会创建 `.chrono-harness/pr-reminders.sqlite3` 的 PR 操作应在独立检出运行，原生检查会拒绝产物目录之外的未跟踪输入。

### 原生单元与汇总入口

需要 Git、Python ≥3.9、curl 和可下载固定发布/SDK 的网络。harness 使用 [chrono-harness v0.1.5-dev.44628055357.1.g342afa795c39b8273588ecf07f1acb89e843ae0d](https://github.com/ChronoAIProject/chrono-harness/releases/tag/v0.1.5-dev.44628055357.1.g342afa795c39b8273588ecf07f1acb89e843ae0d) 的预构建二进制；`.chrono-harness/distribution.json` 锁定发布清单、平台与摘要，生成的 `install.sh` 执行统一安装。宿主不保留 harness 源码包，不需要 Rust。Go 的发行地址和摘要登记在 `.chrono-harness/sdk/go.json`。这些文件只触发 `rates` 单元，同时决定其 SDK 下载缓存键。支持 macOS arm64 和 Linux x86_64。

```sh
python3 .chrono-harness/bootstrap.py . --profile rates
.chrono-harness/bin/chrono-harness check --unit rates
```

候选必须是当前干净提交。schema4 的 `canonical_check` 负责选择 profile 与本地／CI 输入，不手传基线、候选或配置。普通完整检查为 `.chrono-harness/bin/chrono-harness check`；显式单元使用 `--unit ID`，汇总为无值 `--collect`。CI 在相同入口设置 `CHRONO_CHECK_SOURCE=ci`。单元报告由工具写入 `.chrono-harness/state/units/<单元ID>/check.json`，SDK 观察见 bootstrap-result.json；相同命令不证明完整环境相同。

每个 profile 明确选择 Git 版本探测。`bootstrap-result.json` 的 `tools` 记录所选
probe 的实际调用路径、解析目标、执行物前后摘要，以及原始输出、摘要和退出码；
探测失败或执行物改变时保留失败结果并退出非零。调用别名保留，不因采集身份而改用
目标文件名。这里的 `passed` 只表示启动与所选探测成功，不是 harness 检查或完整
输入闭包的判词。这些读数供 AI 显式更新工具登记，程序不自动更新预期版本、改写配置或赋予政策准入。

## 独立单元与汇总

`.chrono-harness/ci/units.json` 是 CI 的唯一生成源。一个父 workflow 先按显式 DELTA 登记检测影响，再运行选中的独立 job；SDK profile、checkout、报告与重跑边界分别登记，不按语言或目录猜测。

| 单元 ID | 完整测试计划 | 当前 workflow |
|---|---|---|
| `rates` | `test:rates-tests` | `.github/workflows/chrono-ci.yml` |
| `harness` | `test:bootstrap-tests` | `.github/workflows/chrono-ci.yml` |

`chrono / collection` 下载同一候选、事件和基线的原始结果，然后调用相同入口汇总：

```sh
python3 .chrono-harness/bootstrap.py . --profile collection
.chrono-harness/bin/chrono-harness check --collect
```

汇总不重跑业务测试。缺失、重复、陈旧、失败或绑定不一致的结果须失败。单元未选中只表示本次 DELTA 无需运行其测试，不代表其他单元通过。原件显式包括隐藏的 `.chrono-harness/state/`，报告上限保持 manifest 1 MiB、单报告 64 MiB。独立 job 互不取消；通过原 workflow 的失败作业重跑恢复，不另造轮询器。

## 登记与验收

- `engine/rates/rate.go` → `test:rates-tests`。
- README.md 修改 → 不运行产品测试；未登记文件 → 失败；实际测试非零 → harness 非零。
- 项目配对、命令参数和依赖均在 `.chrono-harness/` 登记；不从扩展名、import、module 或目录推断选测。
- `CLAUDE.md` 由原子规则生成；`AGENTS.md` 是其相对符号链接。修改指令源后运行 `.chrono-harness/bin/chrono-instructions generate --host-root .`。
- CI 修改入口是 `.chrono-harness/ci/units.json`；运行 `.chrono-harness/bin/chrono-ci generate --host-root . --config .chrono-harness/ci/units.json`。受管工作流由 `chrono-ci verify` 检查。PR 覆盖 dev 和 integration/**，检查固定合并候选；dev push 按事件 before/after 检查真实落地变化。

Git 未跟踪清单排除显式登记生成目录的内容，避免 SDK 与状态产物耗尽清单输出上限。未登记的忽略文件、相邻路径、被跟踪修改，以及替代目录的文件／符号链接仍须检查；它不自动发现归属或依赖。

## 当前边界

本仓运行现役 `chrono-ci-check/v3` scoped profile，验证实际命令、显式选测、干净快照和退出结果。它不冒充完整七判官治理，不证明工具链输入闭包完整或测试依赖无遗漏。该版本的通用 projects 判官已允许省略 manifest/lock/root 并接受任意显式 action；语言专属检查由可选适配器承载。本仓完整治理的接入仍未完成。

本地与 CI 通过相同 bootstrap 从公开 Release 校验安装；不需要跨仓凭据。安装结果见 `.chrono-harness/state/distribution.json`，语言 SDK 版本另见 `bootstrap-result.json`。成本暂未测量，登记为 unknown。

[主库与示例索引](https://github.com/ChronoAIProject/chrono-harness/blob/dev/docs/examples.md) 列出 Go、TS 和混合语言宿主。

## Registered worktrees

The pinned release also installs `chrono-worktree`. The host policy is
`.chrono-harness/worktree.json`; shared registries explicitly declare `dev`,
`feature/`, `integration/`, file ownership and artifacts. Project and FILEMAP
registrations have one owner; directory names and languages do not select work.

The pinned release supports the adopted v2 policy. Successful creation
or reconstruction publishes the finalized original report and
`.chrono-harness/state/origin.json` in the new destination. Both branch kinds use
the `integration` check role; local context and collection manifest paths are
`.chrono-harness/state/local/context.json` and
`.chrono-harness/state/collection/manifest.json`. The source and fetched target
`dev` must carry the same committed policy before starting a lane. Existing lanes
without an origin receipt need reconstruction from an adopted source; no origin
evidence is synthesized. Full governance requires separate full-host activation; schema4 short commands select this host’s scoped profile.

```sh
.chrono-harness/bin/chrono-worktree start --host-root . --config .chrono-harness/worktree.json --kind feature --name change --path ../my-change
```

The destination must not exist. `reconstruct` uses the same arguments plus
`--plan .chrono-harness/state/reconstruction.json`, with explicit fixed base and
candidate OIDs and a complete carry/retire path list. See the
[worktree contract](https://github.com/ChronoAIProject/chrono-harness/blob/v0.1.5-dev.44628055357.1.g342afa795c39b8273588ecf07f1acb89e843ae0d/docs/worktree.md).
Creation/reconstruction records actual Git results and preserves old work;
reconstruction stages changes and requires a new commit and the canonical check.
PR creation and merge remain caller-owned. Shared full-governance
registries are proposed; worktree use does not activate them or establish full
input closure, freshness certification or deterministic local/CI parity.

## Registered maintenance

The same installed `chrono-worktree` consumes explicit maintenance plans under
`.chrono-harness/state/` with the registered `.chrono-harness/worktree.json`:

```sh
.chrono-harness/bin/chrono-worktree recover --host-root . --config .chrono-harness/worktree.json --plan .chrono-harness/state/recover.json
.chrono-harness/bin/chrono-worktree cleanup --host-root . --config .chrono-harness/worktree.json --plan .chrono-harness/state/cleanup.json
.chrono-harness/bin/chrono-worktree cleanup-fetch --host-root . --config .chrono-harness/worktree.json --plan .chrono-harness/state/cleanup-fetch.json
```

Recovery validates the original failure, reconciled HEAD/index and owned lock;
staged changes still need a candidate commit and the canonical check. Cleanup
requires an explicit retained branch/commit and selected disposable artifacts.
Fetch-ref cleanup requires its original failed receipt and a fixed local branch
preserving the expected commit. Reports retain failures and distinguish verified
removal from unverified partial effects. See the pinned
[maintenance contract](https://github.com/ChronoAIProject/chrono-harness/blob/v0.1.5-dev.44628055357.1.g342afa795c39b8273588ecf07f1acb89e843ae0d/docs/worktree.md#registered-recovery-and-cleanup)
for complete plan formats. Lost recovery identity, damaged Git metadata and
PR/merge orchestration remain separate obligations.


## Interrupted operations

The installed tool writes separate immutable intents before checkout/lock effects
and before fetching. After establishing that the original process stopped, supply
an explicit intent digest and original-result presence/digest to:

```sh
.chrono-harness/bin/chrono-worktree recover-interrupted --host-root . --config .chrono-harness/worktree.json --plan .chrono-harness/state/interrupted-checkout.json
.chrono-harness/bin/chrono-worktree cleanup-fetch-interrupted --host-root . --config .chrono-harness/worktree.json --plan .chrono-harness/state/interrupted-fetch.json
```

Checkout recovery also requires the reconciled HEAD/index tree. Fetch cleanup
requires the expected current OID and a local branch retaining it; an already
absent ref needs an explicit retry plan. Both preserve the original bytes and
keep the original outcome unknown; terminal reports use ordinary maintenance.
See the pinned [interruption contracts](https://github.com/ChronoAIProject/chrono-harness/blob/v0.1.5-dev.44628055357.1.g342afa795c39b8273588ecf07f1acb89e843ae0d/docs/worktree.md#interrupted-checkout-recovery).
These commands do not reconstruct a lost index, make concurrent writers atomic,
or certify full governance or deterministic parity.

## 显式 Git 配置

检查配置的 `policy.facts_config` 和 CI provider v4 的 `facts_config` 都指向
`.chrono-harness/config.json`。选择器明确列出 macOS arm64 与 Linux x86_64
各自的执行物路径、SHA-256、版本、环境和文件输入；不探测后自动接受新工具。
两个平台仍执行同一条 `chrono-harness check` 命令。

Git 子进程只使用登记环境，禁用系统全局配置，选择宿主登记的 `global.config`；
它明确 include 当前应缺席的 `local.config`。判官在 Git 调用前后检查全局配置摘要
及 include 缺席状态，变化会报错。修改这些约束时，AI 显式更新文件、摘要和 FILEMAP
依赖，再运行规范检查。更新平台工具身份时，先读 bootstrap 的实际探测证据，修改
对应平台注册值并验证；安装和探测不会改写预期值。

当前 macOS 的 `/usr/bin/git` 可以委托 Apple 开发工具；仓库本地 Git 配置、委托工具、
库、OS 和网络输入还没有完整登记。本节只声明已绑定的执行物、环境和文件，不认证
完整闭包或跨平台同判。报告包含 Git 过程原始输出，宿主将判官报告上限显式设为
16 MiB；这不是所有宿主适用的容量值。合同见固定版本的
[Git facts](https://github.com/ChronoAIProject/chrono-harness/blob/v0.1.5-dev.44628055357.1.g342afa795c39b8273588ecf07f1acb89e843ae0d/docs/git-facts.md)。

## CI projections and remote retirement

The pinned binaries also provide explicit release-workflow generation and full-context CI transport. This host retains its registered scoped profile; installing binaries does not activate full governance. See the pinned [release CI](https://github.com/ChronoAIProject/chrono-harness/blob/v0.1.5-dev.44628055357.1.g342afa795c39b8273588ecf07f1acb89e843ae0d/docs/release-ci.md) and [full context CI](https://github.com/ChronoAIProject/chrono-harness/blob/v0.1.5-dev.44628055357.1.g342afa795c39b8273588ecf07f1acb89e843ae0d/docs/full-ci.md) contracts.

`chrono-worktree cleanup-remote` consumes an explicit state plan with the expected remote URL, work-branch OID and retained target commit. It performs exact leased deletion, verifies absence and preserves original failures; this is not an atomic remote transaction or a PR/merge verdict. See [remote retirement](https://github.com/ChronoAIProject/chrono-harness/blob/v0.1.5-dev.44628055357.1.g342afa795c39b8273588ecf07f1acb89e843ae0d/docs/worktree.md#remote-branch-retirement).

## Literal checkout and metadata recovery

The pinned binaries compare registered Git-tree/index identities with physical bytes, file types and owner executable bits. Git configuration cannot silently normalize changed inputs for this comparison; checkouts must materialize the registered exact bytes.

`chrono-worktree inspect-rebind` and `rebind` use an explicit branch, HEAD, chosen index tree, backup and donor to repair missing or damaged linked-checkout metadata while preserving observed work. They do not infer the lost historical index or original outcome. The pinned `resume-rebind` entry can continue from an original intent and explicit partial-result observations; conflicting state still requires AI reconciliation. See [metadata rebind](https://github.com/ChronoAIProject/chrono-harness/blob/v0.1.5-dev.44628055357.1.g342afa795c39b8273588ecf07f1acb89e843ae0d/docs/worktree.md#explicit-metadata-rebind) and [literal identity](https://github.com/ChronoAIProject/chrono-harness/blob/v0.1.5-dev.44628055357.1.g342afa795c39b8273588ecf07f1acb89e843ae0d/docs/git-facts.md#literal-checkout-identity).

The pinned `chrono-ci migrate` command supports explicit owned workflow transitions and preserves host configuration. For ordinary binary upgrades the existing provider, SDK profiles and generated workflows stay unchanged; use `verify` and the same unit checks. See [host customization and updates](https://github.com/ChronoAIProject/chrono-harness/blob/v0.1.5-dev.44628055357.1.g342afa795c39b8273588ecf07f1acb89e843ae0d/docs/ci-units.md#host-customization-and-updates).

根 config.json 是已登记的 OS／架构选择器，分别读取 git/macos.json 与 git/linux.json 中的完整 schema4 政策；检查 profile 的 registration_config 与 facts_config 都绑定根入口。两份政策保留原 Git 执行物 pin、global 配置及缺席 include，短命令、CI 与业务 action 同时由所选政策提供。
