# vscode配置
```json
//.vscode\settings.json
{
    "files.exclude": {
        /* 保留qemu-virt64-aarch64开发板 */
        "bsp/[!q]*": true,
        "bsp/qemu-[!v]*": true,
        "bsp/qemu-v[!i]*": true,
        "bsp/qemu-virt64-riscv": true,

        /* 保留libcpu/aarch64目录 */
        "libcpu/[!aKS]*": true,
        "libcpu/a[!a]*": true,

        /* 排除目录 */
        "documentation":true,
        "examples":true,
    },


    "editor.insertSpaces": true,
    "editor.tabSize": 4,
    "search.useIgnoreFiles": true,

    "C_Cpp.errorSquiggles": "disabled",
    "explorer.autoReveal": true,
}
```

# 编译简化
```makefile
#bsp\qemu-virt64-aarch64\Makefile
scons:=python -m SCons -j4

all:
	@$(scons)

clean:
	@$(scons) -c

copy:
	@$(scons) --copy -s

menuconfig:
	@$(scons) --menuconfig

rebuild:
	@$(scons) -c
	@$(scons)

```

# 编译器指定

```cmd
$env:RTT_EXEC_PATH = 'C:\Program Files (x86)\Arm GNU Toolchain aarch64-none-elf\14.3 rel1\bin'
echo $env:RTT_EXEC_PATH
make
```

# 调试
```cmd
# 安装msys2
# 进入msys2 MSYS
# pacman -Syu
# pacman -S mingw-w64-ucrt-x86_64-gdb-multiarch

gdb-multiarch bsp/qemu-virt64-aarch64/rtthread.elf -ex 'target remote :1234' `
-ex "shell chcp 65001" `
-ex "source .gdbinit" `
-ex "dashboard -layout breakpoints assembly source stack variables"
```


```cmd
@echo off
```

# 反汇编
```cmd
aarch64-none-elf-objdump -d .\bsp\qemu-virt64-aarch64\rtthread.elf
```