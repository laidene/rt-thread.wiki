# 划分好两个系统的设备树

# 此时linux会重新配置真实中断，所以会rtt出现问题,并且此时用的smc，且没有安装el2异常向量表。

# 安装异常向量表

# 添加psci version 处理 和标准hvc cpu_on的处理 并且在唤醒cpu3时指定自己的入口。

# 开启stage-2
给 GICC 的地址空间 0x800_0000-0x81f_ffff的地址开放读写
给 mmio地址开放读写
然后Linux写 gicd的空间就会陷入el2