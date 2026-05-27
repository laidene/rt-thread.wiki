## linux_cpu3_trampoline 流程图

```mermaid
%%{init: {"flowchart": {"curve": "stepAfter"}} }%%
flowchart TD
    A["CPU3 被 PSCI CPU_ON 拉起"] --> B["进入 linux_cpu3_trampoline"]
    B --> C["读取 CurrentEL"]
    C --> D{"当前在 EL2 吗？"}

    D -- "是" --> E["设置 EL2 栈<br/>sp = linux_cpu3_hyp_stack_top"]
    E --> F["设置 EL2 异常向量表<br/>VBAR_EL2 = hyp_vectors"]
    F --> G["调用 linux_el2_prepare()"]

    G --> G1["配置 timer/counter<br/>CNTHCTL_EL2 / CNTVOFF_EL2"]
    G1 --> G2["准备 stage-2 页表<br/>RAM / virtio / GIC 映射"]
    G2 --> G3["准备 GICD shadow<br/>预配置 Linux 中断"]
    G3 --> G4["初始化 GICH/GICV<br/>准备虚拟中断注入"]
    G4 --> G5["设置 HCR_EL2<br/>RW / IMO / SWIO / VM"]
    G5 --> H["设置 SPSR_EL2<br/>EL1h + DAIF mask"]

    H --> I["设置 Linux 启动参数<br/>x0 = DTB<br/>x1/x2/x3 = 0"]
    I --> J["设置 ELR_EL2 = Linux Image"]
    J --> K["eret"]
    K --> L["进入 Linux EL1"]

    D -- "否" --> M["直接设置 Linux 启动参数<br/>x0 = DTB<br/>x1/x2/x3 = 0"]
    M --> N["br Linux Image"]
    N --> L
```