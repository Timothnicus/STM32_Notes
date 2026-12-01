RCC，Reset and Clock Control，即复位与时钟控制器，是内置在芯片中的一个外设，决定CPU与其他外设的时钟及何时复位。
![[dd9d46a1e7b023b51eb7729d9e2eddfd.png]]
其延申出三条总线，AHB、APB2和APB1。
AHB是Advanced High-performance Bus，高级高性能总线，连接==高速部件==，如内核、Flash接口、SRAM、DMA等。
APB2是Advanced Peripheral Bus 2，高级外设总线2，连接==**高速外设**==，如GPIO引脚、ADC模数转换、高级定时器TIM1等。
APB1是高级外设总线1，连接==低速外设==，如普通定时器TIM2~TIM7、**CAN**、USB等。


为了省电，绝大部分外设的时钟是关闭的，在使用前要先开启==对应总线、对应外设的时钟开关==。
RCC库函数中的这三个函数即用于分别开启挂在AHB、APB2或APB1总线上的外设时钟。![[Pasted image 20261030122655.png]]