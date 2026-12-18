# LCD_LVGL_FryPi

复刻 OV-Watch
Hello GitHub!

基于 **STM32F411RET6 + ST7789 240×280 + LVGL 8.2 + FreeRTOS** 的智能手表固件，
在上游 **OV-Watch**（No-Chicken，v2.4.4）基础上重做了 UI 与页面管理。

---

## 功能特性

| 模块 | 说明 |
| --- | --- |
| 表盘首页 | 数字时钟、日期 + 星期、今日步数、环境温湿度、心率、电量图标位 |
| 十二宫菜单 | 日历 / 计算器 / 秒表 / 卡包 / 运动 / 心率 / 血氧 / 环境 / 指南针 / 游戏 / 设置 / 关于 |
| 日历 | 月视图，按 RTC 当日日期高亮（日期时间修改在「设置」里） |
| 计算器 | 双栈（数字栈 + 符号栈）中缀表达式求值，支持小数与四则运算 |
| 秒表 | 在 1 ms 调度钩子里累加，显示 分:秒.10ms |
| 心率 / 血氧 | MAX30102 原始红光/红外数据 + `health_algorithm` 计算 HR 与 SpO₂ |
| 环境 | GY39：温度、湿度、光照、气压、海拔 |
| 指南针 | LSM303DLH 加速度 + 磁力计计算方位角，带指针图片旋转 |
| 游戏 | 2048、记忆方块（反弹球为占位） |
| 设置 | 常亮时间、熄屏时间、时间日期、抬腕亮屏开关、密码（占位） |
| 关于 | 型号、固件版本、MCU、OS、GUI、作者 |
| 低功耗 | 熄背光 → STOP 模式，按键 / 抬腕 / RTC 唤醒 |
| 开机画面 | 黑底显示 “Welcome!” 与 `OV-Watch V2.4.4` |

---

## 硬件平台

| 项目 | 说明 |
| --- | --- |
| 主控 | STM32F411RET6（LQFP64，512 KB Flash / 128 KB SRAM，Cortex-M4F） |
| 时钟 | HSI 16 MHz → PLL(M=8, N=100, P=2) = **100 MHz**，APB1 50 MHz / APB2 100 MHz |
| 显示 | ST7789 240×280 IPS，SPI1（仅 TX）+ DMA |
| 触摸 | CST816 电容触摸，软件 I2C |
| 传感器 | AHT20、MAX30102、GY39、LSM303DLH、MPU6050（DMP） |
| 存储 | W25Qxx SPI Flash，保存设置标志与步数 |
| 系统 | FreeRTOS（CMSIS-RTOS v2），tick 1000 Hz，heap_4，堆 0x4C00 字节 |
| 图形库 | LVGL 8.2.0，16 bit 色深，48 KB 内存池，刷新周期 10 ms |

### 引脚分配

| 功能 | 引脚 | 说明 |
| --- | --- | --- |
| LCD SPI1 SCK / MOSI | PB3 / PB5 | SPI1 单工 TX + DMA1 |
| LCD DC / RES | PC12 / PB4 | 命令数据切换、复位 |
| LCD CS | PD2 | 片选 |
| LCD 背光 | PA15（TIM2_CH1 PWM） | 亮度 5~100 级（低于 5 不生效，等于关背光） |
| 触摸 SCL / SDA | PB6 / PB7 | 独立软件 I2C |
| 触摸 RST / INT | PB8 / PB9 | 复位与中断 |
| 传感器 SCL / SDA | PA8 / PC9 | 公共软件 I2C（`SensorBus`，带互斥锁） |
| W25Q SCK / MISO / MOSI | PB10 / PC2 / PC3 | SPI2 |
| W25Q CS | PC0 | GPIO 片选 |
| 按键 | PA0 | EXTI0，上拉，低有效 |
| 调试串口 | PA9 / PA10 | USART1 115200，DMA 接收 25 B + IDLE 中断 |
| RTC | LSE 32.768 kHz | 日历 + 唤醒定时器 |

### 挂载在同一软件 I2C 上的器件

| 器件 | 地址 | 用途 |
| --- | --- | --- |
| AHT20 | 0x38 | 温度 / 湿度（驱动保留，初始化暂被注释，界面温湿度来自 GY39） |
| GY39 | 0x5B | 温度 / 湿度 / 光照 / 气压 / 海拔 |
| MAX30102 | 0x57 | 心率 / 血氧原始数据 |
| LSM303DLH | — | 加速度 + 磁力计（指南针，默认启用） |
| MPU6050 | 0xD0 | 计步（DMP）、抬腕检测 |

---

## 软件架构

### 任务划分

| 任务 | 优先级 / 栈 | 职责 |
| --- | --- | --- |
| `user_HardwareInitTask` | High / 1280 B | 一次性初始化：RTC 唤醒定时器、UART DMA、背光 PWM、按键、W25Q、触摸、LCD、LVGL、各传感器，完成后 `vTaskDelete(NULL)` |
| `user_LVGLTask` | Normal / 3072 B | `lv_task_handler()` 主循环，延时取返回值并限制在 1~30 ms；LVGL 空闲时间 < 1 s（用户有操作）时向 `IdleBreak` 队列投递复位消息 |
| `HealthDataUpdateTask` | Low1 / 1280 B | 在心率 / 血氧页面每 3 s 读取一次 MAX30102 |
| `MPUCheckTask` | Low1 / 768 B | 每 300 ms 判断抬腕 / 放腕；放腕且处于首页或菜单页时触发睡眠 |
| `SensorDataUpdateTask` | Low1 / 384 B | 500 ms 周期：首页刷步数与温湿度、环境页读 GY39、指南针页算方位角 |
| `KeyTask` | Low1 / 1280 B | 8 ms 扫描 PA0，短按 / 长按入 `Key` 队列 |
| `ScrRenewTask` | Low1 / 1280 B | 消费按键消息：短按 `Page_Back()`，长按 `Page_Back_Bottom()` |
| `IdleEnterTask` | Low1 / 384 B | 空闲消息 → 背光降到 5；唤醒消息 → 恢复用户亮度 |
| `StopEnterTask` | Low3 / 2048 B | 进入 / 退出 STOP 低功耗模式 |
| `IdleTimer` | 100 ms 周期 | 空闲计时：`ui_LTimeValue` 秒熄背光，`ui_TTimeValue` 秒进睡眠 |

### 消息队列

`Stop`、`HomeUpdata`、`DataSave`、`IdleBreak`、`Key`、`Idle`，均为 1~2 字节的消息体，
任务间只传事件标记，数据本身通过 `HWInterface` 共享。

### Tick 与时间

`vApplicationTickHook()`（1 ms）中：

- `lv_tick_inc(1)` 为 LVGL 提供时基
- 若秒表页面处于计时状态，累加 `10ms / sec / min`
- 每满 1 s 向 `IdleBreak` 队列投递一次消息，保证跑秒表时系统不会误休眠

### 页面管理（PageManager）

- 页面用 `Page_t { page_init, page_deinit, lv_obj_t **page_obj }` 描述，页面栈深度 `MAX_DEPTH = 6`
- `Page_Load()`：先 `deinit` 当前页，压栈，`init` 新页，`lv_scr_load_anim(..., MOVE_RIGHT, 100ms, 0, true)` 自动释放旧屏
- `Page_Back()`：弹栈并切回，栈空时回到「首页 + 菜单」两层
- `Page_Back_Bottom()`：一路弹到栈底
- 触屏右滑手势同样触发返回

### 硬件抽象层（HWDataAccess）

`User/Func/Inc/HWDataAccess.h` 用 `HW_USE_HARDWARE` / `HW_USE_RTC` / `HW_USE_LCD` / `HW_USE_AHT20` /
`HW_USE_MAX30102` / `HW_USE_IMU` / `HW_USE_GY39` / `HW_USE_Ecompass` 一组宏控制模块开关，
上层只依赖 `HWInterface`（函数指针 + 数据结构）。关闭 `HW_USE_HARDWARE` 即可把 UI 层搬到 PC 仿真。

指南针可选 `HW_USE_BNO055`（0，默认关闭）或 `HW_USE_LSM303DLH`（1，默认启用）。

### 低功耗流程

```
IdleTimer(100ms) ──► 10 s 无操作 ──► 关背光（亮度 5）
                  └─► 15 s 无操作 ──► Stop 队列 ──► StopEnterTask
StopEnterTask：
  关 UART → 关 LCD 与背光 → CST816 休眠 → 停 IdleTimer
  vTaskSuspendAll() → 关 SysTick → HAL_PWR_EnterSTOPMode(MAINREGULATOR_ON, WFI)
唤醒：
  恢复 SysTick → SystemClock_Config() → xTaskResumeAll()
  → 判断唤醒源（PA0 按键 / 抬腕 / RTC 定时唤醒）
  → 未满足亮屏条件则继续睡；满足则重建 UART、LCD、触摸并刷新首页
```

> RTC 唤醒定时器配置为 `2000 @ RTCCLK/16`（约 1 s 间隔），用于睡眠期间周期性复查抬腕状态。

### 设置与存储

| 项 | 默认值 | 说明 |
| --- | --- | --- |
| 常亮时间 `ui_LTimeValue` | 10 s | 超时仅熄背光 |
| 熄屏时间 `ui_TTimeValue` | 15 s | 超时进入 STOP |
| 抬腕亮屏 | 开 | 写 MPU 使能，MPUCheckTask 持续采样 |
| 背光亮度 `ui_LightSliderValue` | 50 | 0~100 |

W25Q 中预留了魔法字、抬腕开关、日期与当日步数的地址（`data_save.h`），
但读取 / 保存逻辑目前大部分被注释，属于待接入状态。

---

## 目录结构

```
LCD_LVGL/
├── BSP/
│   ├── LCD/            ST7789 驱动（lcd.c / lcd_init.c / 字库与图片）
│   ├── TOUCH/          CST816 触摸
│   ├── KEY/            PA0 按键状态机（短按 / 长按）
│   ├── IIC/            软件 I2C 总线（iic_hal / my_iic_hal）
│   ├── AHT20/ GY39/ MAX30102/ LSM303DLH/ GY-BNO055/ MPU6050/(含 eMPL DMP)
│   ├── EM7028/         另一款心率传感器驱动（未加入工程）
│   ├── W25QXX/         SPI Flash 与参数存储
│   └── Algorithm/      计步（step_conter）、抬腕（wrist_detect）、PPG 算法
├── HealthSensor/       健康数据封装与 HR/SpO₂ 算法
├── User/
│   ├── Func/           HWDataAccess（硬件抽象）、PageManager（页面栈）、StrCalculate（表达式求值）
│   ├── GUI/            ui.c / ui_helpers / Fonts（Cuyuan 18~80、iconfont）/ IMGs / screens（各页面）
│   ├── Tasks/          任务与消息队列实现
│   ├── TaskOut/        早期按传感器拆分的数据任务（当前未启用）
│   └── version.h       固件版本与作者信息
├── Core/               CubeMX 生成的 HAL / FreeRTOS 初始化
├── SYSTEM/             delay、sys 等基础支持
├── Middlewares/
│   ├── LVGL/           LVGL 8.2 源码、lv_conf.h、porting（显示 / 触摸）
│   └── Third_Party/FreeRTOS/
├── MDK-ARM/            Keil 工程（LCD_LVGL.uvprojx）
├── SquareLine/         SquareLine Studio 工程（LCD_LVGL_FryPi.spj）
└── LCD_LVGL.ioc        CubeMX 工程
```

---

## 编译与烧录

主工程使用 **Keil MDK-ARM V5.32**：

1. 打开 `MDK-ARM/LCD_LVGL.uvprojx`，选择目标 `LCD_LVGL`
2. Build（F7），通过 ST-Link 下载（F8）

CubeMX 工程为 `LCD_LVGL.ioc`，修改外设后重新生成代码时注意：`Core/` 之外的
`User/`、`BSP/` 为手写代码，不受重新生成影响；但 `Core/` 内 `USER CODE` 段以外的手改会被覆盖。

LVGL 配置在 `Middlewares/LVGL/lv_conf.h`，几个关键项：

| 配置 | 值 |
| --- | --- |
| `LV_COLOR_DEPTH` | 16（必须与 SquareLine 工程一致，否则 `ui.c` 直接 `#error`） |
| `LV_MEM_SIZE` | 48 KB |
| `LV_DISP_DEF_REFR_PERIOD` | 10 ms |
| `LV_TICK_CUSTOM` | 0（由 `vApplicationTickHook` 调 `lv_tick_inc`） |
| 显示缓冲 | 双缓冲，各 `LCD_W * LCD_H / 10`（约 13.4 KB） |

### UI 代码来源

`screens/Src/ui_*.c` 由 **SquareLine Studio** 导出（工程 `SquareLine/LCD_LVGL_FryPi.spj`），
页面事件回调（`ui_event_*`）和业务逻辑也写在这些文件里。**重新导出会覆盖这些手改内容，改动前请先备份。**

---

## 当前进度 / 待完善

- 电量：`ui_BatNumLabel` 的刷新代码被注释，`HWInterface.Power` 尚未接入，首页电量图标为静态
- 密码设置页、卡包（NFC）页、反弹球游戏目前只有 UI 占位
- 「运动」菜单项点击弹出 “开发中” 消息框
- `DataSave` 队列与 W25Q 参数读写尚未打通，设置项掉电后不保持
- `User/TaskOut` 下的 AHT20 / MPU6050 / MAX30102 / GY39 独立任务已被 `user_TasksInit` 中的集中任务取代
- AHT20 初始化被注释，界面温湿度取自 GY39
- 「关于」页的“主控芯片”文字仍是上游的 `STM32F411CEU6`，与实际使用的 STM32F411RET6 不一致

---

## 版本与致谢

| 项 | 值 |
| --- | --- |
| 固件版本 | 2.4.4（`User/version.h`） |
| 上游项目 | OV-Watch — https://github.com/No-Chicken/OV-Watch |
| 硬件 | Kingham |
| 软件 | agiao |
| 界面 | Kingham（协作：agiao / remaker） |

> 本项目是在 OV-Watch 开源工程上的二次开发与 UI 重构，硬件设计、外设驱动与整体框架来自上游，
> 页面管理、菜单结构、若干页面（2048、记忆方块、卡包、设置子页等）为后续新增。
