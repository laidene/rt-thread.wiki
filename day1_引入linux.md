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