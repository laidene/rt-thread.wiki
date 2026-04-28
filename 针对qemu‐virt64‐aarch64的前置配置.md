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
```
