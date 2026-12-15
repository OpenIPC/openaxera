# AI-ISP

AI-ISP is the ISP's NPU denoise stage. A sensor's tuning `.bin` names the model it runs by an absolute path, `/opt/etc/models/aiisp/<model>.axmodel`, and the ISP loads it when the pipe enables AI-ISP (`AX_VIN_PIPE_ATTR_T.bAiIspEnable`, `-a 1` in the vin and snapshot samples). The same `.bin` works with AI-ISP off.

OpenIPC firmware installs the models in `/etc/sensors/ai_isp` with `/opt/etc/models/aiisp` linked to it (`BR2_PACKAGE_AXERA_OSDRV_AX620E_AI_ISP`).

SC450AI, V3.0.0:

| Tuning | Model |
|--------|-------|
| `sc450ai_sdr.bin` | `SC450AI_SDR_2688x1520_10b_LCG_ISP1_A32-60X_I1-16X_0000_MULTI4_00000696121_240308_AX620E.axmodel` (3.5 MB) |
| `sc450ai_hdr_2x.bin` | `SC450AI_HDR_2688x1520_10b_LCG_ISP1_A8-32X_0000_00000696078_240308_AX620E.axmodel` (1.5 MB) |

On the IVG-A6 (AX620Q, NPU at 594 MHz) the SDR model runs on NPU core `vnpu_1` in about 26 ms per 2688x1520 frame (`/proc/ax_proc/npu/top_detail`).
