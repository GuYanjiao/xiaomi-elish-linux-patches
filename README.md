# Xiaomi Pad 5 Pro (`elish`) Upstream Patch Set

本仓库整理了在 **Xiaomi Pad 5 Pro 11" Wi-Fi (`elish`, SM8250-AC, CSOT)** 上基于 `Linux 6.19.14` 实机验证并通过的硬件驱动与板级上游补丁集。

## 1. Linux Mainline (`linux-media`)
位于 `linux-media/`：
1. `0001-media-i2c-ov8856-Preserve-configured-mbus-code-in-get_fmt.patch`
   - 修复主线 `ov8856_get_format()` 在 `media_pipeline_start()` 校验链路时用未初始化的 `fmt->format.code == 0` 覆盖 `cur_mbus_index` 导致 2-lane 模式必现 `-EPIPE` 的问题。
2. `0002-media-i2c-ov8856-Parse-and-register-fwnode-properties.patch`
   - 在 `ov8856_init_controls()` 中调用 `v4l2_fwnode_device_parse()` 与 `v4l2_ctrl_new_fwnode_properties()`，上报 `V4L2_CID_CAMERA_ORIENTATION` 与 `V4L2_CID_CAMERA_SENSOR_ROTATION`。

## 2. Armbian (`armbian/build`) & ALSA (`alsa-ucm-conf`)
位于 `armbian-elish/`：
1. `0001-arm64-dts-qcom-sm8250-xiaomi-elish-Enable-WCD9380-and-mics.patch`
   - 启用 WCD9380 + SoundWire (`swr1`/`swr2`) + `rxmacro`/`txmacro` + `MultiMedia2` 录音链路。
2. `0002-arm64-dts-qcom-sm8250-xiaomi-elish-Fix-camera-pinctrl-and-rear-rotation.patch`
   - 将 `cam_front_default` / `cam_rear_default` / `pm8008_default` 归位至 `&tlmm`，修正后置 `ov13b10` `rotation = <270>`。
3. `HiFi.conf`
   - 修复 8 颗 CS35L41 扬声器（`DSP1 Preload Switch = 0`、`PCM Source = ASP`）并新增完整 `SectionDevice."Mic"`（`ADC1`/`ADC4` + `TX SMIC MUX0=ADC0 / MUX1=ADC3`）。

Signed-off-by: GuXin <2980440969@qq.com>
