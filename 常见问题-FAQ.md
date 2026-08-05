# 常见问题（FAQ）

## 安装后怎样确认 LATX 可用？

先确认两个翻译器都存在且可执行：

```sh
latu-runtime-manager status
```

预期结果包含：

```text
translator_x86_64=present
translator_i386=present
```

第一次运行建议使用静态链接程序，避免把 guest 运行时缺失误判为翻译器故障。
[编译、安装和运行](编译与运行)提供了 BusyBox 验证命令。

## 显式使用 LATX 能运行，直接执行 x86 程序却失败怎么办？

这通常说明 binfmt 尚未加载。安装 tar 包后重启系统，或在 systemd 系统上执行：

```sh
sudo systemctl restart systemd-binfmt.service
systemctl status systemd-binfmt.service
```

如果翻译器不在 `/usr/bin`，还要同步修改 `/usr/lib/binfmt.d/latx-*.conf` 中的路径。

## 为什么动态链接程序提示找不到解释器或共享库？

静态程序只需要翻译器；动态程序还需要包含 x86 动态链接器和共享库的 guest
运行时。先确认程序架构和链接方式：

```sh
file /path/to/program
readelf -l /path/to/program | grep interpreter
```

再查看 LATX 当前选择的运行时目录：

```sh
latx-x86_64 -runtime-info
latx-i386 -runtime-info
```

输出中的 `runtime_root` 必须包含程序需要的动态链接器和库。安装方法见
[编译、安装和运行](编译与运行)。临时测试其他目录可使用
`LAT_LD_PREFIX=/path/to/root` 或 `-L /path/to/root`。

## ABI 1.0 和 ABI 2.0 的 runtime 路径为什么不同？

LATX 构建时自动检测宿主 ABI，并写入对应默认路径：

| 宿主 ABI | i386 | x86_64 |
| --- | --- | --- |
| ABI 1.0 | `/usr/gnemul/latx-i386` | `/usr/gnemul/latx-x86_64` |
| ABI 2.0 | `/usr/gnemul/lat-i386` | `/usr/gnemul/lat-x86_64` |

请在与安装目标 ABI 一致的环境中构建，并用 `-runtime-info` 检查实际选择，不要只
根据目录名猜测。

## 程序需要 AVX 怎么办？

`build32.sh` 和 `build64.sh` 都接受 `-a`：

```sh
./latxbuild/build32.sh -c -a
./latxbuild/build64.sh -c -a
```

`-a` 会在配置阶段传入 `--enable-latx-avx-opt`，为当前构建目标启用 x86 AVX
指令翻译支持。切换 AVX 支持时必须使用 `-c` 重新生成构建配置。AVX 构建默认向
guest 上报相关 CPUID；`LATX_AVX_CPUID=0` 会改变 AVX 相关 CPUID 上报，但不会
关闭已经编译的 AVX 翻译，也不能在 guest 运行中切换。

## .NET 或 Java 程序出现并发或内存序异常怎么办？

先按 [memory-model-config](https://github.com/lat-opensource/memory-model-config)
说明检查并配置 TSO，再判断是否为 LATX 翻译问题。记录测试前后的配置和现象，
避免把宿主内存模型差异误判为 guest 程序缺陷。

## 程序检测到虚拟化环境并拒绝运行怎么办？

可以为单次运行尝试：

```sh
LATX_ANONYM=1 latx-x86_64 /path/to/program
```

该选项会隐藏部分 LATX 特征，并自动关闭 AOT。它只影响当前进程；确认有效后再按
[配置与环境变量](配置与环境变量)写入某个 guest 的配置 section。

## 浮点结果或精度异常怎么办？

先保存可重复输入和原始结果，再尝试软浮点：

```sh
LATX_SOFTFPU=1 latx-x86_64 /path/to/program
```

软浮点会关闭 AOT 和 rounding 优化，通常会降低性能。它适合归因或兼容性绕过，
不能代替提交最小复现。

## SIGSEGV 且 `si_code=2` 怎么排查？

先确认 guest 映射本应具有相应权限，并记录宿主页大小：

```sh
getconf PAGESIZE
```

如果问题只在 16K 页内核出现，可在 4K 页内核复现对比，判断是否与 4K/16K
影子页兼容路径有关。这是归因步骤，不代表所有 SIGSEGV 都是页大小问题。继续按
[调试与问题定位指南](调试与问题定位指南)比较版本、runtime、LAT-TCG 和
QEMU-TCG。

## 怎样提交一个可处理的问题？

提交 [Issue](https://github.com/lat-opensource/lat/issues) 时至少附上：

- LATX 版本或 commit；
- 宿主发行版、LoongArch ABI、`uname -a` 和 `getconf PAGESIZE`；
- guest 文件的 `file` 输出，以及静态或动态链接信息；
- `latx-x86_64 -runtime-info` 或 `latx-i386 -runtime-info` 输出；
- 完整运行命令、环境变量、错误输出和稳定复现步骤；
- 能否在其他 LATX 版本、LAT-TCG、QEMU-TCG 或原生 x86 环境复现。

请不要只上传截图；可搜索和复制的文本日志更便于定位。
