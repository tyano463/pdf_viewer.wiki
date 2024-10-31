[Debian 11](https://github.com/radxa-build/rock-4se/releases/download/20230312-1521/rock-4se_debian_bullseye_kde_b33.img.xz)でHDMI接続してGUI表示は可能だった。

HDMI関連と思われるのは以下
```
$ sudo lsmod  | grep -i hdmi
snd_soc_hdmi_codec     20480  2
snd_soc_rockchip_hdmi    16384  8
snd_soc_core          172032  6 snd_soc_hdmi_codec,snd_soc_rockchip_spdif,snd_soc_rockchip_multicodecs,snd_soc_rk817,snd_soc_rockchip_i2s,snd_soc_rockchip_hdmi
snd_pcm                94208  4 snd_soc_hdmi_codec,snd_soc_rockchip_spdif,snd_soc_core,snd_pcm_dmaengine
snd                    61440  24 snd_soc_hdmi_codec,snd_timer,snd_soc_core,snd_pcm
dw_hdmi_cec            16384  0
dw_hdmi_i2s_audio      16384  0
```

<details>
<summary>全モジュール</summary>

```
Module                  Size  Used by
rfcomm                 57344  4
algif_hash             16384  1
usb_f_ecm              20480  2
algif_skcipher         16384  1
u_ether                20480  1 usb_f_ecm
af_alg                 20480  6 algif_hash,algif_skcipher
bnep                   20480  2
vfat                   20480  2
fat                    65536  1 vfat
zstd                   16384  6
zstd_compress         167936  1 zstd
zram                   24576  1
midgard_kbase         552960  2
hci_uart               81920  0
snd_soc_rockchip_multicodecs    20480  2
pwm_fan                16384  0
btqca                  16384  1 hci_uart
btrtl                  16384  1 hci_uart
snd_soc_rk817          20480  1
btbcm                  16384  1 hci_uart
btintel                20480  1 hci_uart
bluetooth             471040  34 btrtl,btqca,btintel,hci_uart,btbcm,bnep,rfcomm
snd_soc_hdmi_codec     20480  2
snd_soc_rockchip_hdmi    16384  8
snd_soc_rockchip_i2s    16384  4
snd_soc_rockchip_spdif    16384  2
snd_soc_core          172032  6 snd_soc_hdmi_codec,snd_soc_rockchip_spdif,snd_soc_rockchip_multicodecs,snd_soc_rk817,snd_soc_rockchip_i2s,snd_soc_rockchip_hdmi
brcmfmac              233472  0
ecdh_generic           16384  2 bluetooth
snd_pcm_dmaengine      16384  1 snd_soc_core
brcmutil               16384  1 brcmfmac
snd_pcm                94208  4 snd_soc_hdmi_codec,snd_soc_rockchip_spdif,snd_soc_core,snd_pcm_dmaengine
ecc                    24576  1 ecdh_generic
at24                   20480  0
snd_timer              28672  1 snd_pcm
snd                    61440  24 snd_soc_hdmi_codec,snd_timer,snd_soc_core,snd_pcm
soundcore              16384  1 snd
ledtrig_timer          16384  0
ledtrig_pattern        16384  0
ledtrig_heartbeat      16384  0
ledtrig_default_on     16384  0
fuse                  106496  3
ip_tables              24576  0
x_tables               28672  1 ip_tables
ipv6                  413696  54
dw_hdmi_cec            16384  0
dw_hdmi_i2s_audio      16384  0

```
</details>