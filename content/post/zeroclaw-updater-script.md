+++
title = "ZeroClaw Updater"
date = 2026-12-20T08:39:00+08:00
lastmod = 2026-12-22T18:01:03+08:00
tags = ["linux", "zeroclaw"]
categories = ["技术"]
draft = false
+++

在之前[ZeroClaw]({{< relref "zeroclaw" >}})一文中提到，我是手动运行构建来实现自己的定制版。这次写了一个 bash 脚本来实现。 <br/>

<!--more-->


## 背景 {#背景}

我的 ZeroClaw 跑在一台 Armbian 盒子上，跟踪上游 master 滚动更新。构建不在盒子上做——盒子只有 1.8GiB 内存，编译 Rust 纯属自虐——而是 fork 上游仓库，在 fork 里加自己的 build.yaml，推送触发 GitHub Actions 构建 aarch64 产物，再下载回来换二进制。 <br/>

所以每次更新的动作链是固定的：fetch 上游、rebase fork、force push 触发构建、等 Actions 跑完、下载产物、备份旧二进制、替换、重启服务。动作固定，手工做却烦，而且每一步都有坑。 <br/>


## 脚本 {#脚本}

脚本约 220 行，分六步，每步有编号和颜色输出（仅终端上色，管道里保持纯文本）。三处确认（推送、换二进制、重启），--yes 跳过全部，静默跑完。 <br/>

-   预检：克隆目录在不在、origin 是不是 fork、upstream 是不是上游、工作区干不干净、gh 登录没有、build.yaml 有没有 push 触发。 <br/>
-   同步上游：fetch 两边，rebase 到 upstream/master。rebase 前先算旧基线，把这次带进来的上游新提交逐条打出来，更新了什么一目了然。冲突则自动 abort，手动处理后再跑。 <br/>
-   推送触发构建：git push --force-with-lease。有个短路判断：如果 origin 已经是 HEAD 且现行二进制就是这个版本，直接结束。 <br/>
-   等构建：轮询 Actions 状态，每 30 秒一行进度，带两个架构各自正在跑的 step 名。40 分钟超时兜底。 <br/>
-   下载产物：落到 ~/Downloads/&lt;短 SHA&gt;，校验架构、校验 --version 里的短 SHA 和 HEAD 一致。本地已有同版本产物就复用。 <br/>
-   替换 + 重启：旧版备份为 zeroclaw-&lt;版本&gt;-&lt;短 SHA&gt;.bak，替换后重启服务，验证 systemd unit 真的 active。重启验证通过后才清理旧备份，只保留最后一个。 <br/>

<!--listend-->

```bash
#!/usr/bin/env bash
# ZeroClaw 更新：rebase fork 到 upstream/master → push 触发构建 →
# gh 等构建、下载产物 → 换二进制 → 重启服务。
# 用法：bash zeroclaw-update.sh [--yes]   （--yes 跳过三处确认）
set -euo pipefail
export GIT_PAGER=cat

REPO_DIR=/root/Downloads/zeroclaw
ARTIFACT=zeroclaw-aarch64-unknown-linux-gnu
GH_REPO=winsphinx/zeroclaw  # gh 默认会把 upstream 当 base repo，必须显式指定 fork
ASSUME_YES=0
[ "${1:-}" = "--yes" ] && ASSUME_YES=1

confirm() {
    [ "$ASSUME_YES" = 1 ] && return 0
    read -r -p "$1 [y/N] " ans
    case "$ans" in y|Y|yes|YES) ;; *) echo "已取消"; exit 1 ;; esac
}

# ---------- 输出样式（仅终端时上色，管道/日志文件保持纯文本）----------
if [ -t 1 ] && [ -z "${NO_COLOR:-}" ]; then
    C_STEP=$'\033[1;36m'; C_OK=$'\033[1;32m'; C_WARN=$'\033[33m'
    C_ERR=$'\033[1;31m';  C_DIM=$'\033[2m';    C_OFF=$'\033[0m'
else
    C_STEP=; C_OK=; C_WARN=; C_ERR=; C_DIM=; C_OFF=
fi
STEP_N=0
step() { STEP_N=$((STEP_N+1)); printf '\n%s━━ [%d/6] %s ━━%s\n' "$C_STEP" "$STEP_N" "$*" "$C_OFF"; }
ok()   { printf '%s✓ %s%s\n' "$C_OK" "$*" "$C_OFF"; }
warn() { printf '%s⚠ %s%s\n' "$C_WARN" "$*" "$C_OFF"; }
info() { printf '%s  %s%s\n' "$C_DIM" "$*" "$C_OFF"; }
die()  { printf '%s✗ 错误：%s%s\n' "$C_ERR" "$*" "$C_OFF" >&2; exit 1; }

# gh API 经代理偶发 EOF：重试 10 次，前半走代理、后半直连
gh_retry() {
    local i
    for i in $(seq 1 10); do
        if [ "$i" -le 5 ]; then
            gh "$@" && return 0
        else
            env -u HTTP_PROXY -u HTTPS_PROXY -u http_proxy -u https_proxy gh "$@" && return 0
        fi
        warn "gh 调用失败，5 秒后重试（$i/10）"
        sleep 5
    done
    return 1
}

step "预检"
[ -d "$REPO_DIR/.git" ] || die "克隆目录不存在：$REPO_DIR"
cd "$REPO_DIR"
git remote get-url origin   | grep -q 'winsphinx/zeroclaw'       || die "origin 不是 fork"
git remote get-url upstream | grep -q 'zeroclaw-labs/zeroclaw'   || die "upstream 不是上游"
[ -z "$(git status --porcelain)" ] || die "工作区不干净，先处理未提交改动"
gh_retry auth status >/dev/null 2>&1 || die "gh 未登录或网络不通，先 gh auth status 自查"
grep -A2 '^on:' .github/workflows/build.yaml | grep -q 'push:' \
    || grep -q 'push:' .github/workflows/build.yaml \
    || die "build.yaml 还没有 push 触发，先补上一次性改动"

# ---------- rebase ----------
step "同步上游（fetch + rebase）"
git fetch upstream
git fetch origin  # force-with-lease 的租约要基于最新 origin/master
git checkout master
# 显示本次同步带进来的上游新提交
OLD_BASE=$(git merge-base master upstream/master || true)
if [ -n "$OLD_BASE" ]; then
    NEW_N=$(git rev-list --count "$OLD_BASE..upstream/master")
    if [ "$NEW_N" -gt 0 ]; then
        info "上游新增 $NEW_N 个提交："
        git log --oneline "$OLD_BASE..upstream/master" || true
    else
        info "上游无新提交"
    fi
fi
if ! git rebase upstream/master; then
    git rebase --abort
    die "rebase 冲突，已 abort，手动处理后再跑"
fi
HEAD_SHA=$(git rev-parse HEAD)
HEAD_SHORT=${HEAD_SHA:0:7}  # 二进制 --version 内嵌的是 7 位短 SHA
info "fork 自有提交："
git log --oneline upstream/master..master || true
ok "HEAD: $HEAD_SHORT"

step "推送触发构建"
# origin/master 已是 HEAD 且现行二进制已是这个版本：无新提交可推，直接结束
if [ "$(git rev-parse origin/master)" = "$HEAD_SHA" ] \
    && command -v zeroclaw >/dev/null \
    && zeroclaw --version 2>/dev/null | grep -q "$HEAD_SHORT"; then
    ok "已是最新（$HEAD_SHORT），无新提交，跳过构建与部署"
    exit 0
fi
confirm "推送 master（force-with-lease）触发构建？"
git push origin master --force-with-lease

info "等待 Actions run 出现…"
RUN_ID=""
for _ in $(seq 1 24); do
    RUN_ID=$(gh run list -R "$GH_REPO" --workflow build.yaml --branch master --limit 10 \
        --json databaseId,headSha \
        --jq ".[] | select(.headSha == \"$HEAD_SHA\") | .databaseId" | head -n1) || true
    [ -n "$RUN_ID" ] && break
    sleep 5
done
[ -n "$RUN_ID" ] || die "两分钟内没找到 headSha=$HEAD_SHORT 的 run，检查 push 触发"
ok "Run ID: $RUN_ID"

# ---------- 等构建 + 下载 ----------
step "等待构建（约 15 分钟）"
WAITED=0
while :; do
    STATE=$(gh run view -R "$GH_REPO" "$RUN_ID" --json status,conclusion \
        --jq '(.status + " " + (.conclusion // "")) | rtrimstr(" ")' 2>/dev/null || echo "network-error")
    case "$STATE" in
        "completed success") ok "构建成功"; break ;;
        completed*)
            gh run view -R "$GH_REPO" "$RUN_ID" --log-failed | tail -n 50 || true
            die "构建结束但未成功：$STATE" ;;
        network-error) : ;;  # 查询失败静默跳过本轮，下一轮自然补上
        *)
            STEP=$(gh run view -R "$GH_REPO" "$RUN_ID" --json jobs \
                --jq '[.jobs[] | .name as $j | .steps[] | select(.status=="in_progress") | "\($j | sub("^Build "; "")): \(.name)"] | join("; ")' 2>/dev/null) || STEP=""
            info "构建中：$STATE ${STEP:+· $STEP}（已等 $((WAITED / 60)) 分钟）" ;;
    esac
    [ "$WAITED" -ge 2400 ] && die "等构建超过 40 分钟"
    sleep 30; WAITED=$((WAITED + 30))
done

# 产物下到临时目录，脚本退出自动删。
STAGE=$(mktemp -d)
trap 'rm -rf "$STAGE"' EXIT
# 代理偶发 EOF：先走代理重试，后两次改直连
for attempt in 1 2 3 4 5; do
    rm -rf "$STAGE"; mkdir -p "$STAGE"
    if [ "$attempt" -le 3 ]; then
        gh run download -R "$GH_REPO" "$RUN_ID" -n "$ARTIFACT" -D "$STAGE" && break
    else
        warn "改直连重试（不用代理）"
        env -u HTTP_PROXY -u HTTPS_PROXY -u http_proxy -u https_proxy \
            gh run download -R "$GH_REPO" "$RUN_ID" -n "$ARTIFACT" -D "$STAGE" && break
    fi
    [ "$attempt" = 5 ] && die "产物下载连失败 5 次，稍后重跑脚本即可（构建已完成不会重跑）"
    warn "下载失败，10 秒后重试（$attempt/5）"
    sleep 10
done
[ -f "$STAGE/zeroclaw" ] && [ -f "$STAGE/zerocode" ] || die "产物缺文件：$STAGE"
file "$STAGE/zeroclaw" | grep -q 'aarch64\|ARM' || die "产物不是 aarch64"
chmod +x "$STAGE/zeroclaw" "$STAGE/zerocode"
NEW_VER=$("$STAGE/zeroclaw" --version)
ok "新版本：$NEW_VER"
echo "$NEW_VER" | grep -q "$HEAD_SHORT" || die "产物版本短 SHA 与 HEAD 不一致"

step "换二进制"
BIN_PATH=$(systemctl --user show -p ExecStart --value zeroclaw 2>/dev/null \
    | sed -n 's/.*path=\([^ ;]*\).*/\1/p' | head -n1)
CMD_PATH=$(command -v zeroclaw || true)
# 服务由 zeroclaw service install 管理时 systemctl 可能解析不到，退回 command -v
[ -n "$BIN_PATH" ] || BIN_PATH="$CMD_PATH"
[ -n "$BIN_PATH" ] || die "找不到 zeroclaw 二进制路径"
if [ -n "$CMD_PATH" ] && [ "$CMD_PATH" != "$BIN_PATH" ]; then
    die "ExecStart（$BIN_PATH）与 command -v（$CMD_PATH）不一致，不猜，先确认"
fi
BIN_DIR=$(dirname "$BIN_PATH")
OLD_VER=$("$BIN_PATH" --version | sed -n 's/^zeroclaw \([^ ]*\) (\([^)]*\))/\1-\2/p')
[ -n "$OLD_VER" ] || OLD_VER=$("$BIN_PATH" --version | awk '{print $2}')
info "现行版本：$("$BIN_PATH" --version)，路径 $BIN_PATH"

confirm "备份并更新？"
cp -a "$BIN_PATH" "$BIN_DIR/zeroclaw-$OLD_VER.bak"
[ -f "$BIN_DIR/zerocode" ] && cp -a "$BIN_DIR/zerocode" "$BIN_DIR/zerocode-$OLD_VER.bak"
install -m 0755 "$STAGE/zeroclaw" "$BIN_PATH"
install -m 0755 "$STAGE/zerocode" "$BIN_DIR/zerocode"
ok "已装：$("$BIN_PATH" --version)"

step "重启服务"
confirm "重启 zeroclaw 服务？"
# 先把回滚命令打出来：restart 失败时 set -e 会直接退出，事后打印永远轮不到
info "回滚（如需）：cp $BIN_DIR/zeroclaw-$OLD_VER.bak $BIN_PATH && zeroclaw service restart"
if ! zeroclaw service restart; then
    die "重启失败，旧二进制备份在 $BIN_DIR/zeroclaw-$OLD_VER.bak，按上面回滚命令恢复"
fi
# --version 能跑不等于服务起来了，验服务状态（有 systemd unit 才验）
if command -v systemctl >/dev/null && systemctl --user cat zeroclaw >/dev/null 2>&1; then
    for _ in 1 2 3 4 5; do
        systemctl --user is-active --quiet zeroclaw && break
        sleep 2
    done
    systemctl --user is-active --quiet zeroclaw \
        || die "服务未 active，查 journalctl -u zeroclaw；回滚命令见上"
    ok "服务 active"
fi
# 备份只保留上一个：zeroclaw-<版本>-<短SHA>.bak，重启验证通过后才清，失败时全保留
for f in "$BIN_DIR"/zeroclaw-*.bak "$BIN_DIR"/zerocode-*.bak; do
    [ -f "$f" ] || continue
    case "$f" in
        "$BIN_DIR/zeroclaw-$OLD_VER.bak"|"$BIN_DIR/zerocode-$OLD_VER.bak") continue ;;
    esac
    basename "$f" | grep -Eq \
        '^(zeroclaw|zerocode)-[0-9]+\.[0-9]+\.[0-9]+-[0-9a-f]{7}\.bak$' \
        || continue
    rm -f "$f"
    info "已删旧备份：$f"
done
ok "完成：$("$BIN_PATH" --version)，备份 $BIN_DIR/zeroclaw-$OLD_VER.bak"
```


### 备忘 {#备忘}

-   一开始考虑是用 zeroclaw 自带的 SOP 来实现，但是 SOP 本质是让 LLM 临场探索：步骤写得再细，执行时它还是要自己判断命令、自己处理异常，每次跑的路径都不一样，不稳定。最终决定：重复性工作靠 LLM 探索不靠谱，脚本调试通了就一定正常。 <br/>
-   git log 会进 less 分页器。同步时打印上游提交，提交数超过一屏就停下等按键，--yes 静默模式也一样被卡。脚本开头加一行 `export GIT_PAGER=cat` 解决。 <br/>
-   gh 默认把 upstream 当 base repo。fork 克隆里 gh 命令不带 -R &lt;user&gt;/&lt;repo&gt;，查的是上游的 Actions，永远等不到自己的构建。 <br/>

