# ax_mipi_rx and the VI pads

When a MIPI receiver starts (`AX_MIPI_RX_Start`), the V3.0.0 `ax_mipi_rx.ko` clears the function of all eleven VI pads, VI_D0 to VI_CLK0 (`0x0230000c` to `0x02300084`, bits 18:16), whatever the lane combo. `AX_LANE_COMBO_MODE_0` is documented as "[mipi 4lane] | [vi only use gpio]".

Boards that route other signals through those pads lose them. On the Xiongmai IVG-A6, VI_D0 and VI_D1 are I2C6 (function 3), the SC450AI's bus: from the first MIPI start every sensor access NACKs, and the ISP cannot program the sensor.

OpenIPC's 4.19 kernel handles it in the DesignWare I2C driver: a transfer that NACKs on an adapter with pinctrl recovery states runs bus recovery, whose return from the "gpio" state re-applies the "default" mux, and is retried once. Nothing in userspace has to know.
