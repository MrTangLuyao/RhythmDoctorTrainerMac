# Linux 验证清单 · LINUX_VERIFY.md

> 这份清单给**在 Linux 上的人**照着一条条跑，用来验证 `install.sh` / `uninstall.sh` 的
> Linux 分支真的能装上、能加载、能干净卸载。
>
> 作者在 macOS 上完成了改动并做了以下验证：`dotnet build` 全绿、`bash -n` 通过、`shellcheck`
> 零告警、macOS 安装/卸载行为不变、并用「伪造 `uname` + 合成 Steam 目录树」在 macOS 的
> **bash 3.2**（比任何 Linux 上的 bash 都更挑剔）上跑通了 Linux 那条代码路径的 shell 逻辑。
> **但作者没有 Linux 机器，无法真机验证。** 下面这些步骤就是需要你来跑的。
>
> 适用对象：**原生 Linux 版**《Rhythm Doctor》（`Rhythm Doctor.x86_64` + `UnityPlayer.so` +
> `Rhythm Doctor_Data/`，Mono 后端）。如果你是用 **Proton/Wine 跑 Windows 版**，目录布局、
> 进程名、日志路径都不一样，本脚本不适用（见文末「Proton 注意」）。

---

## 0. 先决条件

- 已通过 Steam 安装**原生 Linux 版**《Rhythm Doctor》。
- 有 `bash`、`git`、`curl`、`pgrep`（procps）、`awk`。大多数桌面发行版默认就有；缺了脚本会报错并提示用包管理器装。
- `.NET SDK` 不需要预装——脚本会在缺失时自动装到 `~/.dotnet`（约 200MB，免 sudo，可整目录删除）。

```bash
# 一次性确认工具齐全（任何一个打印 "not found" 就先用包管理器补上）
for c in bash git curl pgrep awk; do command -v "$c" >/dev/null && echo "ok: $c" || echo "MISSING: $c"; done
```
- **预期**：5 个全是 `ok:`。
- **失败征兆**：出现 `MISSING:` → 用 `sudo apt install <pkg>` / `sudo dnf install <pkg>` / `sudo pacman -S <pkg>` 补装。

---

## 1. 定位游戏的 Managed 目录（并设好后续步骤用的变量）

下面这段会自动在所有常见 Steam 库（含 `libraryfolders.vdf` 里登记的自定义库）里找到游戏，
并把结果存进 `MANAGED` / `LOG`，**后面每一步都复用这两个变量**。把它整段贴进终端：

```bash
GAME_SUBPATH="Rhythm Doctor_Data/Managed"
STEAM_ROOTS=("$HOME/.local/share/Steam" "$HOME/.steam/steam" "$HOME/.steam/root" \
             "$HOME/.var/app/com.valvesoftware.Steam/.local/share/Steam")
MANAGED=""
for root in "${STEAM_ROOTS[@]}"; do
  libs=("$root")                                   # 默认库 = Steam 根自身
  vdf="$root/steamapps/libraryfolders.vdf"
  if [ -f "$vdf" ]; then                           # 叠加 vdf 里登记的自定义库（用 read 而非 $() 以兼容带空格的路径）
    while IFS= read -r p; do [ -n "$p" ] && libs+=("$p"); done \
      <<< "$(awk -F'"' '/"path"/{print $4}' "$vdf" 2>/dev/null)"
  fi
  for lib in "${libs[@]}"; do
    cand="$lib/steamapps/common/Rhythm Doctor/$GAME_SUBPATH"
    [ -f "$cand/Assembly-CSharp.dll" ] && MANAGED="$cand" && break 2
  done
done
LOG="$HOME/.config/unity3d/7th Beat Games/Rhythm Doctor/Player.log"
echo "MANAGED = $MANAGED"
echo "LOG     = $LOG"
```

- **预期**：`MANAGED = .../Rhythm Doctor/Rhythm Doctor_Data/Managed`，且这个目录里有 `Assembly-CSharp.dll`：
  ```bash
  ls "$MANAGED/Assembly-CSharp.dll" && ls "$MANAGED/../../Rhythm Doctor.x86_64"
  ```
  两条都应打印出文件路径（后者证明这确实是原生 Linux 版）。
- **失败征兆**：`MANAGED =`（空）→ 游戏不在任何标准库里。手动找一下，然后在第 3 步用 `MANAGED=... ./install.sh` 显式指定：
  ```bash
  find "$HOME/.local/share/Steam" "$HOME/.steam" /run/media /mnt -name "Rhythm Doctor.x86_64" 2>/dev/null
  ```
  > 注：上面这段查找逻辑和 `install.sh` 里的**完全一致**（同样的 `STEAM_ROOTS` + 同样的 `awk -F'"' '/"path"/{print $4}'` 解析 vdf）。这一步能找到，安装脚本就能找到。

---

## 2. 退出游戏（脚本拒绝在游戏运行时打补丁）

```bash
pgrep -f "Rhythm Doctor.x86_64" && echo "游戏在跑，先退出" || echo "未运行，可以装"
```
- **预期**：`未运行，可以装`。
- **失败征兆**：打印出 PID → 游戏还开着（含 Steam 启动器残留进程），先彻底退出再继续。

---

## 3. 运行安装脚本

**从源码（推荐首次验证用，能看到完整日志）：**
```bash
git clone https://github.com/MrTangLuyao/RhythmDoctorTrainerMac.git
cd RhythmDoctorTrainerMac
./install.sh
```

**或懒人一键（改动合并进 main 之后才可用）：**
```bash
curl -fsSL https://raw.githubusercontent.com/MrTangLuyao/RhythmDoctorTrainerMac/refs/heads/main/install.sh | bash
```

**如果第 1 步 `MANAGED` 找到了但你想强制指定**（例如游戏在外置盘）：
```bash
MANAGED="$MANAGED" ./install.sh
```

### 预期输出（按出现顺序）
1. （仅当未装 .NET）`==> 未发现 .NET SDK，自动安装到 ~/.dotnet（约 200MB，一次性）…` 后跟 dotnet-install 的下载日志。
2. `==> 编译修改器 DLL`，紧接着一段 build 摘要，**最后一行应是 `0 Error(s)`**。
3. `==> 织入 Assembly-CSharp.dll（把 Loader.Init 织进 RDStartup.Setup）`，然后：
   - `[backup] created Assembly-CSharp.dll.rdtrainer-backup`（首次）或 `[backup] reusing existing pristine backup`（重装）
   - `[copy] 0Harmony.dll + RDTrainerMac.dll -> Managed/`
   - `[patch] inserted call to RDTrainerMac.Loader.Init() at start of RDStartup.Setup`
   - `[write] /.../Rhythm Doctor_Data/Managed/Assembly-CSharp.dll`
   - `DONE.`
4. `==> 完成！…`，其中**验证那一行应显示 Linux 的日志路径**：
   `grep RDTrainerMac "$HOME/.config/unity3d/7th Beat Games/Rhythm Doctor/Player.log"`

### 失败征兆 → 对应原因
| 看到的报错 | 含义 / 处理 |
|---|---|
| `ERROR: 不支持的平台：<X>` | `uname -s` 不是 `Linux`（正常 Linux 不会触发）。 |
| `ERROR: 需要 git。…` | 装 git：`sudo apt install git` 等。 |
| `ERROR: 需要 curl 才能下载 .NET SDK…` | 装 curl，或先自行装好 .NET 让 `dotnet` 进 PATH。 |
| `ERROR: 找不到 Assembly-CSharp.dll。已尝试以下路径：` + 一串候选 | 游戏不在候选库里 → 用 `MANAGED=/真实路径/.../Managed ./install.sh`。 |
| `ERROR: 游戏正在运行，请先退出再安装。` | 回到第 2 步退游戏。 |
| build 摘要里有 `N Error(s)`（N>0） | `MANAGED` 指错了目录（缺 `UnityEngine*.dll` 等引用），或 .NET SDK 异常。核对第 1 步的路径。 |
| `ERROR: NuGet 缓存里找不到 net472 0Harmony.dll` | 还原 NuGet 包失败（多半断网）。联网后重跑。 |

### 安装后立即自查 Managed 目录
```bash
ls -la "$MANAGED" | grep -E 'Assembly-CSharp.dll(.rdtrainer-backup)?|RDTrainerMac.dll|0Harmony.dll'
```
- **预期**：四个文件都在——`Assembly-CSharp.dll`、`Assembly-CSharp.dll.rdtrainer-backup`、`RDTrainerMac.dll`、`0Harmony.dll`。
- **失败征兆**：缺 `RDTrainerMac.dll` 或 `0Harmony.dll` → 织入步骤没跑完，回看第 3 步日志。

---

## 4. 通过 Steam 启动游戏，确认补丁加载

**正常用 Steam 启动**《Rhythm Doctor》，进到标题画面后退出（或留着），然后：

```bash
grep RDTrainerMac "$LOG"
```
- **预期**：能看到类似
  `... v2.20m loaded · ... · Menu key = F3 · patches ok=4 fail=0`

**作者要求的关键判定**（`ok=4 fail=0` 才算完全成功）：
```bash
grep -E "patches ok=4 fail=0" "$LOG" && echo "✅ PASS：4 个补丁全部生效" || echo "❌ 未匹配，见下"
```
- **预期**：`✅ PASS：4 个补丁全部生效`。
- **失败征兆**：
  - 命令报「无此文件」→ 游戏还没用 Steam 启动过，或日志在别处。找一下：
    ```bash
    find "$HOME/.config/unity3d" -name Player.log 2>/dev/null
    ```
    若实际路径不同，把 `LOG` 改成它再 grep。
  - 匹配到 `patches ok=… fail=N`（N>0）→ 部分 Harmony 补丁没挂上（通常是游戏版本漂移），修改器能开但个别功能可能失效。把 `fail` 那几行连同游戏版本号贴出来反馈。
  - 完全 grep 不到 `RDTrainerMac` → 织入没生效。常见原因：① Steam 更新/「验证文件完整性」把 `Assembly-CSharp.dll` 还原了 → 重跑 `install.sh`；② Steam 启的是 Proton/Windows 版而非原生版（见文末）。

---

## 5. 进游戏实测

- 进任意画面按 **F3** 开/关修改器菜单。
- 非关卡画面（标题 / 选关…）**左上角**应出现小窗「✓ 游戏已修改 · 按 F3 打开/关闭 修改器菜单」，打开菜单或进关卡时自动隐藏。
- **预期**：F3 能呼出 IMGUI 菜单。
- **失败征兆**：按 F3 没反应但第 4 步 grep 到了 loaded → 可能是输入焦点/键位问题，先确认窗口在前台；把 `Player.log` 里 `RDTrainerMac` 附近的报错贴出来。

---

## 6. 回滚 / 还原原版（两种方式，任选其一验证）

### 方式 A：用本仓库的卸载脚本
```bash
./uninstall.sh                       # 或：MANAGED="$MANAGED" ./uninstall.sh
```
- **预期**依次出现：
  - `restored Assembly-CSharp.dll from backup`
  - `removed RDTrainerMac.dll + 0Harmony.dll`
  - `Done — 游戏已还原为原版。`
- 还原后自查（应当**什么都不打印**）：
  ```bash
  ls "$MANAGED" | grep -E 'RDTrainerMac.dll|0Harmony.dll|rdtrainer-backup' || echo "干净 ✅"
  ```
- 重新用 Steam 启动游戏后，`grep RDTrainerMac "$LOG"` 不应再有**新增**的 loaded 行（旧日志里的历史行不算）。
- **失败征兆**：
  - `no backup found; …` → 没找到 `*.rdtrainer-backup`（可能从没装过，或 `MANAGED` 指错）。用方式 B。
  - `ERROR: Rhythm Doctor is running.` → 先退游戏。

### 方式 B：用 Steam 校验（最权威的「还原原版」）
Steam → 库 → 右键《Rhythm Doctor》→ 属性 → 已安装文件 → **验证游戏文件完整性**。
- **预期**：Steam 重新下载/还原 `Assembly-CSharp.dll` 到官方版本。
- **注意**：Steam 校验只管它自己跟踪的文件，**不会删** `RDTrainerMac.dll` / `0Harmony.dll`（它们是多出来的文件）。这两个 DLL 留着无害（钩子已被还原，游戏不会去加载它们），想彻底干净就手动删：
  ```bash
  rm -f "$MANAGED/RDTrainerMac.dll" "$MANAGED/0Harmony.dll"
  ```

---

## 一次性把 1→6 跑完的「冒烟测试」速查

```bash
# 1) 定位（与上面第 1 步同一段，空格安全）
GAME_SUBPATH="Rhythm Doctor_Data/Managed"
STEAM_ROOTS=("$HOME/.local/share/Steam" "$HOME/.steam/steam" "$HOME/.steam/root" \
             "$HOME/.var/app/com.valvesoftware.Steam/.local/share/Steam")
MANAGED=""
for root in "${STEAM_ROOTS[@]}"; do
  libs=("$root"); vdf="$root/steamapps/libraryfolders.vdf"
  [ -f "$vdf" ] && while IFS= read -r p; do [ -n "$p" ] && libs+=("$p"); done \
    <<< "$(awk -F'"' '/"path"/{print $4}' "$vdf" 2>/dev/null)"
  for lib in "${libs[@]}"; do c="$lib/steamapps/common/Rhythm Doctor/$GAME_SUBPATH"
    [ -f "$c/Assembly-CSharp.dll" ] && MANAGED="$c" && break 2; done
done
LOG="$HOME/.config/unity3d/7th Beat Games/Rhythm Doctor/Player.log"; echo "MANAGED=$MANAGED"

# 2) 确认没在跑 → 3) 装
pgrep -f "Rhythm Doctor.x86_64" >/dev/null && echo "退游戏！" || ./install.sh

# 4) 启动 Steam 游戏后：
grep -E "patches ok=4 fail=0" "$LOG" && echo "✅ PASS" || echo "❌ 看 LINUX_VERIFY.md 第 4 步"

# 6) 还原
./uninstall.sh
```

---

## Proton 注意（重要）

本脚本针对**原生 Linux 版**。如果你的 Steam 实际启动的是 **Proton/Wine 下的 Windows 版**：

- 目录里不会有 `Rhythm Doctor.x86_64` / `UnityPlayer.so`，而是 `.exe`；进程名也不是它，第 2 步的 `pgrep` 判定会失准。
- 日志通常落在 Proton 的虚拟 `compatdata`（`.../steamapps/compatdata/<appid>/pfx/...`）里，而不是 `~/.config/unity3d/...`，第 4 步 grep 会找不到。
- `Assembly-CSharp.dll` 仍是同一份 Mono IL，**织入本身大概率还能成**，但「找游戏 / 判进程 / 看日志」三处的路径假设都不成立。

如果你确实在用 Proton，请先在 Steam 里把《Rhythm Doctor》强制改用**原生 Linux 版**（属性 → 兼容性 → 取消勾选「强制使用特定 Steam Play 兼容性工具」），再从第 1 步开始。
