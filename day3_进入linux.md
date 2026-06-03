# 划分好两个系统的设备树

# 此时linux会重新配置真实中断，所以会rtt出现问题,并且此时用的smc，且没有安装el2异常向量表。

# 安装异常向量表

# 添加psci version 处理 和标准hvc cpu_on的处理 并且在唤醒cpu3时指定自己的入口。

# 开启stage-2
Guest GICC IPA 0x08010000-0x0801ffff maps to real GICV
Guest GICD IPA 0x08000000 deliberately stays unmapped
```c
L0 index = (vaddr >> 39) & 0x1ff
L1 index = (vaddr >> 30) & 0x1ff
L2 index = (vaddr >> 21) & 0x1ff
L3 index = (vaddr >> 1)  & 0x1ff
offset   =  vaddr        & 0xfff
```


linux地址
    1 内存地址 0x08000000-0x48000000
    2 mmio地址 0x0a000000
    3 gicd和gicc 0x08000000-0x0801ffff
0x48000000 的 l1_index =1