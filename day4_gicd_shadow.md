ARM® Generic Interrupt Controller
Table 4-1 Distributor register map

gicd_typer 只读寄存器 写死96个中断和2个cpu
bit[10]  security_extn
bit[4:0] itlines_number
bit[7:5] cpu_number


GICD_ISENABLER
int set enable reg
读  每一个bit的1表示这个中断被使能
写  写1有效，表示使能这个中断

GICD_ICENABLER
int clear enable reg
读  每一个bit的1表示这个中断被使能
写  写1有效，表示禁用这个中断

GICD_ISPENDR
int set pending reg
对于sgi和ppi
        读  每一个bit的1对应中断在当前 CPU 上 pending
        写  写0无效，设置对应中断在当前 CPU 上 pending
对于spi      
        读  每一个bit的1表示这个中断pending在任意的cpu上，可能是1个或多个
        写  写0无效，设置对应 SPI pending
        

GICD_ICPENDR
int clear pending reg
对于 SGI和PPI:
        读  每一个 bit 的 1 表示这个中断在当前 CPU 上处于 pending
        写  写 0 无效，写 1 清除对应中断在当前 CPU 上的 pending

对于 SPI:
        读  每一个 bit 的 1 表示这个 SPI pending 在任意 CPU 上，可能是 1 个或多个
        写  写 0 无效，写 1 清除对应 SPI 的 pending



GICD_IPRIORITY
每个中断8bit 读写 优先级

GICD_ITARGETSR
int process target
每个中断8bit



GICD_ICFGR
每个中断2bit
不可读写sgi
大概率不可读写ppi 看具体实现
spi 可以变成 bit[1]=1表示边沿触发 0表示电平触发

GICD_SGIR 4字节
Software Generated Interrupt Register
产生sgi中断
bit[3:0]      SGIINTID  要发送的 SGI 号，范围 0..15
bit[15]       NSATT Non-secure attribute  0/1 表示目标 SGI 的安全属性
bit[23:16]    CPUTargetList 每一 bit 对应一个 CPU interface
bit[25:24]    TargetListFilter
    0b00  使用 CPUTargetList 指定目标 CPU
    0b01  发送给除当前 CPU 以外的所有 CPU
    0b10  只发送给当前 CPU

GICD_CPENDSGIR
SGI clear pending reg
每个 SGI 占 8 个 bit，对应 source CPU0..7
GICD_CPENDSGIR0 bit3 = 1 含义是：SGI 0 from source CPU3 pending


GICD_SPENDSGIR


ICPIDR2