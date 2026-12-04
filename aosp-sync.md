# d1x / aosp_packages_apps_CarrierConfig 上游同步说明

## 0. 这个仓库现在是什么

`.github/workflows/sync-upstream.yml` 曾经做过“每天 merge 上游”的尝试，结果被删掉了。原因是那条路本身走不通：

| 事实 | 后果 |
| --- | --- |
| 本地只有 **打平的 tree**（首提交 `d1x: AOSP CarrierConfig (pinned tree) + ...`，无父提交），不含任何 AOSP 历史 | 和上游 **没有共同祖先** |
| `git merge upstream/main` 默认拒绝：`refusing to merge unrelated histories` | 旧 workflow 必然失败 |
| 加上 `--allow-unrelated-histories` | 会把“没有共同祖先的两棵完整树”做三方合并（base 为空），凡是上游改过的文件全部冲突；就算强行取一边，也等于直接跳到上游 tip |
| AOSP 的 `main` 是滚动快照分支 | 跨版本跳转会改 `Android.bp` / 资源 / config key，和 d1x 当前的 frameworks 版本对不上，编译或运行必炸 |
| 这个包必须与 d1x manifest 里 pin 的 AOSP revision 对齐（目前是 `c9f82c3`，26Q2-release 的 Snap） | 同步粒度是“一个 release tag”，不是“越新越好” |

结论：**同步必须是“快照 + overlay”的可重复重建，或者带精确 merge base 的增量合并；不能直接 merge 上游分支。**

## 1. 采用的模型：`aosp` 快照分支 + `main` overlay

```
main:   ──●─────────────●─────────────●──────────────●──▶
            \           /             /              /
aosp:        ●─────────●─────────────●──────────────●──▶
           c9f82c3    r1          r2             r3
           (纯上游)   (纯上游)   (纯上游)        (纯上游)

● = overlay 提交（只在 main 上，5 个 460xx 文件）
```

* `aosp` 分支：每次同步，取上游某一个 revision 的 tree，生成一个 **只含上游内容** 的 commit，
  parent 指向上一个快照 commit。
* `main` 分支：`aosp` + `git merge`，合并结果里保留 d1x 的 `assets/carrier_config_mccmnc_460*.xml`。
* 下一次同步时，`git merge-base(main, 新快照) == 上一个快照`，于是 git 只应用
  `旧 revision → 新 revision` 的 diff，**overlay 不动，历史不改写，main 是 fast-forward 前进**。

关键点：`aosp` 的父子链是这个方案能成立的全部原因。没有链，merge base 还是空。

## 2. 一次性设置

0. 上游 ref 已经核对过（2026-12-04 通过 `android.googlesource.com` 查询）：

   ```
   refs/tags/android-17.0.0_r1   = c9f82c3de8293731d4230758dc258916c12335a6   ← manifest pin 的那个
   refs/tags/android-17.0.0_r2   = 20a9f749... (26Q4-release, 2026-08, 树已不同) ← 下次 bump 的目标
   refs/heads/android17-release  = c9f82c3de8293731d4230758dc258916c12335a6   ← 滚动分支（比 r2 还旧）
   refs/heads/main               = c28d3445e16a37a095482be9075f789937f24592   ← 2025-03 的老快照，别跟
   refs/heads/android16-qpr2-release = b9722cd... (25Q4-release)              ← 16 的分支，别跟
   ```

   注意 `android17-release` 分支现在停在 r1、比 r2 还旧，所以**以 tag 为准**。

   c9f82c3 的 tree 是 `b4dfd5cc77cc4e48354cfcfe73ace8ea000f8708`，上游该 revision **没有**
   `assets/carrier_config_mccmnc_46000.xml`（404），README 的 blob id `af1366f…` 也和本仓库一致，
   说明“pinned tree”这份拷贝是忠实的、overlay 是纯新增 → 第一次 merge 不会冲突。

   注意：commit message 里的 `26Q2-release` 是 Google 内部 release 分支名，**公网没有这个 ref**，
   所以 manifest 里如果写的是它，实际要换成等价的 `android-17.0.0_rX` tag。

1. 把 `.github/workflows/sync-upstream.yml` 放到仓库根的 `.github/workflows/` 下
   （里面的 `DEFAULT_AOSP_REF` 已经填成 `refs/tags/android-17.0.0_r1`）。
2. 如果 manifest 用的是别的 revision，改 `DEFAULT_AOSP_REF`；Actions 里 `upstream_ref` 是一个下拉框，
   目前只有 `android-17.0.0_r1` / `_r2` / `_r3` 三项（Google 发了新 tag 就往 `options` 里加一行）。
3. `Settings → Actions → General → Workflow permissions` 选 **Read and write**（workflow 里有
   `permissions: contents: write`，但仓库级策略要允许）。
4. 手动跑一次 `Sync AOSP upstream`（`dry_run` 不勾）。因为 `main` 当前内容 == 上游 r1 的树，
   这次跑只应该产生一个 empty-diff 的 merge 提交。

第一次运行会：

* 建 `aosp` 快照分支（孤儿提交，内容 = 上游 tree）；
* 在 `main` 上做一次 `--allow-unrelated-histories` merge。

这一次 merge 之所以是干净的：本地 `main` 的树和上游该 revision **逐字节一致**，只是多了 5 个 overlay
文件；没有共同祖先时 git 把两边都当成“新增”，同名文件内容相同 → 无冲突，overlay 只在 main 一侧 → 保留。

**验证第一次的结果**（应该没有任何差异）：

```bash
git fetch origin
git diff --stat 7fe45ec origin/main    # 空输出才对
git show origin/main:assets/carrier_config_mccmnc_46000.xml | head -5
git log --oneline --graph --all -n 10
```

## 3. 日常同步（manifest bump 时）

1. d1x manifest 把 CarrierConfig 的 revision 换到新 tag（`android-17.0.0_r2` …）。
2. Actions → `Sync AOSP upstream` → Run workflow → `upstream_ref` 填同一个 tag。
   （不填就走 `DEFAULT_AOSP_REF`。）
3. 等 job 绿，`main` 自动前进；manifest 里如果是按分支引用（`revision="main"`）就什么都不用做；
   如果是 pin 了具体 SHA，把 manifest 里那个 SHA 改成新的 `main` tip。
4. 想先看效果：勾 `dry_run`，job 只打印“上游这版相对当前快照改了哪些文件”，
   不碰任何分支（也就不会破坏 `aosp tip 一定已并进 main` 这个前提）。

不建议真的挂 `schedule`：CarrierConfig 的内容必须和 frameworks 的版本匹配，
“每天跟上游”只会让这个包跑到 ROM 前面去。另外 `android17-release` 现在停在 r1（比 r2 还旧），
跟分支反而会漏掉 tag —— 同步点应该永远是 manifest 里的那个 tag。

## 4. 冲突是什么意思

merge 冲突只会在两种情况下出现，两种都应该 **人工看**，不要自动解决：

1. 上游开始自己带某个 460xx 文件（例如 Google 给 China Mobile 加了
   `carrier_config_mccmnc_46000.xml`）→ 说明我们的 overlay 变成“改动上游文件”了，
   这时应该改成 `carrier_config_carrierid_<id>_<name>.xml`，或者直接删掉重叠的 overlay。
2. 本地有人改过上游也改过的文件（例如改了 `assets/carrier_config_...` 的 AOSP 文件本身）→
   这种改动应该拆成独立 overlay 文件，不要改上游文件。

workflow 遇到冲突会打印冲突文件、把 `aosp` 分支回滚到原处并失败，`main` 不会被写脏。本地复现：

```bash
git fetch upstream --depth=1 <ref>
snap=$(git commit-tree "$(git rev-parse FETCH_HEAD^{tree})" -p origin/aosp -m "aosp: import <ref>")
git checkout main && git merge --no-edit "$snap"
```

如果 `aosp` 分支因为历史遗留（例如早期手动试验）和 `main` 完全没有共同祖先，导致每次 merge 都
无谓地冲突，最干净的处理是丢掉快照分支重新 bootstrap：

```bash
git push origin :aosp        # 删掉 aosp
# 再跑一次 workflow；第一次 merge 用 --allow-unrelated-histories，因为内容逐字节相同，不会冲突
```

## 5. 备选：整体重建（不想维护 `aosp` 分支时）

overlay 只有 5 个新增文件，也可以每次“扔掉重下 + 贴回 overlay”，永远不会有冲突，
代价是历史变成一串不可 diff 的快照：

```bash
set -euo pipefail
REF=${1:?usage: sync.sh refs/tags/android-16.0.0_r3}
OVERLAY=(assets/carrier_config_mccmnc_460{00,01,03,11,15}.xml)

tmp=$(mktemp -d); trap 'rm -rf "$tmp"' EXIT
git clone --depth 1 --branch "${REF#refs/tags/}" \
  https://android.googlesource.com/platform/packages/apps/CarrierConfig "$tmp/up"

mkdir -p "$tmp/overlay" && cp --parents "${OVERLAY[@]}" "$tmp/overlay/"

# 清掉所有被跟踪的文件（.git 和 .github 不动），换成上游 tree，再贴回 overlay
git rm -rqf -- . ':!.github'
cp -a "$tmp/up/." .
cp -a "$tmp/overlay/." .
git add -A
git commit -m "sync: AOSP $REF"
```

好处：简单、无冲突、不依赖 merge 语义。坏处：`git log -p` 看不出上游改了什么，
review 时需要 `git diff <旧commit> <新commit> -- ':!assets/carrier_config_mccmnc_460*'`。

## 6. 更自动化的做法（可选）

如果 d1x 的 manifest 仓库也在这个账号下，workflow 可以自己读 manifest、找到
`packages/apps/CarrierConfig` 的 `revision`，完全免手填：

```bash
curl -fsSL "https://raw.githubusercontent.com/mcajun87/<manifest-repo>/<branch>/default.xml" -o /tmp/m.xml
ref=$(python3 - <<'PY'
import xml.etree.ElementTree as ET
root = ET.parse('/tmp/m.xml').getroot()
for p in root.iter('project'):
    if p.get('path') == 'packages/apps/CarrierConfig':
        print(p.get('revision') or '')
PY
)
echo "manifest pins: $ref"
```

放进 workflow 后，只要 manifest bump，定时任务就会自动同步到正确的 tag，
`DEFAULT_AOSP_REF` 只作为兜底。注意 manifest 里的 revision 也可能是裸 SHA，
而 googlesource 不一定允许按 SHA fetch，这种情况用 `git tag --contains <sha>` 反查 tag。
需要的话把 manifest 仓库名给出来，我把这段接上。

## 7. 关于 `Android.bp` / overlay 位置

`carrier_config_mccmnc_460*.xml` 必须留在 **本包** 的 `assets/` 下：
`DefaultCarrierConfigService` 用 `MCCMNC_PREFIX = "carrier_config_mccmnc_"` 直接扫这个包的 assets，
`PRODUCT_COPY_FILES` 是进不去的——这也是当初要 remove-project + 替换整个 project 的原因。
所以同步时 **任何把 overlay 挪到 device tree 的“优化”都不要再做**。
