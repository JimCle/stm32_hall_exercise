# 实现功能
通过串口发送字符，控制板载LED闪烁速度
# 实现思路
串口发送字符，回调函数判断字符，不同字符代表LED不同闪烁速度
# 核心函数
HAL_UART_Receive_IT()、HAL_UART_RxCpltCallback()
# 开发环境
	STM32CubeMX、VSCode、Keil 5、HAL库
# 硬件平台  
STM32F103RCT6、板载LED、USART1
# 接线图
<img width="1727" height="764" alt="联想截图_20261216134237" src="https://github.com/user-attachments/assets/576b7bf9-778e-4c7b-89f5-2ba3f4b6e651" />
