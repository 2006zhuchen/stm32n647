# STM32CubeIDE / CubeMX / HAL 入门使用文档

适用项目：智能避障腰带 STM32N647 固件工程  
当前工程路径：`D:\Project\stm32n647\firmware`

这份文档的目的不是让你一次性背完所有函数，而是让你知道：

- 哪些代码是 CubeMX 自动生成的。
- 哪些函数是 ST 官方 HAL 库提供的。
- 哪些位置是你自己应该写代码的地方。
- 为什么每一步要这样做。
- 后面做 LED、马达、ToF、摄像头、AI 时应该按什么思路扩展。

---

## 1. 当前项目在做什么

智能避障腰带的长期路线是：

1. UART/LED：先建立调试通道和程序心跳。
2. 马达：验证触觉反馈输出。
3. ToF：建立安全兜底距离检测。
4. 摄像头：采集图像，为 AI 输入做准备。
5. AI：作为语义增强，识别人、车、自行车等。
6. 融合：ToF 决定安全底线，AI 增强语义判断。

当前阶段处在第 1 阶段：UART/LED。

这一阶段的核心目标是：

- MCU 能通过串口把运行状态发到电脑。
- MCU 能通过 LED 闪烁证明主循环还在跑。
- 后面每接一个新模块，都可以用 UART 和 LED 判断程序状态。

这一步不是“多余测试”，而是后续开发的共同地基。

---

## 2. 你当前工程的结构

当前正式工程大致是：

```text
D:\Project\stm32n647
├─ firmware
│  ├─ firmware.ioc
│  ├─ FSBL
│  ├─ AppliSecure
│  ├─ AppliNonSecure
│  ├─ Drivers
│  └─ Secure_nsclib
├─ models
├─ 引脚图
└─ docs
```

其中最重要的是：

```text
firmware.ioc
```

这是 CubeMX 配置文件。你在 CubeMX 里面点选 UART、GPIO、I2C、TIM、摄像头、AI 等配置，最终都会记录在这个文件里。

```text
AppliNonSecure
```

这是你后续主要写应用逻辑的地方，比如：

- 串口打印。
- LED 闪烁。
- 马达控制。
- ToF 距离读取。
- 摄像头状态。
- AI 推理结果处理。

```text
AppliSecure
```

这是安全启动和 TrustZone/RIF/SAU 配置相关的工程。STM32N6 比普通 STM32 复杂，因为它区分 Secure 和 NonSecure。大多数应用逻辑不应该写在这里。

```text
FSBL
```

First Stage Boot Loader，第一阶段启动程序。它负责更底层的启动流程。当前阶段不要随便改它。

---

## 3. STM32N6 的启动逻辑

普通 STM32 常见流程是：

```text
上电 -> main()
```

但你现在用的是 STM32N647，带 TrustZone 和更复杂的启动结构，当前工程大致是：

```text
上电
  -> FSBL
  -> AppliSecure
  -> 配置安全/非安全资源
  -> 跳转到 AppliNonSecure
  -> 你的应用代码运行
```

所以你调试和下载时不能只盯着 `AppliNonSecure`。

当前推荐的调试方式是：

```text
从 firmware_AppliSecure 启动 Debug
```

原因是：`firmware_AppliSecure` 的调试配置会负责带起 Secure 到 NonSecure 的跳转流程。直接启动 `firmware_AppliNonSecure` 容易绕过必要的安全初始化，导致 HardFault 或奇怪的问题。

你可以这样理解：

```text
AppliSecure 是门卫和启动管理员
AppliNonSecure 是真正干活的应用程序
```

你平时写代码主要写在 `AppliNonSecure`，但运行时要让 `AppliSecure` 先把路铺好。

---

## 4. CubeMX、CubeIDE、HAL 分别是什么

### 4.1 CubeMX

CubeMX 是“图形化配置工具”。

你在 CubeMX 里做的事情包括：

- 选择芯片。
- 配置引脚功能。
- 配置 UART、GPIO、I2C、SPI、TIM 等外设。
- 配置时钟。
- 配置中间件和软件包，比如 X-CUBE-AI。
- 生成初始化代码。

它的核心文件是：

```text
firmware.ioc
```

你在 `.ioc` 里配置好之后，点击：

```text
GENERATE CODE
```

CubeMX 就会根据配置生成 C 代码。

### 4.2 CubeIDE

CubeIDE 是“写代码、编译、下载、调试”的工具。

你在 CubeIDE 里做的事情包括：

- 打开工程。
- 写 C 代码。
- Build 编译。
- Debug 下载和单步调试。
- 看 Console 输出。
- 看变量、寄存器、调用栈。

### 4.3 HAL

HAL 是 ST 提供的外设驱动库。

HAL 的全称是 Hardware Abstraction Layer，硬件抽象层。

你可以理解成：

```text
HAL = ST 写好的外设函数库
```

比如你不需要自己手写寄存器去配置 UART 发送数据，而是可以调用：

```c
HAL_UART_Transmit();
```

不需要自己手写寄存器翻转 GPIO，而是可以调用：

```c
HAL_GPIO_TogglePin();
```

HAL 牺牲了一点极限性能，但大幅降低了入门难度，非常适合当前阶段。

---

## 5. 代码里哪些地方能改，哪些地方不要改

CubeMX 生成的文件里，经常会看到这种注释：

```c
/* USER CODE BEGIN 3 */

/* USER CODE END 3 */
```

这是非常重要的规则：

```text
你自己的代码，尽量只写在 USER CODE BEGIN 和 USER CODE END 中间。
```

原因是：CubeMX 重新 Generate Code 时，会重新生成很多代码。如果你把代码写在非 USER CODE 区域，可能会被覆盖。

例如，这是推荐写法：

```c
/* USER CODE BEGIN 3 */
HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_10);
HAL_Delay(1000);
/* USER CODE END 3 */
```

这是不推荐的写法：

```c
while (1)
{
  HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_10);
  HAL_Delay(1000);
}
```

不是说这样语法错误，而是如果这段不在 USER CODE 区域内，后面重新生成代码可能被改掉。

---

## 6. main.c 的基本结构

你当前主要写的文件是：

```text
D:\Project\stm32n647\firmware\AppliNonSecure\Core\Src\main.c
```

它大致长这样：

```c
int main(void)
{
  /* USER CODE BEGIN 1 */

  /* USER CODE END 1 */

  HAL_Init();

  /* USER CODE BEGIN Init */

  /* USER CODE END Init */

  /* USER CODE BEGIN SysInit */

  /* USER CODE END SysInit */

  MX_GPIO_Init();
  MX_USART3_UART_Init();

  /* USER CODE BEGIN 2 */

  /* USER CODE END 2 */

  while (1)
  {
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */

    /* USER CODE END 3 */
  }
}
```

这里面分成几个阶段。

### 6.1 `HAL_Init()`

作用：

- 初始化 HAL 库。
- 初始化 SysTick。
- 准备 HAL_Delay 等基础功能。

你一般不改它。

### 6.2 `MX_GPIO_Init()`

作用：

- 根据 CubeMX 中的 GPIO 配置初始化引脚。
- 比如把 PG10 配成输出，用来控制 LED0。

它通常在：

```text
Core\Src\gpio.c
```

### 6.3 `MX_USART3_UART_Init()`

作用：

- 根据 CubeMX 中的 USART3 配置初始化串口。
- 包括波特率、数据位、停止位、校验位等。

它通常在：

```text
Core\Src\usart.c
```

### 6.4 `USER CODE BEGIN 2`

适合放只执行一次的用户代码。

例如：

- 打印启动信息。
- 初始化你自己的变量。
- 启动定时器 PWM。

示例：

```c
/* USER CODE BEGIN 2 */
const char boot_msg[] = "boot once\r\n";
HAL_UART_Transmit(&huart3, (uint8_t *)boot_msg, strlen(boot_msg), HAL_MAX_DELAY);
/* USER CODE END 2 */
```

### 6.5 `USER CODE BEGIN 3`

适合放循环执行的用户代码。

例如：

- 每秒打印一次。
- LED 闪烁。
- 周期读取 ToF。
- 周期更新马达状态。

示例：

```c
/* USER CODE BEGIN 3 */
const char msg[] = "smart belt boot ok\r\n";
HAL_UART_Transmit(&huart3, (uint8_t *)msg, strlen(msg), HAL_MAX_DELAY);
HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_10);
HAL_Delay(1000);
/* USER CODE END 3 */
```

---

## 7. 当前 UART 配置说明

你当前使用的是：

```text
USART3
PE1 = USART3_TX
PD9 = USART3_RX
115200 8N1
```

其中：

```text
TX = Transmit，发送
RX = Receive，接收
```

MCU 的 TX 要接 USB-TTL 的 RX。

MCU 的 RX 要接 USB-TTL 的 TX。

GND 要共地。

推荐接线：

```text
USB-TTL GND -> 开发板 GND
USB-TTL RX  -> MCU USART3_TX，也就是 PE1
USB-TTL TX  -> MCU USART3_RX，也就是 PD9
USB-TTL VCC -> 暂时不要接，除非你明确知道供电方案
```

### 7.1 为什么是 115200 8N1

```text
115200 = 波特率
```

表示每秒传输大约 115200 个符号，是嵌入式调试最常见的串口速度之一。

```text
8 = 8 个数据位
```

每次发送 8 bit 数据，也就是 1 byte。

```text
N = No parity，无校验
```

不额外发送奇偶校验位。

```text
1 = 1 个停止位
```

每个字节后面用 1 个停止位表示结束。

所以 `115200 8N1` 的意思是：

```text
波特率 115200
8 位数据
无校验
1 位停止位
```

串口助手也必须设置成完全一样，否则可能看不到文字，或者看到乱码。

---

## 8. UART 常用函数

### 8.1 `HAL_UART_Transmit`

函数用途：串口发送数据。

常用写法：

```c
const char msg[] = "hello\r\n";
HAL_UART_Transmit(&huart3, (uint8_t *)msg, strlen(msg), HAL_MAX_DELAY);
```

参数解释：

```c
&huart3
```

表示使用 USART3。

`huart3` 是 CubeMX 生成的 UART 句柄变量，通常定义在 `usart.c` 中，声明在 `usart.h` 中。

```c
(uint8_t *)msg
```

表示要发送的数据地址。

`HAL_UART_Transmit` 要求数据类型是 `uint8_t *`，所以字符串需要强制转换一下。

```c
strlen(msg)
```

表示发送多少个字节。

这需要包含头文件：

```c
#include <string.h>
```

```c
HAL_MAX_DELAY
```

表示一直等待，直到发送完成。

当前阶段可以这样用。后面复杂起来之后，可以改成带超时时间，例如：

```c
HAL_UART_Transmit(&huart3, (uint8_t *)msg, strlen(msg), 100);
```

表示最多等 100 ms。

### 8.2 常见错误：函数名写错

错误例子：

```c
HALHAL_UART_Transmit(...);
```

这是拼写错误，正确是：

```c
HAL_UART_Transmit(...);
```

C 语言不会自动猜测你想写什么，函数名必须完全一致。

### 8.3 常见错误：忘记包含 `string.h`

如果你用了：

```c
strlen(msg)
```

就需要：

```c
#include <string.h>
```

推荐放在 `main.c` 顶部的 include 区域，例如：

```c
#include "main.h"
#include "usart.h"
#include "gpio.h"

/* USER CODE BEGIN Includes */
#include <string.h>
/* USER CODE END Includes */
```

注意：最好放在 USER CODE Includes 区域里。

### 8.4 `HAL_UART_Receive`

函数用途：串口接收数据。

后面如果你想从电脑发送命令给板子，例如：

```text
motor on
motor off
```

就会用到接收函数。

简单阻塞接收示例：

```c
uint8_t ch;
HAL_UART_Receive(&huart3, &ch, 1, HAL_MAX_DELAY);
```

意思是：

- 从 USART3 接收 1 个字节。
- 接收到的数据放进 `ch`。
- 一直等到收到为止。

当前阶段先不用急着做接收。先把发送和 LED 心跳做稳。

---

## 9. GPIO 常用函数

GPIO 是 General Purpose Input/Output，通用输入输出。

它可以用来：

- 控制 LED。
- 读取按键。
- 控制马达驱动的开关脚。
- 控制芯片片选。
- 读取简单数字信号。

当前引脚表中，ATK-DNN647 板上可用 LED：

```text
PG10 = LED0
PE10 = LED1
```

推荐先用：

```text
PG10 / LED0
```

---

### 9.1 `HAL_GPIO_TogglePin`

函数用途：翻转引脚状态。

示例：

```c
HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_10);
```

意思是：

```text
把 PG10 当前状态翻转
如果原来是高电平，就变低电平
如果原来是低电平，就变高电平
```

如果 PG10 接 LED，就会看到 LED 状态变化。

常用于 LED 闪烁：

```c
HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_10);
HAL_Delay(1000);
```

---

### 9.2 `HAL_GPIO_WritePin`

函数用途：明确写高电平或低电平。

函数原型可以理解成：

```c
HAL_GPIO_WritePin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin, GPIO_PinState PinState);
```

它有三个参数：

```text
第 1 个参数：GPIOx
表示哪一组 GPIO 端口，例如 GPIOA、GPIOB、GPIOC、GPIOD、GPIOE、GPIOF、GPIOG。

第 2 个参数：GPIO_Pin
表示这一组 GPIO 里的哪一个引脚，例如 GPIO_PIN_0、GPIO_PIN_1、GPIO_PIN_10。

第 3 个参数：PinState
表示你要输出高电平还是低电平。
GPIO_PIN_SET   = 输出高电平
GPIO_PIN_RESET = 输出低电平
```

所以如果你要控制 `PG10`，要先把它拆开看：

```text
PG10 = GPIOG + GPIO_PIN_10
```

其中：

```text
P      表示 Port，也就是 GPIO 端口
G      表示第 G 组 GPIO，也就是 GPIOG
10     表示这一组里的第 10 号引脚，也就是 GPIO_PIN_10
```

所以 `PG10` 输出高电平的写法是：

```c
HAL_GPIO_WritePin(GPIOG, GPIO_PIN_10, GPIO_PIN_SET);
```

`PG10` 输出低电平的写法是：

```c
HAL_GPIO_WritePin(GPIOG, GPIO_PIN_10, GPIO_PIN_RESET);
```

如果你在 CubeMX 里给 `PG10` 设置了 `User Label`：

```text
LED0
```

那么 CubeMX 通常会在 `main.h` 里自动生成：

```c
#define LED0_Pin GPIO_PIN_10
#define LED0_GPIO_Port GPIOG
```

这样你也可以写成：

```c
HAL_GPIO_WritePin(LED0_GPIO_Port, LED0_Pin, GPIO_PIN_SET);
```

或者：

```c
HAL_GPIO_WritePin(LED0_GPIO_Port, LED0_Pin, GPIO_PIN_RESET);
```

这两种写法本质一样：

```c
HAL_GPIO_WritePin(GPIOG, GPIO_PIN_10, GPIO_PIN_SET);
HAL_GPIO_WritePin(LED0_GPIO_Port, LED0_Pin, GPIO_PIN_SET);
```

第一种写法更直接，能清楚看到它控制的是 `PG10`。

第二种写法更适合长期项目，因为 `LED0` 这个名字表达的是“用途”。以后如果 LED0 换到别的引脚，你只需要在 CubeMX 里改配置，业务代码看起来仍然是控制 `LED0`。

输出高电平：

```c
HAL_GPIO_WritePin(GPIOG, GPIO_PIN_10, GPIO_PIN_SET);
```

输出低电平：

```c
HAL_GPIO_WritePin(GPIOG, GPIO_PIN_10, GPIO_PIN_RESET);
```

注意：LED 不一定是高电平亮。

两种常见硬件连接：

```text
高电平点亮：GPIO = 1，LED 亮
低电平点亮：GPIO = 0，LED 亮
```

所以如果你写 `GPIO_PIN_SET` 发现 LED 灭，写 `GPIO_PIN_RESET` 反而亮，这不是代码错，而是硬件连接方式不同。

---

### 9.3 `HAL_GPIO_ReadPin`

函数用途：读取输入引脚状态。

以后按键会用。

示例：

```c
GPIO_PinState key_state;
key_state = HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_6);
```

返回值可能是：

```c
GPIO_PIN_SET
GPIO_PIN_RESET
```

例如：

```c
if (HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_6) == GPIO_PIN_RESET)
{
  const char msg[] = "key pressed\r\n";
  HAL_UART_Transmit(&huart3, (uint8_t *)msg, strlen(msg), HAL_MAX_DELAY);
}
```

具体按下是 SET 还是 RESET，要看按键电路是上拉还是下拉。

---

## 10. Delay 和时间

### 10.1 `HAL_Delay`

函数用途：延时。

单位是毫秒。

```c
HAL_Delay(1000);
```

表示延时 1 秒。

```c
HAL_Delay(10);
```

表示延时 10 ms。

### 10.2 `HAL_Delay` 的优点

简单，非常适合刚开始测试。

比如：

```c
while (1)
{
  HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_10);
  HAL_Delay(1000);
}
```

很容易看懂：每秒闪一次。

### 10.3 `HAL_Delay` 的缺点

它是阻塞式延时。

意思是程序执行到这里时，会停住等待。

例如：

```c
HAL_Delay(1000);
```

这 1 秒里，主循环不会继续往下跑。

当前阶段没问题。后面如果要同时处理：

- ToF 距离读取。
- 马达节奏。
- 串口命令。
- 摄像头状态。
- AI 推理。

就需要更高级的非阻塞写法。

但现在不要急。先掌握最简单的写法。

---

## 11. Error_Handler 是什么

你会在 `main.c` 里看到：

```c
void Error_Handler(void)
{
  __disable_irq();
  while (1)
  {
  }
}
```

它的作用是：

```text
当 HAL 初始化或外设配置出错时，程序会进入这里卡住。
```

例如：

```c
if (HAL_UART_Init(&huart3) != HAL_OK)
{
  Error_Handler();
}
```

如果 UART 初始化失败，就会进 `Error_Handler()`。

对于初学阶段，如果程序突然不打印、不闪灯，可以在 `Error_Handler()` 里加一个特殊 LED 快闪，帮助判断是不是初始化失败。

例如后面可以这样做：

```c
void Error_Handler(void)
{
  __disable_irq();
  while (1)
  {
    HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_10);
    HAL_Delay(100);
  }
}
```

但注意：这个要等 GPIO 已经初始化之后才可靠。当前先不用改。

---

## 12. CubeMX 配置一个 GPIO 输出的流程

以 `PG10 / LED0` 为例。

目标：

```text
让 PG10 作为 LED 输出脚
```

步骤：

1. 打开 `firmware.ioc`。
2. 在芯片图上找到 `PG10`，或者用搜索找。
3. 点击 `PG10`。
4. 选择：

```text
GPIO_Output
```

5. 在 GPIO 参数里设置：

```text
GPIO output level: Low
GPIO mode: Output Push Pull
GPIO Pull-up/Pull-down: No pull-up and no pull-down
Maximum output speed: Low
User Label: LED0
```

6. 点击：

```text
GENERATE CODE
```

7. 回到 CubeIDE，Build。

CubeMX 会自动在 `gpio.c` 中生成类似初始化代码。

你不用背这段代码，但要知道它的作用是配置 GPIO 模式。

---

## 13. CubeMX 配置 UART 的流程

当前你已经配置过 USART3。

目标：

```text
让 MCU 通过 PE1/PD9 与 USB-TTL 通信
```

常见参数：

```text
Mode: Asynchronous
Baud Rate: 115200
Word Length: 8 Bits
Parity: None
Stop Bits: 1
Hardware Flow Control: None
```

解释：

```text
Asynchronous
```

异步串口。普通 USB-TTL 使用这种模式。

```text
Baud Rate 115200
```

串口速度。

```text
Word Length 8 Bits
```

每个数据字节 8 位。

```text
Parity None
```

不使用奇偶校验。

```text
Stop Bits 1
```

1 个停止位。

```text
Hardware Flow Control None
```

不使用硬件流控。不需要 RTS/CTS，只用 TX/RX/GND。

---

## 14. Build、Debug、Run 的区别

### 14.1 Build

Build 是编译。

它只检查代码能不能变成机器能执行的程序。

它不会自动让板子运行。

你可以理解成：

```text
Build = 做饭
```

饭做好了，但还没端到桌上。

### 14.2 Debug

Debug 是下载并调试。

它会把程序下载到板子上，并且让你能：

- 打断点。
- 单步运行。
- 看变量。
- 看调用栈。
- 看寄存器。

当前 STM32N6 项目推荐从：

```text
firmware_AppliSecure
```

启动 Debug。

### 14.3 Resume

Debug 进入后，程序经常会停在 `main()` 或某个断点。

这时需要点击绿色继续按钮，或者按：

```text
F8
```

这叫 Resume，意思是继续运行。

如果你不点 Resume，程序就停在那里，串口不会继续打印，LED 也不会闪。

---

## 15. 当前推荐的编译顺序

当前建议顺序：

```text
1. firmware_FSBL
2. firmware_AppliSecure
3. firmware_AppliNonSecure
```

原因：

- FSBL 是最早启动层。
- AppliSecure 负责安全配置和跳转。
- AppliNonSecure 是应用逻辑。

实际调试时，重点从：

```text
firmware_AppliSecure
```

启动。

不要随手直接 Debug `firmware_AppliNonSecure`，因为那可能绕过 Secure 初始化。

---

## 16. 加一个新外设时的通用流程

以后你加 LED、马达、ToF、摄像头，都可以按这个流程：

```text
1. 先明确这个外设在整个项目里的目的
2. 查清楚硬件连接到了哪个 MCU 引脚
3. 在 CubeMX 里配置对应外设或 GPIO
4. Generate Code
5. 在 USER CODE 区域写最小测试代码
6. Build
7. Debug/Run
8. 用 UART 输出状态
9. 确认现象正确后，再进入下一步
```

不要一口气把很多模块都加进去。

正确节奏是：

```text
一次只验证一个最小功能
```

这样出错时容易定位。

---

## 17. LED 心跳标准代码

前提：

- CubeMX 已经把 `PG10` 配成 `GPIO_Output`。
- `main.c` 已经包含：

```c
#include <string.h>
```

代码放在 `while (1)` 的 USER CODE BEGIN 3 里：

```c
/* USER CODE BEGIN 3 */
const char msg[] = "smart belt boot ok\r\n";
HAL_UART_Transmit(&huart3, (uint8_t *)msg, strlen(msg), HAL_MAX_DELAY);

HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_10);

HAL_Delay(1000);
/* USER CODE END 3 */
```

预期现象：

```text
串口助手每秒看到 smart belt boot ok
LED0 每秒闪烁一次
```

如果串口有输出但 LED 不闪，说明程序在跑，重点检查：

- PG10 是否真的配置成 GPIO_Output。
- 板子 LED0 是否确实接 PG10。
- LED 是不是低电平点亮。

如果 LED 闪但串口没输出，说明程序在跑，重点检查：

- COM 口是否选对。
- 波特率是否 115200。
- USB-TTL RX/TX 是否接反。
- 串口助手是否已经打开串口。

如果两者都没有，重点检查：

- 是否真正 Resume 运行。
- 是否 Debug 了正确工程。
- 是否卡在 HardFault。
- 是否代码没有 Build/下载到板子。

---

## 18. 串口助手常见问题

### 18.1 COM 口为什么会变

USB-TTL 插在不同 USB 口、扩展坞、或者重新插拔，Windows 可能重新分配 COM 号。

例如：

```text
COM10
COM13
```

这不影响 MCU 代码。

MCU 只知道自己在用 USART3，不知道电脑上叫 COM 几。

电脑端 COM 口变化，只需要在串口助手里重新选择正确 COM 号。

### 18.2 串口助手没输出怎么办

按顺序检查：

```text
1. 串口助手 COM 口是否选对
2. 波特率是否 115200
3. 数据位是否 8
4. 停止位是否 1
5. 校验位是否 None/无
6. 接收模式是否文本模式
7. USB-TTL GND 是否接板子 GND
8. USB-TTL RX 是否接 MCU TX
9. USB-TTL TX 是否接 MCU RX
10. 程序是否已经 Resume
```

---

## 19. 后续马达阶段会用到什么

马达可能有两种控制方式。

### 19.1 GPIO 开关控制

如果马达驱动板只需要一个开关信号，就可以用 GPIO：

```c
HAL_GPIO_WritePin(GPIOx, GPIO_PIN_y, GPIO_PIN_SET);
```

表示开。

```c
HAL_GPIO_WritePin(GPIOx, GPIO_PIN_y, GPIO_PIN_RESET);
```

表示关。

优点：简单。

缺点：不能精细调强度。

### 19.2 PWM 控制

如果要控制振动强度，通常用 PWM。

以后可能会用：

```c
HAL_TIM_PWM_Start(&htimx, TIM_CHANNEL_1);
```

PWM 可以理解成高速开关：

```text
开一会儿，关一会儿，反复很快
```

占空比越高，平均输出越强。

当前阶段先不用急着学 PWM，等马达接线和驱动方式明确后再学。

---

## 20. 后续 ToF 阶段会用到什么

ToF 传感器常见接口是 I2C。

I2C 常用两根线：

```text
SCL = 时钟线
SDA = 数据线
```

HAL 中可能用到：

```c
HAL_I2C_Master_Transmit();
HAL_I2C_Master_Receive();
HAL_I2C_Mem_Read();
HAL_I2C_Mem_Write();
```

但很多 ToF 模块会有官方驱动库。到那一步时，不一定直接手写这些底层函数，而是先看模块型号和官方例程。

项目原则是：

```text
ToF 是安全兜底
AI 是语义增强
```

所以 ToF 阶段会比 AI 更早进入固件。

---

## 21. 后续 AI 阶段会用到什么

AI 阶段不会一上来就写复杂逻辑。

正确顺序是：

```text
1. 摄像头能初始化
2. 能拿到一帧图像
3. 能把图像缩放/转换成模型输入
4. 能调用模型推理
5. 能通过 UART 打印结果
6. 再和 ToF/马达融合
```

X-CUBE-AI / ST Edge AI 生成的代码通常会包含：

- 网络初始化函数。
- 输入输出 buffer。
- 推理运行函数。

但这些先不碰。当前 UART/LED、马达、ToF 没稳之前，AI 只是已经验证过的后续模块。

---

## 22. 常见编译错误怎么看

### 22.1 implicit declaration of function

错误例子：

```text
implicit declaration of function 'HALHAL_UART_Transmit'
```

常见原因：

- 函数名拼错。
- 没有包含对应头文件。

解决思路：

```text
1. 先检查函数名是否拼错
2. 再检查 include 是否缺失
```

### 22.2 undefined reference

意思是：

```text
编译时知道这个函数名字，但链接时找不到函数实现
```

常见原因：

- 对应 `.c` 文件没有加入工程。
- 外设没有在 CubeMX 中启用。
- 函数名声明和定义不一致。

### 22.3 expected ';'

意思是：

```text
缺少分号
```

C 语言大多数语句结尾都需要：

```c
;
```

### 22.4 undeclared identifier

意思是：

```text
这个变量/宏没有定义
```

例如：

```c
HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_10);
```

如果 `GPIOG` 或 `GPIO_PIN_10` 不认识，通常是头文件或工程配置有问题。

---

## 23. 常见运行问题怎么看

### 23.1 程序停在断点

Debug 启动后，如果停在 `main()`，这是正常的。

你需要点击：

```text
Resume
```

或者按：

```text
F8
```

### 23.2 程序进 HardFault

HardFault 是 Cortex-M 内核的严重异常。

常见原因：

- 访问了不允许访问的地址。
- 函数指针跳错。
- 栈错误。
- Secure/NonSecure 权限配置错误。
- 外设权限没有开放。

你之前遇到过的 HardFault，本质和 STM32N6 的 SAU/RIF 安全配置有关，不是简单 C 语法问题。

### 23.3 Build 成功但板子没反应

Build 成功只代表代码能编译，不代表已经运行。

需要确认：

```text
1. 是否 Debug/下载到了板子
2. 是否点了 Resume
3. 是否选对 Debug 配置
4. 是否串口助手打开了正确 COM
5. 是否硬件接线正确
```

---

## 24. 你当前最该熟悉的函数清单

当前阶段只需要重点掌握这些：

```c
HAL_Init();
MX_GPIO_Init();
MX_USART3_UART_Init();
HAL_UART_Transmit();
HAL_Delay();
HAL_GPIO_TogglePin();
HAL_GPIO_WritePin();
HAL_GPIO_ReadPin();
```

它们对应的能力：

```text
HAL_Init               初始化 HAL 基础环境
MX_GPIO_Init           初始化 GPIO
MX_USART3_UART_Init    初始化 USART3
HAL_UART_Transmit      串口发送
HAL_Delay              延时
HAL_GPIO_TogglePin     翻转 GPIO
HAL_GPIO_WritePin      设置 GPIO 高低电平
HAL_GPIO_ReadPin       读取 GPIO 输入
```

---

## 25. 推荐学习顺序

不要一上来学全部 HAL。

建议顺序：

```text
1. GPIO 输出：LED 闪烁
2. UART 输出：打印文字
3. GPIO 输入：读取按键
4. UART 输入：电脑发命令控制板子
5. PWM：控制马达强度
6. I2C：读取 ToF 传感器
7. 摄像头接口
8. AI 推理接口
```

这个顺序和你的智能腰带项目路线是匹配的。

---

## 26. 当前阶段的标准成功状态

当你完成 UART/LED 阶段时，应该满足：

```text
1. firmware_FSBL build 通过
2. firmware_AppliSecure build 通过
3. firmware_AppliNonSecure build 通过
4. 从 firmware_AppliSecure 启动 Debug
5. Resume 后程序持续运行
6. 串口助手每秒看到 smart belt boot ok
7. LED0 每秒闪烁
```

做到这里，才算真正完成“基础可观察性”。

然后再进入马达阶段。

---

## 27. 一句话总原则

以后你写 STM32 代码时，先按这个思路：

```text
CubeMX 负责配置硬件
MX_XXX_Init 负责初始化硬件
HAL_XXX 函数负责操作硬件
USER CODE 区域负责写你的应用逻辑
UART 负责告诉电脑发生了什么
LED 负责告诉眼睛程序还活着
```

只要这个框架不乱，后面加马达、ToF、摄像头、AI 都会清晰很多。

---

## 28. 常用函数逐参数详解

这一节专门用来做“函数速查表”。

阅读顺序建议：

```text
1. 先看函数是干什么的
2. 再看每个参数代表什么
3. 再看在当前 STM32N647 腰带项目中应该怎么调用
4. 最后看常见错误
```

---

### 28.1 `HAL_Init()`

函数作用：

```text
初始化 HAL 库的基础环境。
```

常见调用：

```c
HAL_Init();
```

参数：

```text
没有参数。
```

返回值：

```text
没有返回值。
```

它主要做什么：

```text
1. 初始化 HAL 库内部状态
2. 配置 SysTick，让 HAL_Delay() 能使用
3. 设置一些基础中断优先级
4. 为后续外设初始化做准备
```

在当前工程中的位置：

```c
int main(void)
{
  HAL_Init();
  MX_GPIO_Init();
  MX_USART3_UART_Init();
}
```

为什么它要放在前面：

```text
因为后面的 GPIO、UART、Delay 等 HAL 功能都依赖 HAL 基础环境。
```

常见误区：

```text
不要删除 HAL_Init()。
不要把 HAL_Delay() 放到 HAL_Init() 之前使用。
```

---

### 28.2 `MX_GPIO_Init()`

函数作用：

```text
初始化 CubeMX 中配置过的 GPIO 引脚。
```

常见调用：

```c
MX_GPIO_Init();
```

参数：

```text
没有参数。
```

返回值：

```text
没有返回值。
```

它主要做什么：

```text
1. 打开 GPIO 端口时钟，例如 GPIOG 时钟
2. 把某些引脚配置成输入、输出、复用功能或模拟模式
3. 配置上拉、下拉、输出速度、默认输出电平
```

在当前项目中，如果你把 `PG10` 配置成 LED0 输出，`MX_GPIO_Init()` 会负责真正让 `PG10` 进入输出模式。

当前项目中的典型调用顺序：

```c
HAL_Init();
MX_GPIO_Init();
MX_USART3_UART_Init();
```

为什么它要在使用 GPIO 前调用：

```text
如果没有先初始化 GPIO，后面调用 HAL_GPIO_WritePin() 或 HAL_GPIO_TogglePin()，
引脚可能还不是输出模式，LED 就不一定能按预期变化。
```

常见误区：

```text
不要手动乱改 MX_GPIO_Init() 里 CubeMX 生成的代码。
如果要改 GPIO 配置，优先回到 CubeMX 里改，然后 Generate Code。
```

---

### 28.3 `MX_USART3_UART_Init()`

函数作用：

```text
初始化 USART3 串口。
```

常见调用：

```c
MX_USART3_UART_Init();
```

参数：

```text
没有参数。
```

返回值：

```text
没有返回值。
```

它主要做什么：

```text
1. 配置 USART3 波特率，例如 115200
2. 配置数据位，例如 8 Bits
3. 配置停止位，例如 1 Stop Bit
4. 配置校验位，例如 None
5. 配置 TX/RX 引脚的复用功能
6. 调用 HAL_UART_Init() 完成底层初始化
```

当前项目中的硬件对应：

```text
USART3_TX = PE1
USART3_RX = PD9
```

为什么它要在串口发送前调用：

```text
如果 USART3 没初始化，HAL_UART_Transmit() 就不知道 USART3 的波特率、引脚和工作模式。
```

常见误区：

```text
CubeMX 里配置了 USART3 之后，一定要 Generate Code。
串口助手参数必须和 CubeMX 里一致，例如 115200 8N1。
```

---

### 28.4 `HAL_UART_Transmit()`

函数作用：

```text
通过 UART 串口发送数据。
```

函数原型可以理解成：

```c
HAL_StatusTypeDef HAL_UART_Transmit(
    UART_HandleTypeDef *huart,
    const uint8_t *pData,
    uint16_t Size,
    uint32_t Timeout
);
```

它有四个参数。

第 1 个参数：`huart`

```text
表示使用哪一个串口。
```

当前项目用 USART3，所以写：

```c
&huart3
```

其中 `huart3` 是 CubeMX 生成的 USART3 句柄。

第 2 个参数：`pData`

```text
表示要发送的数据地址。
```

例如：

```c
(uint8_t *)msg
```

为什么要写 `(uint8_t *)`：

```text
因为 HAL_UART_Transmit() 要求数据类型是 uint8_t 指针。
而字符串 msg 的类型通常是 char 数组。
所以这里做一次类型转换。
```

第 3 个参数：`Size`

```text
表示要发送多少个字节。
```

例如：

```c
strlen(msg)
```

意思是自动计算字符串长度。

如果发送固定数组，也可以写具体数字：

```c
HAL_UART_Transmit(&huart3, data, 4, HAL_MAX_DELAY);
```

表示发送 4 个字节。

第 4 个参数：`Timeout`

```text
表示最多等待多久。
单位通常是 ms。
```

常见写法：

```c
HAL_MAX_DELAY
```

表示一直等到发送完成。

也可以写：

```c
100
```

表示最多等 100 ms。

当前项目中的典型写法：

```c
const char msg[] = "smart belt boot ok\r\n";
HAL_UART_Transmit(&huart3, (uint8_t *)msg, strlen(msg), HAL_MAX_DELAY);
```

这句话的完整含义：

```text
通过 USART3，把 msg 这段字符串按它自己的长度发送出去，一直等到发送完成。
```

返回值：

```text
HAL_OK      发送成功
HAL_ERROR   发送错误
HAL_BUSY    UART 忙
HAL_TIMEOUT 超时
```

当前阶段可以先不处理返回值。以后更严谨时可以写：

```c
if (HAL_UART_Transmit(&huart3, (uint8_t *)msg, strlen(msg), 100) != HAL_OK)
{
  Error_Handler();
}
```

常见错误：

```text
1. 函数名拼错，例如 HALHAL_UART_Transmit
2. 忘记 include <string.h>，导致 strlen() 报错
3. 串口助手波特率不一致
4. USB-TTL 的 TX/RX 接反
5. 没有先调用 MX_USART3_UART_Init()
```

---

### 28.5 `HAL_Delay()`

函数作用：

```text
阻塞式延时。
```

函数原型可以理解成：

```c
void HAL_Delay(uint32_t Delay);
```

它有一个参数。

第 1 个参数：`Delay`

```text
表示延时多久，单位是毫秒 ms。
```

常见调用：

```c
HAL_Delay(1000);
```

含义：

```text
等待 1000 ms，也就是 1 秒。
```

当前项目中的典型用法：

```c
HAL_GPIO_TogglePin(LED0_GPIO_Port, LED0_Pin);
HAL_Delay(1000);
```

含义：

```text
翻转一次 LED，然后等 1 秒。
```

为什么当前阶段可以用它：

```text
现在只是验证 UART/LED，逻辑很简单。
阻塞 1 秒不会影响其他功能。
```

以后为什么可能要少用它：

```text
后面同时处理 ToF、马达、摄像头、AI 时，
如果一直 HAL_Delay(1000)，程序会卡在这里等，不能及时处理其他任务。
```

常见错误：

```text
1. 在 HAL_Init() 之前调用 HAL_Delay()
2. 误以为 HAL_Delay(1000) 是 1000 秒，其实是 1000 ms
3. 在需要快速响应的逻辑里使用太长的 HAL_Delay()
```

---

### 28.6 `HAL_GPIO_TogglePin()`

函数作用：

```text
翻转一个 GPIO 引脚的输出状态。
```

函数原型可以理解成：

```c
void HAL_GPIO_TogglePin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin);
```

它有两个参数。

第 1 个参数：`GPIOx`

```text
表示哪一组 GPIO 端口。
例如 GPIOA、GPIOB、GPIOC、GPIOD、GPIOE、GPIOF、GPIOG。
```

第 2 个参数：`GPIO_Pin`

```text
表示这一组 GPIO 里的哪一个引脚。
例如 GPIO_PIN_0、GPIO_PIN_1、GPIO_PIN_10。
```

当前项目中，`PG10` 要拆成：

```text
PG10 = GPIOG + GPIO_PIN_10
```

所以直接控制 PG10 的写法是：

```c
HAL_GPIO_TogglePin(GPIOG, GPIO_PIN_10);
```

如果 CubeMX 里给 PG10 设置了 `User Label = LED0`，也可以写：

```c
HAL_GPIO_TogglePin(LED0_GPIO_Port, LED0_Pin);
```

这句话的含义：

```text
如果 LED0 当前输出高电平，就改成低电平。
如果 LED0 当前输出低电平，就改成高电平。
```

当前项目中的典型用法：

```c
HAL_GPIO_TogglePin(LED0_GPIO_Port, LED0_Pin);
HAL_Delay(1000);
```

作用：

```text
每 1 秒翻转一次 LED0，实现 LED 心跳。
```

常见错误：

```text
1. PG10 写成 GPIOP 或 GPIO_PIN_0
2. CubeMX 没有把 PG10 配成 GPIO_Output
3. PG10 没有分配给 AppNS，NonSecure 代码无法正常控制
4. LED 是低电平点亮，所以看到的亮灭逻辑和想象相反
```

---

### 28.7 `HAL_GPIO_WritePin()`

函数作用：

```text
明确把一个 GPIO 引脚输出为高电平或低电平。
```

函数原型可以理解成：

```c
void HAL_GPIO_WritePin(
    GPIO_TypeDef *GPIOx,
    uint16_t GPIO_Pin,
    GPIO_PinState PinState
);
```

它有三个参数。

第 1 个参数：`GPIOx`

```text
表示哪一组 GPIO 端口。
```

例如：

```text
GPIOA 表示 PAx 这一组
GPIOB 表示 PBx 这一组
GPIOC 表示 PCx 这一组
GPIOD 表示 PDx 这一组
GPIOE 表示 PEx 这一组
GPIOG 表示 PGx 这一组
```

第 2 个参数：`GPIO_Pin`

```text
表示这一组 GPIO 里面的具体编号。
```

例如：

```text
GPIO_PIN_10 表示第 10 号引脚
```

第 3 个参数：`PinState`

```text
表示要输出什么电平。
```

可选值：

```text
GPIO_PIN_SET   输出高电平
GPIO_PIN_RESET 输出低电平
```

当前项目中，PG10 的拆法：

```text
PG10 = GPIOG + GPIO_PIN_10
```

所以 PG10 输出高电平：

```c
HAL_GPIO_WritePin(GPIOG, GPIO_PIN_10, GPIO_PIN_SET);
```

PG10 输出低电平：

```c
HAL_GPIO_WritePin(GPIOG, GPIO_PIN_10, GPIO_PIN_RESET);
```

如果 CubeMX 里给 PG10 设置了 `User Label = LED0`，可以写：

```c
HAL_GPIO_WritePin(LED0_GPIO_Port, LED0_Pin, GPIO_PIN_SET);
HAL_GPIO_WritePin(LED0_GPIO_Port, LED0_Pin, GPIO_PIN_RESET);
```

这两种写法等价：

```c
HAL_GPIO_WritePin(GPIOG, GPIO_PIN_10, GPIO_PIN_SET);
HAL_GPIO_WritePin(LED0_GPIO_Port, LED0_Pin, GPIO_PIN_SET);
```

区别是：

```text
GPIOG + GPIO_PIN_10：更适合理解硬件引脚。
LED0_GPIO_Port + LED0_Pin：更适合长期维护项目。
```

当前项目中可以用它做 LED 常亮/常灭测试：

```c
HAL_GPIO_WritePin(LED0_GPIO_Port, LED0_Pin, GPIO_PIN_SET);
HAL_Delay(1000);
HAL_GPIO_WritePin(LED0_GPIO_Port, LED0_Pin, GPIO_PIN_RESET);
HAL_Delay(1000);
```

常见错误：

```text
1. 把 GPIOG 写成 GPIO_PIN_10
2. 把 GPIO_PIN_10 写成 GPIOG
3. 忘记先在 CubeMX 里把 PG10 配成 GPIO_Output
4. LED 高电平灭、低电平亮，以为代码反了
```

---

### 28.8 `HAL_GPIO_ReadPin()`

函数作用：

```text
读取一个 GPIO 输入引脚当前是高电平还是低电平。
```

函数原型可以理解成：

```c
GPIO_PinState HAL_GPIO_ReadPin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin);
```

它有两个参数。

第 1 个参数：`GPIOx`

```text
表示哪一组 GPIO 端口。
```

第 2 个参数：`GPIO_Pin`

```text
表示这一组 GPIO 里的哪一个引脚。
```

返回值：

```text
GPIO_PIN_SET   当前是高电平
GPIO_PIN_RESET 当前是低电平
```

例如读取 `PC6`：

```c
GPIO_PinState key_state;
key_state = HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_6);
```

如果 CubeMX 给它起了 `User Label = KEY0`，也可以写：

```c
key_state = HAL_GPIO_ReadPin(KEY0_GPIO_Port, KEY0_Pin);
```

按键判断示例：

```c
if (HAL_GPIO_ReadPin(KEY0_GPIO_Port, KEY0_Pin) == GPIO_PIN_RESET)
{
  const char msg[] = "key pressed\r\n";
  HAL_UART_Transmit(&huart3, (uint8_t *)msg, strlen(msg), HAL_MAX_DELAY);
}
```

注意：

```text
按下是 SET 还是 RESET，取决于硬件按键电路。
有些按键按下接地，所以按下时是 RESET。
有些按键按下接 3.3V，所以按下时是 SET。
```

常见错误：

```text
1. CubeMX 没有把对应引脚配置成 GPIO_Input
2. 没有配置合适的 Pull-up/Pull-down，导致输入悬空乱跳
3. 误以为所有按键按下都是 GPIO_PIN_SET
```

---

### 28.9 `HAL_UART_Receive()`

函数作用：

```text
通过 UART 接收数据。
```

函数原型可以理解成：

```c
HAL_StatusTypeDef HAL_UART_Receive(
    UART_HandleTypeDef *huart,
    uint8_t *pData,
    uint16_t Size,
    uint32_t Timeout
);
```

它有四个参数。

第 1 个参数：`huart`

```text
表示使用哪一个串口。
```

当前项目 USART3：

```c
&huart3
```

第 2 个参数：`pData`

```text
表示接收到的数据放到哪里。
```

例如：

```c
uint8_t ch;
HAL_UART_Receive(&huart3, &ch, 1, 100);
```

这里的 `&ch` 就是接收缓冲区地址。

第 3 个参数：`Size`

```text
表示要接收多少个字节。
```

接收 1 个字节：

```c
1
```

接收 8 个字节：

```c
8
```

第 4 个参数：`Timeout`

```text
表示最多等待多久，单位 ms。
```

例如：

```c
100
```

表示最多等 100 ms。

当前阶段暂时不建议一上来用：

```c
HAL_MAX_DELAY
```

因为它会一直等串口输入，如果电脑不发数据，主循环就会卡住，LED 也可能不闪。

推荐以后这样入门测试：

```c
uint8_t ch;
if (HAL_UART_Receive(&huart3, &ch, 1, 10) == HAL_OK)
{
  HAL_UART_Transmit(&huart3, &ch, 1, 100);
}
```

含义：

```text
如果电脑发来 1 个字符，就原样发回去。
如果没有收到，就继续往下运行，不长时间卡住。
```

常见错误：

```text
1. Timeout 设置成 HAL_MAX_DELAY，导致程序一直卡在接收
2. 接收缓冲区太小
3. 串口助手发送模式是 HEX，但你以为是文本
4. 没有处理 HAL_TIMEOUT
```

---

### 28.10 `HAL_TIM_PWM_Start()`

函数作用：

```text
启动某个定时器通道的 PWM 输出。
```

后面控制振动马达强度时可能会用。

函数原型可以理解成：

```c
HAL_StatusTypeDef HAL_TIM_PWM_Start(
    TIM_HandleTypeDef *htim,
    uint32_t Channel
);
```

它有两个参数。

第 1 个参数：`htim`

```text
表示使用哪一个定时器。
```

例如：

```c
&htim1
&htim2
&htim3
```

具体用哪个，要看 CubeMX 里配置了哪个 TIM。

第 2 个参数：`Channel`

```text
表示使用这个定时器的哪一个 PWM 通道。
```

常见值：

```c
TIM_CHANNEL_1
TIM_CHANNEL_2
TIM_CHANNEL_3
TIM_CHANNEL_4
```

示例：

```c
HAL_TIM_PWM_Start(&htim3, TIM_CHANNEL_1);
```

含义：

```text
启动 TIM3 的通道 1 PWM 输出。
```

注意：

```text
启动 PWM 只是让 PWM 开始输出。
真正的占空比通常要通过定时器比较寄存器设置。
```

常见设置占空比的写法：

```c
__HAL_TIM_SET_COMPARE(&htim3, TIM_CHANNEL_1, 500);
```

但这个要结合定时器周期一起理解，等进入马达 PWM 阶段再详细学。

---

### 28.11 `HAL_I2C_Master_Transmit()`

函数作用：

```text
通过 I2C 向某个从设备发送数据。
```

后面 ToF 传感器如果走 I2C，可能会用到。

函数原型可以理解成：

```c
HAL_StatusTypeDef HAL_I2C_Master_Transmit(
    I2C_HandleTypeDef *hi2c,
    uint16_t DevAddress,
    uint8_t *pData,
    uint16_t Size,
    uint32_t Timeout
);
```

它有五个参数。

第 1 个参数：`hi2c`

```text
表示使用哪一个 I2C 外设。
```

例如：

```c
&hi2c1
&hi2c2
```

第 2 个参数：`DevAddress`

```text
表示 I2C 从设备地址。
```

注意：

```text
STM32 HAL 的 I2C 地址通常要左移 1 位。
```

例如某个模块 7-bit 地址是 `0x29`，HAL 中常写：

```c
0x29 << 1
```

第 3 个参数：`pData`

```text
表示要发送的数据地址。
```

第 4 个参数：`Size`

```text
表示发送多少个字节。
```

第 5 个参数：`Timeout`

```text
表示最多等待多久。
```

示例：

```c
uint8_t data = 0x01;
HAL_I2C_Master_Transmit(&hi2c1, 0x29 << 1, &data, 1, 100);
```

含义：

```text
通过 I2C1，向地址 0x29 的设备发送 1 个字节 0x01，最多等待 100 ms。
```

常见错误：

```text
1. I2C 地址忘记左移 1 位
2. SDA/SCL 接反
3. 没有上拉电阻
4. CubeMX 没有启用对应 I2C
5. Timeout 太短或设备没有上电
```

---

### 28.12 `HAL_I2C_Master_Receive()`

函数作用：

```text
通过 I2C 从某个从设备接收数据。
```

函数原型可以理解成：

```c
HAL_StatusTypeDef HAL_I2C_Master_Receive(
    I2C_HandleTypeDef *hi2c,
    uint16_t DevAddress,
    uint8_t *pData,
    uint16_t Size,
    uint32_t Timeout
);
```

参数和 `HAL_I2C_Master_Transmit()` 很像。

第 1 个参数：`hi2c`

```text
使用哪一个 I2C。
```

第 2 个参数：`DevAddress`

```text
从设备地址，通常是 7-bit 地址左移 1 位。
```

第 3 个参数：`pData`

```text
接收到的数据放在哪里。
```

第 4 个参数：`Size`

```text
接收多少个字节。
```

第 5 个参数：`Timeout`

```text
最多等待多久。
```

示例：

```c
uint8_t rx_data[2];
HAL_I2C_Master_Receive(&hi2c1, 0x29 << 1, rx_data, 2, 100);
```

含义：

```text
通过 I2C1，从地址 0x29 的设备接收 2 个字节，放进 rx_data。
```

注意：

```text
很多 I2C 设备不是直接 Receive 就能读到目标数据。
通常要先写寄存器地址，再读数据。
这种场景更常用 HAL_I2C_Mem_Read()。
```

---

### 28.13 `HAL_I2C_Mem_Read()`

函数作用：

```text
从 I2C 设备的某个寄存器地址读取数据。
```

后面 ToF 传感器读取距离、状态寄存器时，经常会用这种形式。

函数原型可以理解成：

```c
HAL_StatusTypeDef HAL_I2C_Mem_Read(
    I2C_HandleTypeDef *hi2c,
    uint16_t DevAddress,
    uint16_t MemAddress,
    uint16_t MemAddSize,
    uint8_t *pData,
    uint16_t Size,
    uint32_t Timeout
);
```

它有七个参数。

第 1 个参数：`hi2c`

```text
使用哪一个 I2C。
```

第 2 个参数：`DevAddress`

```text
I2C 设备地址，通常要左移 1 位。
```

第 3 个参数：`MemAddress`

```text
设备内部寄存器地址。
```

第 4 个参数：`MemAddSize`

```text
寄存器地址长度。
```

常见值：

```c
I2C_MEMADD_SIZE_8BIT
I2C_MEMADD_SIZE_16BIT
```

第 5 个参数：`pData`

```text
读取到的数据放在哪里。
```

第 6 个参数：`Size`

```text
读取多少个字节。
```

第 7 个参数：`Timeout`

```text
最多等待多久。
```

示例：

```c
uint8_t value;
HAL_I2C_Mem_Read(&hi2c1, 0x29 << 1, 0x01, I2C_MEMADD_SIZE_8BIT, &value, 1, 100);
```

含义：

```text
通过 I2C1，从设备 0x29 的 0x01 寄存器读取 1 个字节，放进 value。
```

常见错误：

```text
1. 设备地址和寄存器地址混淆
2. MemAddSize 选错
3. 不知道 HAL I2C 地址通常要左移 1 位
4. 没有看传感器数据手册就随便读寄存器
```

---

### 28.14 `HAL_I2C_Mem_Write()`

函数作用：

```text
向 I2C 设备的某个寄存器写入数据。
```

函数原型可以理解成：

```c
HAL_StatusTypeDef HAL_I2C_Mem_Write(
    I2C_HandleTypeDef *hi2c,
    uint16_t DevAddress,
    uint16_t MemAddress,
    uint16_t MemAddSize,
    uint8_t *pData,
    uint16_t Size,
    uint32_t Timeout
);
```

参数含义和 `HAL_I2C_Mem_Read()` 基本一样，只是方向从“读取”变成“写入”。

示例：

```c
uint8_t value = 0x01;
HAL_I2C_Mem_Write(&hi2c1, 0x29 << 1, 0x02, I2C_MEMADD_SIZE_8BIT, &value, 1, 100);
```

含义：

```text
通过 I2C1，向设备 0x29 的 0x02 寄存器写入 1 个字节 0x01。
```

常见用途：

```text
1. 配置传感器工作模式
2. 启动一次测量
3. 清除状态标志
4. 修改采样率或量程
```

常见错误：

```text
1. 写错寄存器导致传感器不工作
2. 写入数据长度不对
3. 没有等待传感器完成内部处理
```
