# EPI 2026 期中机 — STM32F407 FreeRTOS 项目

基于 STM32F407VET6 的嵌入式实时操作系统项目，使用 STM32CubeMX 生成，集成 FreeRTOS、USB CDC 虚拟串口等功能。

## 硬件平台

- **主控**: STM32F407VET6 (Cortex-M4F, 168MHz, 512KB Flash, 192KB SRAM)
- **封装**: LQFP100
- **外部晶振**: HSE 高速外部时钟

## 软件架构

| 组件 | 说明 |
|------|------|
| **HAL 库** | STM32F4xx HAL Driver |
| **CMSIS** | Cortex Microcontroller Software Interface Standard |
| **FreeRTOS** | 嵌入式实时操作系统 (CMSIS-RTOS V2 封装) |
| **USB Device** | USB CDC 虚拟串口通信 |
| **USART1** | 硬件串口 (PA9/PA10) |
| **GPIO** | 通用输入输出 |

## 项目结构

```
.
├── Core/                   # 用户应用代码
│   ├── Inc/                # 头文件
│   │   ├── FreeRTOSConfig.h
│   │   ├── gpio.h
│   │   ├── main.h
│   │   ├── stm32f4xx_hal_conf.h
│   │   ├── stm32f4xx_it.h
│   │   └── usart.h
│   └── Src/                # 源文件
│       ├── freertos.c
│       ├── gpio.c
│       ├── main.c
│       ├── stm32f4xx_hal_msp.c
│       ├── stm32f4xx_hal_timebase_tim.c
│       ├── stm32f4xx_it.c
│       ├── system_stm32f4xx.c
│       └── usart.c
├── Drivers/                # 硬件驱动
│   ├── CMSIS/
│   └── STM32F4xx_HAL_Driver/
├── Middlewares/            # 中间件
│   ├── ST/STM32_USB_Device_Library/
│   └── Third_Party/FreeRTOS/
├── USB_DEVICE/             # USB 设备应用层
│   ├── App/
│   └── Target/
├── MDK-ARM/                # Keil MDK 工程文件
│   ├── test.uvprojx        # 工程文件
│   ├── startup_stm32f407xx.s  # 启动文件
│   └── test/               # 编译输出目录
├── test.ioc                # STM32CubeMX 配置文件
└── .mxproject              # CubeMX 项目记录
```

## 时钟配置

- **HSE**: 外部高速晶振 → PLL
- **SYSCLK**: 168 MHz (PLLCLK)
- **HCLK**: 168 MHz (AHB)
- **APB1**: 42 MHz (HCLK/4)
- **APB2**: 84 MHz (HCLK/2)

## 开发环境

- **IDE**: Keil MDK-ARM 5
- **配置工具**: STM32CubeMX 6.x
- **编译器**: ARM Compiler 5 / ARM Compiler 6 (AC6)
- **调试器**: ST-Link / J-Link

## 快速开始

1. 使用 Keil MDK-ARM 打开 `MDK-ARM\test.uvprojx`
2. 编译工程 (`Project` → `Build Target` 或 F7)
3. 通过 ST-Link/J-Link 连接开发板
4. 下载并调试 (`Flash` → `Download` 或 F8)

## 许可证

本项目使用 STMicroelectronics 的 HAL/STM32CubeMX 生成代码，相关组件遵循各自的许可协议：

- STM32F4xx HAL Driver — 参见 `Drivers/STM32F4xx_HAL_Driver/LICENSE.txt`
- CMSIS — 参见 `Drivers/CMSIS/LICENSE.txt`
- FreeRTOS — 参见 `Middlewares/Third_Party/FreeRTOS/Source/LICENSE`
- STM32 USB Device Library — 参见 `Middlewares/ST/STM32_USB_Device_Library/LICENSE.txt`

用户编写的应用代码部分（`Core/`, `USB_DEVICE/` 中的用户区域）请自行选择合适的开源协议。
