**HID Mouse (RTOS & Standalone)**
- **Purpose:** Demonstrates a USB HID Mouse device implemented with Eclipse ThreadX USBX.
- **Variants:** [demo_device_hid_mouse_rtos.c](../demo_device_hid_mouse_rtos.c) and [demo_device_hid_mouse_standalone.c](../demo_device_hid_mouse_standalone.c).
- **Targets:** MCU platforms with a USB Device Controller (e.g., STM32H7). Platform glue is provided by your board layer via `board_setup()` and `usb_device_dcd_initialize()`.

**Overview**
- **Device role:** Enumerates as a HID Mouse on a host PC.
- **Movement demo:** Generates cursor movement automatically in a square pattern.
- **Optional absolute mode:** Define `UX_DEMO_MOUSE_ABSOLUTE` to switch from relative to absolute XY reporting.
- **Boot subclass:** Enabled by default (`DEMO_HID_BOOT_DEVICE`).

**Source Layout**
- **RTOS:** [demo_device_hid_mouse_rtos.c](../demo_device_hid_mouse_rtos.c) — uses ThreadX (`tx_kernel_enter`, `tx_application_define`, `ux_utility_thread_create`).
- **Standalone:** [demo_device_hid_mouse_standalone.c](../demo_device_hid_mouse_standalone.c) — uses USBX standalone scheduler (`ux_system_tasks_run`) and `ux_demo_device_hid_task()` in the main loop.

**Build Prerequisites**
- **Common:**
  - Define `UX_DEVICE_SIDE_ONLY`.
  - Provide platform functions: `board_setup()` and `usb_device_dcd_initialize(void*)` (DCD/PHY clocks, GPIO, interrupts, VBUS, etc.).
  - Link against Eclipse ThreadX USBX device stack and the device controller driver for your MCU.
- **RTOS variant:**
  - ThreadX kernel port for your MCU; call `tx_kernel_enter()` in `main()` and implement `tx_application_define()` to initialize USBX and start the HID thread.
- **Standalone variant:**
  - Define `UX_STANDALONE`.
  - Set `UX_PERIODIC_RATE` to 1000 (1ms tick) in your configuration if not already.
  - In `main()`, run `ux_system_tasks_run()` repeatedly and call `ux_demo_device_hid_task()`.

**USB Descriptor Summary**
- **VID/PID:** 0x090A / 0x4036 (sample values; adjust for your product).
- **EP0:** 64 bytes (`UX_DEMO_MAX_EP0_SIZE = 0x40`).
- **Configuration:** 1 interface, self-powered, max power 100 mA.
- **Interface:** HID, Subclass Boot (default), Protocol 0x02 (Mouse).
- **Endpoint:** Interrupt IN `0x81`, packet size 8, `bInterval = 8` (FS 8ms/HS 1ms effective with HS microframes).
- **HID Report:** 3 buttons + X/Y + wheel. Relative by default; absolute if `UX_DEMO_MOUSE_ABSOLUTE` is defined.

**Initialization Flow (RTOS)**
- `board_setup()` → clocks, pins, cache, UART (optional), USB power.
- `tx_kernel_enter()` → ThreadX start.
- `tx_application_define()`:
  - `ux_system_initialize()` with a static pool (`UX_DEVICE_MEMORY_STACK_SIZE`, default 7 KB).
  - `ux_device_stack_initialize()` with HS/FS device + string frameworks.
  - HID class register: `_ux_system_slave_class_hid_name` → `ux_device_class_hid_entry` with callbacks.
  - Create demo thread → `ux_demo_device_hid_thread_entry()`.
- In thread:
  - `usb_device_dcd_initialize(UX_NULL)` to register the DCD.
  - When configured (`UX_DEVICE_CONFIGURED`) and instance ready, send events via `ux_device_class_hid_event_set()`.

**Initialization Flow (Standalone)**
- `board_setup()`.
- `ux_application_define()`:
  - Same USBX init + HID registration as RTOS variant.
  - `usb_device_dcd_initialize(UX_NULL)`.
- `main()` loop:
  - `ux_system_tasks_run()`; call `ux_demo_device_hid_task()` to emit HID events when configured.

**Configuration Knobs**
- `UX_DEVICE_MEMORY_STACK_SIZE` (default 7*1024): adjust for enabled classes/endpoints in `ux_user.h`.
- `DEMO_HID_BOOT_DEVICE`: keep enabled for BIOS/UEFI compatibility.
- `UX_DEMO_HID_MOUSE_CURSOR_MOVE` and `_N`: tune speed/pattern.
- `UX_DEMO_MOUSE_ABSOLUTE`: switch to absolute XY; demo draws a rectangle.

**Expected Behavior**
- On connection to a PC, the device enumerates as “HID Mouse Demo”.
- Cursor moves automatically. In absolute mode, it traces a rectangle.
- Wheel and buttons are included in the report; the sample does not press them by default.

**Porting Notes**
- Ensure your DCD driver and low-level BSP match your MCU and USB instance (FS/HS, ULPI/Embedded PHY).
- Provide proper NVIC priorities and ISR bindings for the DCD driver.
- For HS with external PHY, verify 60 MHz ULPI clock and VBUS sensing.

**Build & Run (Typical STM32 example)**
- Toolchain/IDE: IAR EWARM, Keil uVision, or Arm GCC + CMake/Ninja.
- Include ThreadX and USBX sources/ports for your Cortex-M core.
- Add one of the demo sources to your application and ensure:
  - `UX_DEVICE_SIDE_ONLY` (and `UX_STANDALONE` for the standalone variant).
  - `ux_user.h` enables HID device class.
  - Board layer implements `board_setup()` and `usb_device_dcd_initialize()`.

Example minimal main (RTOS variant is already self-contained in the sample): see [demo_device_hid_mouse_rtos.c](../demo_device_hid_mouse_rtos.c).

**Troubleshooting**
- Not enumerating:
  - Check D+ (FS) or HS PHY signals and power; verify `usb_device_dcd_initialize()` actually registers the controller.
  - Confirm `UX_DEVICE_CONFIGURED` becomes true; otherwise inspect `ux_demo_error_callback()` logs.
- Slow/jerky movement:
  - Confirm `bInterval` and that the device is on a HS/FS port as expected.
  - Adjust `UX_DEMO_HID_MOUSE_CURSOR_MOVE` and `_N`.
- Standalone timing:
  - Ensure `UX_PERIODIC_RATE == 1000` and that `ux_system_tasks_run()` is called frequently (e.g., every main loop iteration).

**References**
- USBX repo overview: eclipse_usbx/README.md
- HID class API: USBX device HID (`ux_device_class_hid.h`).
- STM32 startup and EWARM examples: see demo_usbx_device_ewarm/EWARM/Project.eww.
