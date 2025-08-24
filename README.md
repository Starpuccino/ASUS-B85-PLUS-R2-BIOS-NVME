# 华硕 B85-PLUS-R2 主板 NVMe 启动 BIOS 项目 / ASUS B85-PLUS-R2 NVMe Boot BIOS Project

## 项目简介 / Project Introduction

本项目为华硕 B85-PLUS-R2 主板提供了支持 NVMe 固态硬盘启动的 BIOS 固件。通过刷写本项目提供的 BIOS，用户可以让主板支持从 NVMe SSD 启动系统。

This project provides BIOS firmware for the ASUS B85-PLUS-R2 motherboard to support booting from NVMe SSDs. By flashing the BIOS provided in this project, users can enable NVMe boot support on their motherboard.

## 使用方法 / Usage Instructions

### 中文说明

1. 下载并安装安装 `ASUS AI Suite 3` https://www.asus.com.cn/supportonly/b85-plus%20r2.0/helpdesk。
2. 打开 AI Suite 3，运行 EZ Update 工具。
3. 点击“导入”选择 `bios/B85-PLUS-R2-ASUS-0504.CAP`，但**不要立即点击刷写**。
4. 将 `bios/B85-PLUS-R2-ASUS-0504-NVME.CAP` 重命名为 `B85-PLUS-R2-ASUS-0504.CAP`（去掉 -NVME 后缀），替换掉刚才导入的原厂 BIOS 文件。
5. 回到 EZ Update，点击“刷写”按钮，等待刷写完成。
6. 刷写完成后，主板即可支持 NVMe 启动。
5. 将 `bios/B85-PLUS-R2-ASUS-0504-NVME.CAP` 重命名为 `B85-PLUS-R2-ASUS-0504.CAP`（去掉 -NVME 后缀），替换掉刚才导入的原厂 BIOS 文件。
6. 回到 EZ Update，点击“刷写”按钮，等待刷写完成。
7. 刷写完成后，主板即可支持 NVMe 启动。

### English Instructions

1. Download and install `ASUS AI Suite 3` https://www.asus.com/supportonly/b85-plus%20r2.0/helpdesk_download.
2. Open AI Suite 3 and run the EZ Update tool.
3. Click "Import" and select `bios/B85-PLUS-R2-ASUS-0504.CAP`, but **do not click flash yet**.
4. Rename `bios/B85-PLUS-R2-ASUS-0504-NVME.CAP` to `B85-PLUS-R2-ASUS-0504.CAP` (remove the -NVME suffix) and replace the original BIOS file you just imported.
5. Go back to EZ Update and click the "Flash" button. Wait for the process to complete.
6. After flashing, your motherboard will support NVMe boot.
5. Rename `bios/B85-PLUS-R2-ASUS-0504-NVME.CAP` to `B85-PLUS-R2-ASUS-0504.CAP` (remove the -NVME suffix) and replace the original BIOS file you just imported.
6. Go back to EZ Update and click the "Flash" button. Wait for the process to complete.
7. After flashing, your motherboard will support NVMe boot.

## 视频教程 & DIY 你的 BIOS / Video Tutorials & DIY Your BIOS

- [Bilibili 视频教程 1](https://www.bilibili.com/video/BV13g4y157ww){:target="\_blank"}
- [Bilibili 视频教程 2](https://www.bilibili.com/video/BV1724y1b7hR){:target="\_blank"}
- [Bilibili 经验帖](https://www.bilibili.com/opus/803249035723931687){:target="\_blank"}
- [YouTube 教程](https://www.youtube.com/watch?v=sxX0RtX5e6g){:target="\_blank"}

## 注意事项 / Notes

* 刷写 BIOS 有风险，请确保操作前已备份原 BIOS。
* 刷写过程中请勿断电或重启电脑。
* 本项目仅适用于华硕 B85-PLUS-R2 主板。
* 不同版本 BIOS 之间升级或降级可能存在兼容性问题，建议在操作前查阅主板厂商官方文档，确保所用 BIOS 版本适配自身硬件，避免主板变砖等风险。

* Flashing BIOS is risky. Please back up your original BIOS before proceeding.
* Do not power off or restart the computer during the flashing process.
* This project is only for ASUS B85-PLUS-R2 motherboards.
* Upgrading or downgrading between different BIOS versions may cause compatibility issues. Please consult your motherboard manufacturer's official documentation before proceeding to ensure the BIOS version is suitable for your hardware and to avoid bricking your board.
- This project is only for ASUS B85-PLUS-R2 motherboards.
