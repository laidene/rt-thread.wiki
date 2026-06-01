# rtt使用hcvcall来唤醒rtt

```bat
# bsp\qemu-virt64-aarch64\xqemu.bat
secure=on
```


```c
// libcpu\aarch64\common\cpu_psci.c

static int psci_cpu_boot(rt_uint32_t cpuid, rt_uint64_t entry)
{
    //return rt_psci_cpu_on(cpuid, entry);
    return rt_hw_hypercall(HYPERCALL_CPU_ON, cpuid, entry, 0, 0, 0, 0, 0);
}



// libcpu\aarch64\cortex-a\hyp_vector.S

    movz    w16, #(HYPERCALL_CPU_ON_ID >> 16), lsl #16
    add     w16, w16, #(HYPERCALL_CPU_ON_ID & 0xffff)
    cmp     w0, w16
    b.eq    hyp_hvc_cpu_on



/*
 * x1 = target MPIDR
 * x2 = entry point
 * x3 = context_id
 */
hyp_hvc_cpu_on:
    movz    w0, #(PSCI_0_2_FN64_CPU_ON >> 16), lsl #16
    add     w0, w0, #(PSCI_0_2_FN64_CPU_ON & 0xffff)
    smc     #0
    eret_zero_x1_x3
```


# 引入linux
```bat
# 中文乱码问题
[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new()                                                                                                                                                                    
.\xqemu.bat

# 给虚拟版加一个虚拟串口并绑定到2333端口
-chardev socket,host=127.0.0.1,port=2333,server=on,wait=off,telnet=on,id=linux_console ^
-device virtio-serial-device,bus=virtio-mmio-bus.0 ^
-device virtconsole,chardev=linux_console ^

#给虚拟版一个虚拟块设备用来提供linux跟文件系统
-drive if=none,file=ubuntu-rootfs.img,format=raw,id=vdisk0 ^
-device virtio-blk-device,drive=vdisk0,bus=virtio-mmio-bus.1 ^


# 启动时给rtt系统看到自己的设备树文件
-dtb rtt.dtb ^

# 复制linux的镜像和设备树到内存
-device loader,file=Image,addr=0x48200000,force-raw=on ^
-device loader,file=linux.dtb,addr=0x4f000000,force-raw=on
```

# 提取虚拟板的完整设备树

```bat
# bsp\qemu-virt64-aarch64\dump_dtb.bat
qemu-system-aarch64 ^
  -M virt,gic-version=2,virtualization=on,secure=on,dumpdtb=all.dtb ^
  -cpu cortex-a53 ^
  -m 256M ^
  -smp 4


dtc -I dtb -O dts -o all.dts all.dtb      
```

```dts
// all.dts
        //起始地址 0x40000000 大小0x10000000
	memory@40000000 {
		reg = <0x00 0x40000000 0x00 0x10000000>;
		device_type = "memory";
	};

// rtt.dts
	memory@40000000 {
		reg = <0x00 0x40000000 0x00 0x8000000>;
		device_type = "memory";
	};

// linux.dts
	memory@40000000 {
		reg = <0x00 0x48000000 0x00 0x8000000>;
		device_type = "memory";
	};

// rtt.dts 删除mmio

// linux.dts
	virtio_mmio@a000000 {
		dma-coherent;
		interrupts = <0x00 0x10 0x01>;
		reg = <0x00 0xa000000 0x00 0x200>;
		compatible = "virtio,mmio";
	};

	virtio_mmio@a000200 {
		dma-coherent;
		interrupts = <0x00 0x11 0x01>;
		reg = <0x00 0xa000200 0x00 0x200>;
		compatible = "virtio,mmio";
	};

// all.dts
	cpus {
		#size-cells = <0x00>;
		#address-cells = <0x01>;

		cpu-map {

			socket0 {

				cluster0 {

					core0 {
						cpu = <0x8004>;
					};

					core1 {
						cpu = <0x8003>;
					};

					core2 {
						cpu = <0x8002>;
					};

					core3 {
						cpu = <0x8001>;
					};
				};
			};
		};

		cpu@0 {
			phandle = <0x8004>;
			reg = <0x00>;
			enable-method = "psci";
			compatible = "arm,cortex-a53";
			device_type = "cpu";
		};

		cpu@1 {
			phandle = <0x8003>;
			reg = <0x01>;
			enable-method = "psci";
			compatible = "arm,cortex-a53";
			device_type = "cpu";
		};

		cpu@2 {
			phandle = <0x8002>;
			reg = <0x02>;
			enable-method = "psci";
			compatible = "arm,cortex-a53";
			device_type = "cpu";
		};

		cpu@3 {
			phandle = <0x8001>;
			reg = <0x03>;
			enable-method = "psci";
			compatible = "arm,cortex-a53";
			device_type = "cpu";
		};
	};

// rtt.dts
cpus {
      #size-cells = <0x00>;
      #address-cells = <0x01>;

      cpu-map {
          socket0 {
              cluster0 {
                  core0 { cpu = <0x8001>; };
                  core1 { cpu = <0x8002>; };
              };
          };
      };

      cpu@0 {
          phandle = <0x8001>;
          reg = <0x00>;
          enable-method = "psci";
          compatible = "arm,cortex-a53";
          device_type = "cpu";
      };

      cpu@1 {
          phandle = <0x8002>;
          reg = <0x01>;
          enable-method = "psci";
          compatible = "arm,cortex-a53";
          device_type = "cpu";
      };
  };

// linux.dts

cpus {
    #size-cells = <0x00>;
    #address-cells = <0x01>;

    cpu-map {
        socket0 {
            cluster0 {
                core0 { cpu = <0x8001>; };
                core1 { cpu = <0x8002>; };
            };
        };
    };

    cpu@2 {
        phandle = <0x8001>;
        reg = <0x02>;
        enable-method = "psci";
        compatible = "arm,cortex-a53";
        device_type = "cpu";
    };

    cpu@3 {
        phandle = <0x8002>;
        reg = <0x03>;
        enable-method = "psci";
        compatible = "arm,cortex-a53";
        device_type = "cpu";
    };
};
```

