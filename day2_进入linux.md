```shell
# 编译设备树
dtc -I dts -O dtb -o rtt.dtb rtt.dts
# 反汇编设备树
dtc -O dts -I dtb -o rtt_dump.dts rtt.dtb
```