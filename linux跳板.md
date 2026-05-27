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


## 进去rtt的跳板
```mermaid
%%{init: {"flowchart": {"curve": "stepAfter"}} }%%                                                                                         
  flowchart TD                                                                                                                               
      A["CPU0 进入 _start<br/>x0 = DTB 物理地址"] --> B["保存启动参数<br/>x21~x24"]                                                          
      B --> C["设置早期 boot 栈地址<br/>stack_top = .boot_cpu_stack_top"]                                                                    
      C --> D["调用 init_cpu_el()"]                                                                                                          
      D --> E{"当前异常级"}                                                                                                                  
                                                                                                                                             
      E -- "EL2" --> F[".init_cpu_hyp"]                                                                                                      
      F --> G["设置 EL2 栈<br/>SP = stack_top"]                                                                                              
      G --> H["设置 VBAR_EL2 = hyp_vectors"]                                                                                                 
      H --> I["允许 EL1 访问 <br/>physical counter/timer<br/>CNTHCTL_EL2 / CNTVOFF_EL2"]                                                          
      I --> J["设置 HCR_EL2<br/>RW=1, SWIO=1<br/>EL1 使用 AArch64"]                                                                          
      J --> K["设置 SPSR_EL2 = <br/>EL1h + DAIF mask"]                                                                                            
      K --> L["设置 ELR_EL2 = .init_cpu_sys"]                                                                                                
      L --> M["eret 降到 EL1"]                                                                                                               
                                                                                                                                             
      E -- "EL1" --> N[".init_cpu_sys"]                                                                                                      
      M --> N                                                                                                                                
      N --> O["配置 EL1 基础状态<br/>SCTLR_EL1 / CNTKCTL_EL1 / CPACR_EL1"]                                                                   
      O --> P["返回 _start"]                                                                                                                 
                                                                                                                                             
      P --> Q["清空 BSS<br/>init_kernel_bss()"]                                                                                              
      Q --> R["初始化早期栈<br/>init_cpu_stack_early()"]                                                                                     
      R --> S["保存 DTB<br/>rt_hw_fdt_install_early()"]                                                                                      
      S --> T["x19 = rtthread_startup"]                                                                                                      
      T --> U["init_mmu_early()"]                                                                                                            
      U --> V["建立早期页表<br/>rt_hw_mem_setup_early()"]                                                                                    
      V --> W["enable_mmu_early()"]                                                                                                          
      W --> X["设置 TTBR0_EL1 / TTBR1_EL1"]                                                                                                  
      X --> Y["初始化 TCR<br/>mmu_tcr_init()"]                                                                                               
      Y --> Z["打开 EL1 MMU / I-cache / D-cache<br/>SCTLR_EL1.M/C/I"]                                                                        
      Z --> AA["ret 到 kernel_start"]                                                                                                        
                                                                                                                                             
      AA --> AB["kernel_start<br/>br rtthread_startup"]                                                                                      
      AB --> AC["rtthread_startup()"]                                                                                                        
      AC --> AD["关闭本地中断<br/>rt_hw_local_irq_disable()"]                                                                                
      AD --> AE["板级初始化<br/>rt_hw_board_init()"]                                                                                         
      AE --> AF["初始化 timer / scheduler"]                                                                                                  
      AF --> AG["创建 init_thread<br/>rt_application_init()"]                                                                                
      AG --> AH["初始化 timer thread / idle thread / defunct thread"]                                                                        
      AH --> AI["启动调度器<br/>rt_system_scheduler_start()"]                                                                                
      AI --> AJ["RT-Thread 正式运行"]  
```