# 现代 Bash 脚本工程化实践与防御性编程指南

更新时间：2026-06-01

适用边界：本文面向 Bash 4.4+。如果脚本使用数组、`[[ ]]`、`mapfile`、进程替换或 `pipefail`，必须明确使用 Bash 解释器，而不是 `/bin/sh`。

基础模板：

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

main() {
  printf 'hello bash\n'
}

main "$@"
```

核心原则：

- 所有变量展开默认加双引号，数组展开使用 `"${array[@]}"`。
- 所有用户输入、文件路径、命令参数都按“不可信数据”处理。
- 函数内部变量默认使用 `local`，避免污染全局状态。
- 预期失败用 `if/case` 显式处理，非预期失败交给严格模式和 `trap`。
- 脚本入口只负责参数路由，业务逻辑放入函数。

## 第一章：变量安全与作用域隔离

### 1.1 变量展开与引用

Bash 对未加引号的变量展开会继续执行 Word Splitting 和 Pathname Expansion。

基本流程：

```text
参数展开/命令替换/算术展开
  -> 按 IFS 进行单词拆分
  -> 对 *, ?, [...] 执行路径名展开
  -> 生成最终 argv
```

❌ 错误/脆弱写法：未加引号导致路径被拆分，通配符还可能被展开。

```bash
#!/usr/bin/env bash
set -euo pipefail

target="/tmp/app data/*.log"

printf 'remove: %s\n' $target
rm -f $target
```

如果当前目录存在匹配 `*.log` 的文件，`$target` 可能被拆成多个参数，甚至误删非预期文件。

✅ 正确/健壮写法：变量作为单个参数传递，并使用 `--` 终止选项解析。

```bash
#!/usr/bin/env bash
set -euo pipefail

target="/tmp/app data/*.log"

printf 'remove: %s\n' "$target"
rm -f -- "$target"
```

多个值必须使用数组，不要把“列表”塞进普通字符串。

❌ 错误/脆弱写法：字符串列表无法可靠表达包含空格、换行或通配符的元素。

```bash
#!/usr/bin/env bash
set -euo pipefail

files="/var/log/app main.log /var/log/app error.log"

for file in $files; do
  printf 'file=%s\n' "$file"
done
```

✅ 正确/健壮写法：数组元素天然保持参数边界。

```bash
#!/usr/bin/env bash
set -euo pipefail

files=(
  "/var/log/app main.log"
  "/var/log/app error.log"
)

for file in "${files[@]}"; do
  printf 'file=%s\n' "$file"
done
```

对必需变量使用参数展开断言，对可选变量使用默认值。

```bash
#!/usr/bin/env bash
set -euo pipefail

: "${DEPLOY_ENV:?DEPLOY_ENV is required}"
: "${APP_HOME:?APP_HOME is required}"

log_level="${LOG_LEVEL:-info}"

printf 'env=%s home=%s log_level=%s\n' "$DEPLOY_ENV" "$APP_HOME" "$log_level"
```

### 1.2 作用域控制

Bash 函数默认共享全局变量。函数内未使用 `local` 的赋值会污染调用方状态。

❌ 错误/脆弱写法：函数修改了全局 `status`，调用方的判断被隐式改变。

```bash
#!/usr/bin/env bash
set -euo pipefail

status="pending"

check_service() {
  service="$1"
  status="$(systemctl is-active "$service" || true)"
}

check_service "nginx"

if [[ "$status" == "pending" ]]; then
  printf 'deploy not started\n'
else
  printf 'service status changed to %s\n' "$status"
fi
```

✅ 正确/健壮写法：函数内部状态使用 `local` 隔离，通过退出码传递判断结果。

```bash
#!/usr/bin/env bash
set -euo pipefail

check_service() {
  local service="$1"
  local state

  state="$(systemctl is-active "$service" || true)"
  [[ "$state" == "active" ]]
}

if check_service "nginx"; then
  printf 'nginx is active\n'
else
  printf 'nginx is not active\n'
fi
```

`local name="$(cmd)"` 会掩盖命令替换的退出码。声明和赋值需要分开。

❌ 错误/脆弱写法：`local` 自身成功，`sha256sum` 的失败状态被覆盖。

```bash
#!/usr/bin/env bash
set -euo pipefail

calc_checksum() {
  local checksum="$(sha256sum "$1")"
  printf '%s\n' "$checksum"
}
```

✅ 正确/健壮写法：先声明，再执行赋值，从而保留命令退出码。

```bash
#!/usr/bin/env bash
set -euo pipefail

calc_checksum() {
  local file="$1"
  local checksum

  if checksum="$(sha256sum -- "$file")"; then
    printf '%s\n' "$checksum"
  else
    local rc=$?
    printf 'failed to calculate checksum: %s\n' "$file" >&2
    return "$rc"
  fi
}

calc_checksum "${1:?file is required}"
```

### 1.3 命令替换的安全实践

命令替换必须使用 `$()`，不要使用反引号。`$()` 支持嵌套，转义规则更清晰。

❌ 错误/脆弱写法：反引号嵌套和转义复杂，维护风险高。

```bash
#!/usr/bin/env bash
set -euo pipefail

kernel=`uname -r`
printf 'kernel=%s\n' "$kernel"
```

✅ 正确/健壮写法：使用 `$()`。

```bash
#!/usr/bin/env bash
set -euo pipefail

kernel="$(uname -r)"
printf 'kernel=%s\n' "$kernel"
```

捕获命令输出时，要同时处理退出码和标准错误。

❌ 错误/脆弱写法：先执行后读取 `$?`，中间任何命令都会覆盖状态码。

```bash
#!/usr/bin/env bash
set -euo pipefail

output="$(systemctl show nginx --property=MainPID 2>&1)"
printf 'raw output: %s\n' "$output"

rc=$?
if [[ "$rc" -ne 0 ]]; then
  printf 'systemctl failed\n' >&2
fi
```

✅ 正确/健壮写法：在 `if` 条件中捕获输出，失败分支立即保存退出码。

```bash
#!/usr/bin/env bash
set -euo pipefail

if output="$(systemctl show nginx --property=MainPID 2>&1)"; then
  printf 'raw output: %s\n' "$output"
else
  rc=$?
  printf 'systemctl failed, rc=%s, output=%s\n' "$rc" "$output" >&2
  exit "$rc"
fi
```

命令替换会删除尾部换行。多行结果应按“行记录”读取到数组。

❌ 错误/脆弱写法：把多行输出放入普通变量后再 `for`，会按空白字符拆分。

```bash
#!/usr/bin/env bash
set -euo pipefail

users="$(awk -F: '{print $1}' /etc/passwd)"

for user in $users; do
  printf 'user=%s\n' "$user"
done
```

✅ 正确/健壮写法：使用 `mapfile -t` 保留每一行的记录边界。

```bash
#!/usr/bin/env bash
set -euo pipefail

mapfile -t users < <(awk -F: '{print $1}' /etc/passwd)

for user in "${users[@]}"; do
  printf 'user=%s\n' "$user"
done
```

## 第二章：条件控制与流转逻辑

### 2.1 现代条件测试

`[[ ]]` 是 Bash 关键字，不是外部命令。它不会对变量展开结果执行 Word Splitting 和 Pathname Expansion，并原生支持模式匹配、正则匹配和逻辑运算。

空变量判断：

❌ 错误/脆弱写法：`[ ]` 中未加引号的空变量会改变参数数量。

```bash
#!/usr/bin/env bash
set -euo pipefail

name="${1:-}"

if [ $name = "root" ]; then
  printf 'root user\n'
fi
```

✅ 正确/健壮写法：使用 `[[ ]]`，变量仍建议加双引号以保持统一习惯。

```bash
#!/usr/bin/env bash
set -euo pipefail

name="${1:-}"

if [[ "$name" == "root" ]]; then
  printf 'root user\n'
fi
```

模式匹配：

❌ 错误/脆弱写法：用 `[` 进行通配符判断，容易被当前目录文件影响。

```bash
#!/usr/bin/env bash
set -euo pipefail

file="${1:-}"

if [ "$file" = *.log ]; then
  printf 'log file\n'
fi
```

✅ 正确/健壮写法：`[[ "$file" == *.log ]]` 中右侧是 Bash 模式。

```bash
#!/usr/bin/env bash
set -euo pipefail

file="${1:-}"

if [[ "$file" == *.log ]]; then
  printf 'log file\n'
fi
```

正则匹配：

❌ 错误/脆弱写法：不必要地启动外部 `grep`，并把控制流隐藏在管道里。

```bash
#!/usr/bin/env bash
set -euo pipefail

tag="${1:-}"

if printf '%s\n' "$tag" | grep -Eq '^release-[0-9]+\.[0-9]+$'; then
  printf 'valid tag\n'
fi
```

✅ 正确/健壮写法：使用 `=~`，正则表达式放在变量中时右侧不要加引号。

```bash
#!/usr/bin/env bash
set -euo pipefail

tag="${1:-}"
regex='^release-[0-9]+\.[0-9]+$'

if [[ "$tag" =~ $regex ]]; then
  printf 'valid tag\n'
fi
```

逻辑组合：

❌ 错误/脆弱写法：`[ ]` 中使用 `-a`、`-o` 可读性差，复杂表达式容易歧义。

```bash
#!/usr/bin/env bash
set -euo pipefail

config="${1:-}"

if [ -n "$config" -a -r "$config" ]; then
  printf 'config readable\n'
fi
```

✅ 正确/健壮写法：`[[ ]]` 直接使用 `&&` 和 `||`。

```bash
#!/usr/bin/env bash
set -euo pipefail

config="${1:-}"

if [[ -n "$config" && -r "$config" ]]; then
  printf 'config readable\n'
fi
```

### 2.2 参数路由

命令行工具入口应使用 `case` 明确路由，默认分支负责错误提示和退出码。

```bash
#!/usr/bin/env bash
set -euo pipefail

usage() {
  printf 'usage: %s {start|stop|status|restart}\n' "${0##*/}" >&2
}

start_service() {
  local service="nginx"
  systemctl start "$service"
}

stop_service() {
  local service="nginx"
  systemctl stop "$service"
}

status_service() {
  local service="nginx"
  systemctl status "$service" --no-pager
}

main() {
  local action="${1:-}"

  case "$action" in
    start)
      start_service
      ;;
    stop)
      stop_service
      ;;
    status)
      status_service
      ;;
    restart)
      stop_service
      start_service
      ;;
    ""|-h|--help)
      usage
      ;;
    *)
      printf 'unknown action: %s\n' "$action" >&2
      usage
      return 2
      ;;
  esac
}

main "$@"
```

❌ 错误/脆弱写法：使用多个松散的 `if`，缺少默认失败路径。

```bash
#!/usr/bin/env bash
set -euo pipefail

action="${1:-}"

if [[ "$action" == "start" ]]; then
  systemctl start nginx
fi

if [[ "$action" == "stop" ]]; then
  systemctl stop nginx
fi
```

✅ 正确/健壮写法：所有合法输入、帮助输入和非法输入都落入明确分支。

```bash
#!/usr/bin/env bash
set -euo pipefail

action="${1:-}"

case "$action" in
  start|stop|status)
    systemctl "$action" nginx
    ;;
  ""|-h|--help)
    printf 'usage: %s {start|stop|status}\n' "${0##*/}" >&2
    ;;
  *)
    printf 'invalid action: %s\n' "$action" >&2
    exit 2
    ;;
esac
```

### 2.3 文本处理流

安全逐行读取文件的标准形式是 `while IFS= read -r line`，并使用输入重定向。

❌ 错误/脆弱写法：`read` 默认会处理反斜杠，前后空白可能丢失；管道还会让循环在子 Shell 中执行。

```bash
#!/usr/bin/env bash
set -euo pipefail

config="${1:?config file is required}"
count=0

cat "$config" | while read line; do
  count=$((count + 1))
  printf '%s\n' "$line"
done

printf 'count=%s\n' "$count"
```

✅ 正确/健壮写法：`IFS=` 保留前后空白，`-r` 禁止反斜杠转义，`< "$file"` 避免子 Shell。

```bash
#!/usr/bin/env bash
set -euo pipefail

config="${1:?config file is required}"
count=0

while IFS= read -r line || [[ -n "$line" ]]; do
  count=$((count + 1))
  printf '%s\n' "$line"
done < "$config"

printf 'count=%s\n' "$count"
```

解析 `key=value` 配置时，不要使用 `source` 或 `eval` 执行不可信文件。

❌ 错误/脆弱写法：配置文件内容会被当作 Shell 代码执行。

```bash
#!/usr/bin/env bash
set -euo pipefail

config="${1:?config file is required}"

source "$config"
printf 'port=%s\n' "$PORT"
```

✅ 正确/健壮写法：按文本解析，只接受明确的键名格式。

```bash
#!/usr/bin/env bash
set -euo pipefail

parse_config() {
  local config="$1"
  local line key value

  while IFS= read -r line || [[ -n "$line" ]]; do
    [[ -z "$line" || "$line" == \#* ]] && continue

    if [[ "$line" =~ ^([A-Za-z_][A-Za-z0-9_]*)=(.*)$ ]]; then
      key="${BASH_REMATCH[1]}"
      value="${BASH_REMATCH[2]}"
      printf 'key=%s value=%s\n' "$key" "$value"
    else
      printf 'invalid config line: %s\n' "$line" >&2
      return 2
    fi
  done < "$config"
}

parse_config "${1:?config file is required}"
```

## 第三章：函数封装与状态码控制

### 3.1 参数传递与解析

常用特殊变量：

```bash
#!/usr/bin/env bash
set -euo pipefail

printf 'script=%s\n' "$0"
printf 'argc=%s\n' "$#"
printf 'first=%s\n' "${1:-}"
printf 'all args:\n'
printf '  <%s>\n' "$@"
```

`"$@"` 与 `"$*"` 的核心差异：

- `"$@"` 展开为多个独立参数，每个位置参数保持原始边界。
- `"$*"` 展开为一个字符串，参数之间使用 `IFS` 的第一个字符拼接。

❌ 错误/脆弱写法：`"$*"` 会把多个参数合并成一个。

```bash
#!/usr/bin/env bash
set -euo pipefail

show_args() {
  local arg

  for arg in "$*"; do
    printf '<%s>\n' "$arg"
  done
}

show_args "alpha beta" "gamma" ""
```

✅ 正确/健壮写法：函数转发和循环处理参数时使用 `"$@"`。

```bash
#!/usr/bin/env bash
set -euo pipefail

show_args() {
  local arg

  for arg in "$@"; do
    printf '<%s>\n' "$arg"
  done
}

show_args "alpha beta" "gamma" ""
```

健壮的参数解析应使用 `while (($#))` 和 `case`，每次消费参数后显式 `shift`。

```bash
#!/usr/bin/env bash
set -euo pipefail

die() {
  printf 'error: %s\n' "$*" >&2
  exit 2
}

main() {
  local config=""
  local dry_run=false
  local -a targets=()

  while (($#)); do
    case "$1" in
      --config)
        [[ $# -ge 2 ]] || die '--config requires a value'
        config="$2"
        shift 2
        ;;
      --dry-run)
        dry_run=true
        shift
        ;;
      --)
        shift
        targets+=("$@")
        break
        ;;
      -*)
        die "unknown option: $1"
        ;;
      *)
        targets+=("$1")
        shift
        ;;
    esac
  done

  [[ -n "$config" ]] || die '--config is required'

  printf 'config=%s dry_run=%s\n' "$config" "$dry_run"
  printf 'target=%s\n' "${targets[@]}"
}

main "$@"
```

### 3.2 退出状态控制

`$?` 表示上一条命令的退出状态，必须立即读取。任何命令，包括 `printf`、`local`、`test`，都会覆盖它。

❌ 错误/脆弱写法：`printf` 覆盖了 `systemctl` 的状态码。

```bash
#!/usr/bin/env bash
set -euo pipefail

service="${1:?service is required}"

systemctl restart "$service"
printf 'restart command issued\n'

rc=$?
if [[ "$rc" -ne 0 ]]; then
  printf 'restart failed\n' >&2
fi
```

✅ 正确/健壮写法：在条件分支中处理命令状态。

```bash
#!/usr/bin/env bash
set -euo pipefail

restart_service() {
  local service="$1"

  if systemctl restart "$service"; then
    printf 'restart succeeded: %s\n' "$service"
    return 0
  else
    local rc=$?
    printf 'restart failed: service=%s rc=%s\n' "$service" "$rc" >&2
    return "$rc"
  fi
}

restart_service "${1:?service is required}"
```

函数内部使用 `return`，脚本入口使用 `exit`。

```bash
#!/usr/bin/env bash
set -euo pipefail

check_disk() {
  local mountpoint="$1"
  local usage

  usage="$(df -P "$mountpoint" | awk 'NR == 2 {gsub("%", "", $5); print $5}')"

  if [[ "$usage" -ge 90 ]]; then
    printf 'disk usage too high: mount=%s usage=%s%%\n' "$mountpoint" "$usage" >&2
    return 1
  fi

  return 0
}

main() {
  local mountpoint="${1:-/}"

  if check_disk "$mountpoint"; then
    printf 'disk check passed\n'
  else
    local rc=$?
    exit "$rc"
  fi
}

main "$@"
```

管道内每个命令的状态可以通过 `PIPESTATUS` 获取；开启 `pipefail` 后，管道整体状态会反映失败。

```bash
#!/usr/bin/env bash
set -o pipefail

grep -E 'ERROR|WARN' /var/log/app.log | sort -u > /tmp/app-alerts.txt
pipe_status=("${PIPESTATUS[@]}")
pipeline_rc=0

for rc in "${pipe_status[@]}"; do
  if [[ "$rc" -ne 0 ]]; then
    pipeline_rc="$rc"
  fi
done

printf 'pipeline=%s grep=%s sort=%s\n' \
  "$pipeline_rc" \
  "${pipe_status[0]}" \
  "${pipe_status[1]}"
```

## 第四章：企业级容错与脚手架搭建

### 4.1 脚本安全基线

推荐基线：

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

shopt -s inherit_errexit 2>/dev/null || true
```

说明：

- `-e`：未被显式处理的命令失败时退出。
- `-E`：让 `ERR` trap 在函数、命令替换和子 Shell 中尽量继承。
- `-u`：读取未定义变量时报错。
- `pipefail`：管道中任一命令失败时，管道整体返回失败。
- `inherit_errexit`：减少命令替换中 `errexit` 被清除造成的漏报；旧 Bash 不支持时允许降级。

#### 4.1.1 `set -e`

❌ 错误/脆弱写法：没有失败即停，前置命令失败后仍继续执行危险操作。

```bash
#!/usr/bin/env bash

src="${1:?src is required}"
dst="${2:?dst is required}"

cp -- "$src" "$dst"
rm -rf -- "$src"
```

✅ 正确/健壮写法：非预期失败直接中止。

```bash
#!/usr/bin/env bash
set -euo pipefail

src="${1:?src is required}"
dst="${2:?dst is required}"

cp -- "$src" "$dst"
rm -rf -- "$src"
```

`set -e` 不适合表达“允许失败”的业务分支。预期失败必须显式处理。

❌ 错误/脆弱写法：`grep` 未匹配返回 1，会让脚本退出。

```bash
#!/usr/bin/env bash
set -euo pipefail

pattern="${1:?pattern is required}"
file="${2:?file is required}"

grep -q -- "$pattern" "$file"
printf 'continue processing\n'
```

✅ 正确/健壮写法：区分“未匹配”和“真正错误”。

```bash
#!/usr/bin/env bash
set -euo pipefail

pattern="${1:?pattern is required}"
file="${2:?file is required}"

if grep -q -- "$pattern" "$file"; then
  printf 'matched\n'
else
  rc=$?
  if [[ "$rc" -eq 1 ]]; then
    printf 'not matched\n'
  else
    printf 'grep failed: rc=%s\n' "$rc" >&2
    exit "$rc"
  fi
fi
```

算术表达式也有退出状态：表达式结果为 0 时，`((...))` 返回 1。

❌ 错误/脆弱写法：`i=0` 时 `((i++))` 的表达式值为 0，可能触发 `set -e` 退出。

```bash
#!/usr/bin/env bash
set -euo pipefail

i=0
((i++))
printf 'i=%s\n' "$i"
```

✅ 正确/健壮写法：使用不会返回 0 表达式值的递增形式，或显式忽略状态。

```bash
#!/usr/bin/env bash
set -euo pipefail

i=0
((i += 1))
printf 'i=%s\n' "$i"
```

#### 4.1.2 `set -u`

❌ 错误/脆弱写法：未定义变量被当作空字符串，可能把路径拼错。

```bash
#!/usr/bin/env bash
set -eo pipefail

rm -rf -- "$APP_HOME/tmp"
```

✅ 正确/健壮写法：必需变量使用 `:?`，可选变量使用 `:-`。

```bash
#!/usr/bin/env bash
set -euo pipefail

: "${APP_HOME:?APP_HOME is required}"
cache_dir="${CACHE_DIR:-$APP_HOME/tmp}"

rm -rf -- "$cache_dir"
```

读取可选位置参数时，也要使用默认值规避 `set -u`。

```bash
#!/usr/bin/env bash
set -euo pipefail

action="${1:-status}"
printf 'action=%s\n' "$action"
```

#### 4.1.3 `set -o pipefail`

默认情况下，管道的退出码是最后一个命令的退出码。前面的命令失败可能被吞掉。

❌ 错误/脆弱写法：`grep` 失败时，`awk` 仍可能成功，管道整体返回 0。

```bash
#!/usr/bin/env bash
set -eu

pattern="${1:?pattern is required}"
file="${2:?file is required}"

grep -- "$pattern" "$file" | awk '{print $1}' > /tmp/result.txt
printf 'pipeline succeeded\n'
```

✅ 正确/健壮写法：启用 `pipefail`，管道链任一环节失败都能向上传播。

```bash
#!/usr/bin/env bash
set -euo pipefail

pattern="${1:?pattern is required}"
file="${2:?file is required}"

grep -- "$pattern" "$file" | awk '{print $1}' > /tmp/result.txt
printf 'pipeline succeeded\n'
```

当管道中的失败属于预期业务分支时，不要依赖 `set -e`，应显式捕获。

```bash
#!/usr/bin/env bash
set -euo pipefail

pattern="${1:?pattern is required}"
file="${2:?file is required}"

if grep -- "$pattern" "$file" | awk '{print $1}' > /tmp/result.txt; then
  printf 'matched records exported\n'
else
  rc=$?
  printf 'pipeline failed or no records matched: rc=%s\n' "$rc" >&2
fi
```

### 4.2 资源清理与信号捕获

临时目录、锁文件、后台进程、挂载点等资源必须使用 `trap` 清理。

❌ 错误/脆弱写法：脚本被 `SIGINT`、`SIGTERM` 或中途错误打断时，临时目录会残留。

```bash
#!/usr/bin/env bash
set -euo pipefail

tmp_dir="$(mktemp -d)"

generate_report "$tmp_dir/report.txt"
upload_report "$tmp_dir/report.txt"

rm -rf -- "$tmp_dir"
```

✅ 正确/健壮写法：使用 `EXIT` 兜底清理，并保留原始退出码。

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

tmp_dir=""

cleanup() {
  local rc=$?

  if [[ -n "${tmp_dir:-}" && -d "$tmp_dir" ]]; then
    rm -rf -- "$tmp_dir"
  fi

  exit "$rc"
}

trap cleanup EXIT

tmp_dir="$(mktemp -d)"
generate_report "$tmp_dir/report.txt"
upload_report "$tmp_dir/report.txt"
```

`ERR` trap 用于记录故障上下文，`INT` 和 `TERM` trap 用于把信号转换成明确退出码。

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

log() {
  printf '%s\n' "$*" >&2
}

on_err() {
  local rc=$?
  local line="${1:-unknown}"
  local command="${2:-unknown}"

  log "ERROR rc=${rc} line=${line} command=${command}"
  exit "$rc"
}

on_int() {
  log 'received SIGINT'
  exit 130
}

on_term() {
  log 'received SIGTERM'
  exit 143
}

trap 'on_err "$LINENO" "$BASH_COMMAND"' ERR
trap on_int INT
trap on_term TERM

main() {
  false
}

main "$@"
```

生产脚本中的互斥执行应优先使用 `flock`，避免手写 `touch` 锁产生竞态。

❌ 错误/脆弱写法：检查和创建不是原子操作，多个进程可能同时进入临界区。

```bash
#!/usr/bin/env bash
set -euo pipefail

lock_file="/tmp/nightly-job.lock"

if [[ -e "$lock_file" ]]; then
  printf 'already running\n' >&2
  exit 1
fi

touch "$lock_file"
run_nightly_job
rm -f -- "$lock_file"
```

✅ 正确/健壮写法：使用文件描述符锁，进程退出时内核自动释放锁。

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

lock_file="/tmp/nightly-job.lock"
lock_fd=""

cleanup() {
  local rc=$?

  if [[ -n "${lock_fd:-}" ]]; then
    flock -u "$lock_fd" 2>/dev/null || true
    exec {lock_fd}>&- 2>/dev/null || true
  fi

  rm -f -- "$lock_file"
  exit "$rc"
}

trap cleanup EXIT

exec {lock_fd}>"$lock_file"

if ! flock -n "$lock_fd"; then
  printf 'already running\n' >&2
  exit 1
fi

run_nightly_job
```

企业级脚手架示例：

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

shopt -s inherit_errexit 2>/dev/null || true

readonly SCRIPT_NAME="${0##*/}"
readonly LOCK_FILE="/tmp/${SCRIPT_NAME}.lock"

tmp_dir=""
lock_fd=""

log() {
  local level="$1"
  shift
  printf '[%s] [%s] %s\n' "$(date '+%Y-%m-%dT%H:%M:%S%z')" "$level" "$*" >&2
}

die() {
  log "ERROR" "$*"
  exit 1
}

cleanup() {
  local rc=$?
  trap - EXIT INT TERM ERR

  if [[ -n "${tmp_dir:-}" && -d "$tmp_dir" ]]; then
    rm -rf -- "$tmp_dir"
  fi

  if [[ -n "${lock_fd:-}" ]]; then
    flock -u "$lock_fd" 2>/dev/null || true
    exec {lock_fd}>&- 2>/dev/null || true
  fi

  rm -f -- "$LOCK_FILE"
  exit "$rc"
}

on_err() {
  local rc=$?
  local line="${1:-unknown}"
  local command="${2:-unknown}"

  log "ERROR" "rc=${rc} line=${line} command=${command}"
  exit "$rc"
}

on_int() {
  log "WARN" "received SIGINT"
  exit 130
}

on_term() {
  log "WARN" "received SIGTERM"
  exit 143
}

usage() {
  printf 'usage: %s --config FILE [--dry-run] target...\n' "$SCRIPT_NAME" >&2
}

acquire_lock() {
  exec {lock_fd}>"$LOCK_FILE"

  if ! flock -n "$lock_fd"; then
    die "another instance is running"
  fi
}

run_job() {
  local config="$1"
  local dry_run="$2"
  shift 2

  local -a targets=("$@")
  local target

  tmp_dir="$(mktemp -d)"

  log "INFO" "config=${config} dry_run=${dry_run} tmp_dir=${tmp_dir}"

  for target in "${targets[@]}"; do
    [[ -n "$target" ]] || die "empty target is not allowed"
    log "INFO" "processing target=${target}"

    if [[ "$dry_run" == "true" ]]; then
      continue
    fi

    printf 'target=%s\n' "$target" >> "$tmp_dir/result.txt"
  done
}

main() {
  local config=""
  local dry_run=false
  local -a targets=()

  trap cleanup EXIT
  trap 'on_err "$LINENO" "$BASH_COMMAND"' ERR
  trap on_int INT
  trap on_term TERM

  while (($#)); do
    case "$1" in
      --config)
        [[ $# -ge 2 ]] || die '--config requires a value'
        config="$2"
        shift 2
        ;;
      --dry-run)
        dry_run=true
        shift
        ;;
      -h|--help)
        usage
        return 0
        ;;
      --)
        shift
        targets+=("$@")
        break
        ;;
      -*)
        die "unknown option: $1"
        ;;
      *)
        targets+=("$1")
        shift
        ;;
    esac
  done

  [[ -n "$config" ]] || die '--config is required'
  [[ -r "$config" ]] || die "config is not readable: $config"
  [[ "${#targets[@]}" -gt 0 ]] || die 'at least one target is required'

  acquire_lock
  run_job "$config" "$dry_run" "${targets[@]}"
}

main "$@"
```

生产评审清单：

```bash
#!/usr/bin/env bash

# 1. 是否显式使用 Bash，而不是依赖 /bin/sh。
# 2. 是否启用 set -Eeuo pipefail。
# 3. 是否所有变量展开都加了双引号。
# 4. 是否用数组表达多值参数。
# 5. 是否用 local 隔离函数内部变量。
# 6. 是否用 "$@" 转发参数。
# 7. 是否用 [[ ]]、case、while IFS= read -r 构建控制流。
# 8. 是否显式处理预期失败，例如 grep 未匹配。
# 9. 是否通过 trap 清理临时目录、锁和后台资源。
# 10. 是否保留并向上传播真实退出码。
```
