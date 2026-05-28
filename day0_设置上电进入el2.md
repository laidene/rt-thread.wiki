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




# 设置hypervisor的异常向量表
```asm
.init_cpu_hyp:
    msr     spsel, #1
    mov     sp, stack_top

    get_phy x1, hyp_vectors /* libcpu\aarch64\cortex-a\hyp_vector.S */
    mrs     x0, vbar_el2
    cmp     x0, x1
    beq     .init_cpu_hyp_vector_ready

    msr     vbar_el2, x1
    isb

.init_cpu_hyp_vector_ready:
```

# 创建一个调用hvc的命令
```c
#include <rtthread.h>
#include <armv8.h>
#include <hypercall.h>


#define HYPERCALL_DEBUG_ID    0xc5000001
#define HYP_CUSTOM_TEST_VALUE 0xdeadcccc

static int hyp(int argc, char **argv)
{
    if (!rt_strcmp(argv[1], "custom")) {
        rt_uint32_t ret;

        ret = rt_hw_hypercall(HYPERCALL_DEBUG_ID, 0x12345678, 1, 2, 3, 4, 5, 6);
        rt_kprintf("custom hvc call: ret=0x%08x\n", ret);

        return ret == HYP_CUSTOM_TEST_VALUE ? RT_EOK : -RT_ERROR;
    }

    rt_kprintf("Usage: hyp custom\n");

    return -RT_ERROR;
}
MSH_CMD_EXPORT(hyp, hypervisor cmd);
```

<img width="1095" height="287" alt="image" src="https://github.com/user-attachments/assets/21159da3-90fe-425e-82c0-6f04578f74c1" />

