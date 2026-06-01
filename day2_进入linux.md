# 编译rtt的设备树

```shell
# 编译设备树
dtc -I dts -O dtb -o rtt.dtb rtt.dts
dtc -I dts -O dtb -o linux.dtb linux.dts
# 反汇编设备树
dtc -O dts -I dtb -o rtt_dump.dts rtt.dtb
```

# 修改启动脚本
```bat
# bsp\qemu-virt64-aarch64\xqemu.bat
@echo off
cd /d "%~dp0"

qemu-system-aarch64 ^
-M virt,gic-version=2,virtualization=on,secure=on  ^
-cpu cortex-a53 ^
-m 256M ^
-smp 4 ^
-kernel rtthread.bin ^
-nographic ^
-serial mon:stdio ^
-chardev socket,host=127.0.0.1,port=2333,server=on,wait=off,telnet=on,id=linux_console ^
-device virtio-serial-device,bus=virtio-mmio-bus.0 ^
-device virtconsole,chardev=linux_console ^
-drive if=none,file=ubuntu-rootfs.img,format=raw,id=vdisk0 ^
-device virtio-blk-device,drive=vdisk0,bus=virtio-mmio-bus.1 ^
-dtb rtt.dtb ^
-device loader,file=Image,addr=0x48200000,force-raw=on ^
-device loader,file=linux.dtb,addr=0x4f000000,force-raw=on -s -S
```

# 修改rtt的核心数
```xml
# bsp\qemu-virt64-aarch64\.config
CONFIG_RT_CPUS_NR=2
```

# 限制rtt内存,不能读写linux的内存
```c
// libcpu\aarch64\common\setup.c
#ifdef SOC_VIRT64_AARCH64
    #define RTT_LINUX_RAM_START 0x48000000UL
    #define RTT_LINUX_RAM_END   0x50000000UL
#endif

    rt_fdt_scan_memory();

#ifdef SOC_VIRT64_AARCH64
      /*                                                                                                                                    
       * QEMU patches /memory back to full 256M.                                                                                            
       * Reserve upper 128M for Linux: 0x48000000 - 0x50000000.                                                                             
       */
    rt_memblock_reserve_memory("linux-ram", RTT_LINUX_RAM_START, RTT_LINUX_RAM_END, MEMBLOCK_NONE);
#endif
```

# 禁用rtt的mmio初始化
```c
// bsp\qemu-virt64-aarch64\drivers\drv_virtio.c
//INIT_DEVICE_EXPORT(rt_virtio_devices_init);
```

# 查看linux的内存魔数
```shell
x/16bx 0x48200000
x/4bx 0x4f000000
```

<img width="1382" height="728" alt="image" src="https://github.com/user-attachments/assets/4567e4fb-d653-41a4-9a98-79355d0dd244" />
<img width="1195" height="635" alt="image" src="https://github.com/user-attachments/assets/a61260e9-0ca0-4ad0-a1ff-5c415da1f8cc" />
