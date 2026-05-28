# qemu启动脚本开启安全模式

```bat
@echo off
cd /d "%~dp0"

qemu-system-aarch64 ^
-M virt,gic-version=2,virtualization=on,secure=on  ^
-cpu cortex-a53 ^
-m 256M ^
-smp 4 ^
-kernel rtthread.bin ^
-nographic ^
-serial mon:stdio -s -S
```

<img width="1566" height="396" alt="image" src="https://github.com/user-attachments/assets/e86d9a34-369e-4270-8fd6-f44161acaf7a" />
