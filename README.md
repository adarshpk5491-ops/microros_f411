# micro-ROS on STM32F411RET6

A complete guide to building, flashing, and running a micro-ROS node on an
**STM32F411RET6** using **STM32CubeMX** + **STM32CubeIDE**, with a UART1 + DMA
transport and the official [`micro_ros_stm32cubemx_utils`](https://github.com/micro-ROS/micro_ros_stm32cubemx_utils)
build system (ROS 2 **Humble**).

This project publishes an incrementing `std_msgs/Int32` counter on the topic
`/counter` once per second, running inside a FreeRTOS task.

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Host Setup — ROS 2 + micro-ROS Agent](#2-host-setup--ros-2--micro-ros-agent)
3. [STM32CubeMX Configuration](#3-stm32cubemx-configuration)
4. [STM32CubeIDE — micro-ROS Integration](#4-stm32cubeide--micro-ros-integration)
5. [Application Code](#5-application-code)
6. [Build, Flash, Run](#6-build-flash-run)
7. [Verifying It Works](#7-verifying-it-works)
8. [Project Structure](#8-project-structure)
9. [Troubleshooting](#9-troubleshooting)
10. [Reference](#10-reference)

---

## 1. Prerequisites

| Tool | Purpose |
|---|---|
| STM32CubeIDE (includes CubeMX) | Firmware project, build, flash, debug |
| Docker Desktop (running) | Compiles the micro-ROS static library (`libmicroros.a`) |
| ROS 2 Humble (native Linux or WSL) | Runs the micro-ROS Agent |
| Git | Cloning the micro-ROS utils repo |
| USB-to-TTL adapter *(if using USART1 on a Nucleo board)* | ST-Link VCP is wired to USART2, not USART1 |

---

## 2. Host Setup — ROS 2 + micro-ROS Agent

The Agent (`micro_ros_agent`) is **not** part of a stock ROS 2 install — it must
be built once from source.

```bash
# 1. Install missing build tools
sudo apt update
sudo apt install -y python3-rosdep2 python3-vcstool
# fallback if apt can't find them:
# pip3 install -U rosdep vcstool --break-system-packages

# 2. Initialize rosdep (once per machine)
sudo rosdep init      # ok if it says "already initialized"
rosdep update

# 3. Create the micro-ROS tooling workspace
mkdir -p ~/microros_ws/src
cd ~/microros_ws
git clone -b humble https://github.com/micro-ROS/micro_ros_setup.git src/micro_ros_setup

# 4. Build the setup tool
source /opt/ros/humble/setup.bash
rosdep install --from-paths src --ignore-src -y
colcon build
source install/local_setup.bash

# 5. Create and build the actual Agent package
ros2 run micro_ros_setup create_agent_ws.sh
ros2 run micro_ros_setup build_agent.sh
source install/local_setup.bash

# 6. Verify it exists
ros2 pkg list | grep micro_ros_agent
```

### Persist sourcing across terminals
```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
echo "source ~/microros_ws/install/local_setup.bash" >> ~/.bashrc
```

### Serial port permissions
```bash
sudo usermod -aG dialout $USER
# then log out/in, or:
newgrp dialout
```

### Run the Agent
```bash
ros2 run micro_ros_agent micro_ros_agent serial -b 115200 --dev /dev/ttyUSB0
```
Match `-b` (baud) and `--dev` (port) to your firmware's UART config and your
adapter's device node.

---

## 3. STM32CubeMX Configuration

### 3.1 Create the project
`File → New → STM32 Project` → search **STM32F411RET6** → Finish.

### 3.2 System Core → RCC
- **HSE**: Crystal/Ceramic Resonator (or BYPASS if driven by ST-Link's MCO)

### 3.3 System Core → SYS
- **Debug**: Serial Wire (SWD) — never "No Debug"
- **Timebase Source**: SysTick

### 3.4 Clock Configuration
- **HCLK = 100 MHz** (F411 max) — PLLM=8, PLLN=100, PLLP=/2
- Click "Resolve Clock Issues" if flagged

### 3.5 Connectivity → USART1 (transport peripheral)
- **Mode**: Asynchronous
- Pins: **PA9** = TX, **PA10** = RX

| Parameter | Value |
|---|---|
| Baud Rate | 115200 (or 2000000 — must match the Agent's `-b`) |
| Word Length | 8 bits |
| Parity | None |
| Stop Bits | 1 |
| Data Direction | Receive and Transmit |

**DMA Settings** (add both):
| Stream | Direction | Mode | Priority |
|---|---|---|---|
| USART1_RX | Peripheral → Memory | **Circular** | Very High |
| USART1_TX | Memory → Peripheral | Normal | Very High |

**NVIC Settings**: enable **USART1 global interrupt**

> ⚠️ **Nucleo-F411RE note**: ST-Link's VCP is wired to USART2, not USART1.
> Using USART1 requires an external USB-TTL adapter on PA9/PA10.

### 3.6 FreeRTOS
- Middleware → FREERTOS → Interface: **CMSIS_V2**
- `defaultTask` stack size: **≥ 2560 words (10 KB)** — this project uses
  `3000` words (≈11.7 KB) to be safe, since the micro-ROS client stack usage
  is significant
- Tune `TOTAL_HEAP_SIZE` conservatively (F411 has 128 KB RAM total)

### 3.7 Project Manager → Project tab
- **Toolchain/IDE**: STM32CubeIDE
- ✅ **Generate Under Root**
- **Minimum Heap / Stack Size** (linker `_Min_Heap_Size` / `_Min_Stack_Size`):
  - Bare-metal: Stack ≥ `0x1000`, Heap ≥ `0x4000`–`0x8000`
  - With FreeRTOS (this project): system Stack `0x400`–`0x800`, Heap `0x1000`+
    is enough — the FreeRTOS task stack above is what really matters

### 3.8 Project Manager → Code Generator tab
- ✅ **Generate peripheral initialization as a pair of .c/.h files per peripheral**
- ✅ **Keep User Code when re-generating**

### 3.9 Generate Code

---

## 4. STM32CubeIDE — micro-ROS Integration

### 4.1 Clone the micro-ROS utils into the project root
```bash
cd <your CubeIDE project folder>
git clone -b humble https://github.com/micro-ROS/micro_ros_stm32cubemx_utils.git
```

### 4.2 Add the Docker pre-build step
`Project → Properties → C/C++ Build → Settings → Build Steps → Pre-build steps`:
```
docker pull microros/micro_ros_static_library_builder:humble && docker run --rm -v ${workspace_loc:/${ProjName}}:/project --env MICROROS_LIBRARY_FOLDER=micro_ros_stm32cubemx_utils/microros_static_library_ide microros/micro_ros_static_library_builder:humble
```

### 4.3 Add the include path
`Project → Properties → C/C++ Build → Settings → Tool Settings → MCU GCC Compiler → Include paths`:
```
micro_ros_stm32cubemx_utils/microros_static_library_ide/libmicroros/include
```

### 4.4 Link the static library
`Project → Properties → C/C++ Build → Settings → MCU GCC Linker`:
- **Library search path (-L)**: `<ABSOLUTE_PATH>/micro_ros_stm32cubemx_utils/microros_static_library_ide/libmicroros`
- **Libraries (-l)**: `microros`

### 4.5 Add source files to `Core/Src`
Drag these in from the cloned repo:
- `extra_sources/microros_time.c`
- `extra_sources/microros_allocators.c`
- `extra_sources/custom_memory_manager.c`
- `extra_sources/microros_transports/dma_transport.c`

### 4.6 Patch `dma_transport.c` — required `const` fix

The stock template ships with a signature mismatch against the library's
`write_custom_func` typedef, which now **requires** `const uint8_t *`:

```c
// BEFORE (fails to build):
size_t cubemx_transport_write(struct uxrCustomTransport* transport, uint8_t * buf, size_t len, uint8_t * err){
    ...
    ret = HAL_UART_Transmit_DMA(uart, buf, len);

// AFTER (fixed):
size_t cubemx_transport_write(struct uxrCustomTransport* transport, const uint8_t * buf, size_t len, uint8_t * err){
    ...
    ret = HAL_UART_Transmit_DMA(uart, (uint8_t *) buf, len);
```

This project's `dma_transport.c` already has this fix applied.

---

## 5. Application Code

All application code lives in `Core/Src/main.c`, inside `StartDefaultTask`
(the FreeRTOS default task created by CubeMX).

**Includes / declarations** (`USER CODE BEGIN Includes`):
```c
#include <rcl/rcl.h>
#include <rcl/error_handling.h>
#include <rclc/rclc.h>
#include <rclc/executor.h>
#include <std_msgs/msg/int32.h>
#include <rmw_microros/rmw_microros.h>
#include <uxr/client/transport.h>

bool cubemx_transport_open(struct uxrCustomTransport * transport);
bool cubemx_transport_close(struct uxrCustomTransport * transport);
size_t cubemx_transport_write(struct uxrCustomTransport* transport, const uint8_t * buf, size_t len, uint8_t * err);
size_t cubemx_transport_read(struct uxrCustomTransport* transport, uint8_t* buf, size_t len, int timeout, uint8_t* err);

#define RCCHECK(fn) { rcl_ret_t temp_rc = fn; if((temp_rc != RCL_RET_OK)){ Error_Handler(); } }
#define RCSOFTCHECK(fn) { rcl_ret_t temp_rc = fn; if((temp_rc != RCL_RET_OK)){ } }

static rcl_publisher_t counter_publisher;
static std_msgs__msg__Int32 counter_msg;
```

**Task body** (`StartDefaultTask`, replacing the empty `for(;;) osDelay(1);` stub):
```c
void StartDefaultTask(void *argument)
{
  /* 1. Bind micro-ROS to the custom UART+DMA transport on huart1 */
  rmw_uros_set_custom_transport(
    true,
    (void *) &huart1,
    cubemx_transport_open,
    cubemx_transport_close,
    cubemx_transport_write,
    cubemx_transport_read);

  /* 2. Wait for the Agent, then init support/node/publisher */
  rcl_allocator_t allocator = rcl_get_default_allocator();
  rclc_support_t support;

  rcl_ret_t ret;
  do {
    ret = rclc_support_init(&support, 0, NULL, &allocator);
    if (ret != RCL_RET_OK) {
      osDelay(1000);
    }
  } while (ret != RCL_RET_OK);

  rcl_node_t node;
  RCCHECK(rclc_node_init_default(&node, "stm32_counter_node", "", &support));

  RCCHECK(rclc_publisher_init_default(
    &counter_publisher,
    &node,
    ROSIDL_GET_MSG_TYPE_SUPPORT(std_msgs, msg, Int32),
    "counter"));

  counter_msg.data = 0;

  /* 3. Publish an incrementing counter once per second */
  for(;;)
  {
    RCSOFTCHECK(rcl_publish(&counter_publisher, &counter_msg, NULL));
    counter_msg.data++;
    osDelay(1000);
  }
}
```

> **Note:** `rclc_support_init` will keep retrying every second until the
> Agent is reachable — so start the Agent on the host **before** (or right
> after) resetting the board.

---

## 6. Build, Flash, Run

1. **Start the Agent first** (host):
   ```bash
   ros2 run micro_ros_agent micro_ros_agent serial -b 115200 --dev /dev/ttyUSB0
   ```
2. **Build** in CubeIDE (`Project → Build`). The Docker pre-build step
   compiles `libmicroros.a` matched to your exact compiler flags, then GCC
   links your app against it.
3. **Flash** via ST-Link (Run/Debug).
4. **Reset** the board after flashing so the connection handshake happens
   while the Agent is already listening.

---

## 7. Verifying It Works

On the Agent side, once the board connects you should see a session/client
creation log line. Then, in another terminal:

```bash
source /opt/ros/humble/setup.bash
source ~/microros_ws/install/local_setup.bash

ros2 node list           # expect /stm32_counter_node
ros2 topic list          # expect /counter
ros2 topic echo /counter # should print an incrementing Int32 once per second
```

If nothing appears, power-cycle or reset the board while the Agent is
already running.

---

## 8. Project Structure

```
micro_ros/
├── micro_ros.ioc                     # CubeMX config (USART1 + DMA, FreeRTOS)
├── Core/
│   ├── Src/
│   │   ├── main.c                    # micro-ROS init + counter publisher
│   │   ├── dma_transport.c           # UART+DMA transport (const-fixed)
│   │   ├── microros_time.c
│   │   ├── microros_allocators.c
│   │   ├── custom_memory_manager.c
│   │   ├── freertos.c
│   │   └── stm32f4xx_it.c
│   └── Inc/
├── Drivers/                          # HAL + CMSIS
├── Middlewares/                      # FreeRTOS
└── micro_ros_stm32cubemx_utils/      # cloned utils repo
    └── microros_static_library_ide/
        └── libmicroros/              # built by the Docker pre-build step
            ├── libmicroros.a
            └── include/
```

---

## 9. Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| `Package 'micro_ros_agent' not found` | Agent workspace never built, or not sourced | Re-run §2 steps 3–6; confirm with `ros2 pkg list \| grep micro_ros_agent` |
| `rosdep: command not found` / `vcs: command not found` | Missing host tools | `sudo apt install -y python3-rosdep2 python3-vcstool` |
| Agent runs but never shows a session/client line | Firmware not sending valid XRCE-DDS traffic | Confirm `main.c` has real `rcl`/`rclc` code, not raw `HAL_UART_Transmit` text/counters |
| `error: passing argument 5 ... incompatible pointer type` (build) | `cubemx_transport_write` missing `const uint8_t *` | Apply the fix in §4.6 |
| Build fails at the Docker step | Docker Desktop not running, or no network for image pull | Start Docker Desktop; check network access |
| Hard fault on publish | Heap too small | Raise Minimum Heap Size (bare-metal) or the FreeRTOS task stack (§3.6) |
| Garbled UART data | DMA Rx not Circular, or DMA priority too low vs. other peripherals | Recheck §3.5 DMA settings |
| Works once then hangs | NVIC global interrupt not enabled for the USART | Recheck §3.5 NVIC settings |
| `/dev/ttyUSB0` permission denied | User not in `dialout` group | `sudo usermod -aG dialout $USER` then re-login |

---

## 10. Reference

- [micro-ROS/micro_ros_stm32cubemx_utils](https://github.com/micro-ROS/micro_ros_stm32cubemx_utils) (`humble` branch)
- [micro-ROS Agent / micro_ros_setup](https://github.com/micro-ROS/micro_ros_setup) (`humble` branch)
- [micro-ROS middleware tuning (`colcon.meta`)](https://micro.ros.org/docs/tutorials/advanced/microxrcedds_rmw_configuration/)
