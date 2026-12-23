# DRFF-R2 多场景无人机射频信号数据集

[中文](#中文) · [English](#english)

## 中文

**[百度网盘下载 DRFF-R2](https://pan.baidu.com/s/1ajVl9OR-_QNTKdZ3PFLJtg?pwd=9999)**　提取码 `9999`　·　[ScienceDB 原始数据](https://doi.org/10.57760/sciencedb.36815)　·　[配套论文](https://doi.org/10.1038/s41597-026-08490-8)

DRFF-R2 收录了 **8 款 DJI 机型、26 架无人机**的实测射频信号。研究者既可以用它识别无人机型号，也可以研究如何通过射频指纹区分同一型号的不同个体，或判断无人机正在起飞、巡航还是降落。

据[数据集论文](https://www.nature.com/articles/s41597-026-08490-8)，原始数据约 **375 GB**，覆盖 **2.4 GHz 和 5.8 GHz** 两个频段。原始复数 I/Q 采样以 MATLAB `.mat` 文件保存。百度网盘是社区分享渠道，版本信息以 ScienceDB 为准。

### 按实验需求选择子集

打开分享后，进入 `DRFF-R2/DRFF-R2/` 即可按需下载。做飞行状态识别可先下载第 1 组，评估更换接收机或采集日期对识别效果的影响可从第 3 组开始。

| 子目录 | 采集场景 | 适合的研究任务 |
| --- | --- | --- |
| `dataset1-single_drone_states` | 单机起飞、上升、巡航、下降、降落等 | 飞行状态识别 |
| `dataset2-drone_mixed` | 多架无人机同时发射信号 | 混合信号分离与多机识别 |
| `dataset3-single_drone_hover` | 不同日期、接收机和高度下的单机悬停 | 射频指纹的跨日、跨接收机验证 |
| `dataset4-single_drone_dual_frequency` | 单机双频跳频 | 跳频条件下的无人机识别 |
| `dataset5-single_drone_inside_absorbent_cotton` | 用吸波材料包覆无人机，减少外界反射 | 分析环境反射对射频指纹的影响 |
| `dataset6-wifi_mixed` | 无人机信号与 Wi-Fi 信号混合 | 评估 Wi-Fi 干扰下的识别性能 |
| `dataset7-environment` | 采集无人机信号前记录的环境背景 | 估计背景噪声、校准信号功率 |

配套代码位于 `DRFF-R2/code/` 下的 `signal_collection/`（信号采集）和 `Technical_Validation/`（技术验证）。

### 读懂一条记录

以论文中的 `mavic3_1_Ascend_c17_u1_d2.mat` 为例，`mavic3_1` 表示第 1 架 Mavic 3，`Ascend` 表示上升，`u1` 和 `d2` 分别表示第 1 台接收机和第 2 个采集日。`c17` 是采集条件编号，具体含义需按子集查阅论文表 3。

文件中的 `RF0_I` 和 `RF0_Q` 分别保存同相和正交分量。`Fs` 是采样率，`CenterFrequency` 是中心频率，两者的单位均为 Hz。

### 来源与许可

原始数据由 **Haolin Zheng 和 Ning Gao** 于 2026 年在 [Science Data Bank](https://doi.org/10.57760/sciencedb.36815) 发布，采用 [知识共享署名 4.0 国际许可协议（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)。分享或改编数据时，请注明作者和来源、附上许可链接，并说明所做的修改。发表研究成果时，建议同时引用[原始数据集](https://doi.org/10.57760/sciencedb.36815)和[配套论文](https://doi.org/10.1038/s41597-026-08490-8)。

---

## English

**[Download DRFF-R2 from Baidu Netdisk](https://pan.baidu.com/s/1ajVl9OR-_QNTKdZ3PFLJtg?pwd=9999)** · Access code `9999` · [Original dataset on ScienceDB](https://doi.org/10.57760/sciencedb.36815) · [Paper](https://doi.org/10.1038/s41597-026-08490-8)

DRFF-R2 is a multi-scenario radio frequency (RF) dataset with recordings from **26 DJI drones across 8 models**. Researchers can use it to identify drone models, distinguish individual aircraft of the same model by their RF fingerprints, or recognize flight states such as takeoff, cruise, and landing.

The [dataset paper](https://www.nature.com/articles/s41597-026-08490-8) reports approximately **375 GB** of raw complex I/Q samples across the **2.4 GHz and 5.8 GHz** bands, stored in MATLAB `.mat` files. The Baidu Netdisk link is a community mirror. Check ScienceDB for release information.

### Choose a subset

Open `DRFF-R2/DRFF-R2/` in the shared folder to download individual subsets. Start with subset 1 for flight-state recognition or subset 3 to test whether a model generalizes across recording days and receivers.

| Subdirectory | Recording conditions | Research task |
| --- | --- | --- |
| `dataset1-single_drone_states` | Single drone taking off, ascending, cruising, descending, or landing | Recognize flight states |
| `dataset2-drone_mixed` | Multiple drones transmitting simultaneously | Separate signals and identify multiple drones |
| `dataset3-single_drone_hover` | Single drone hovering at different altitudes, recorded across days and receivers | Test RF fingerprint stability across days and receivers |
| `dataset4-single_drone_dual_frequency` | Single drone using dual-band frequency hopping | Identify drones under frequency hopping |
| `dataset5-single_drone_inside_absorbent_cotton` | Drone surrounded by RF-absorbing material to reduce reflections | Study how reflections affect RF fingerprints |
| `dataset6-wifi_mixed` | Drone signals mixed with Wi-Fi traffic | Measure recognition performance under Wi-Fi interference |
| `dataset7-environment` | Ambient RF signals recorded before drone measurements | Estimate background noise and calibrate signal power |

The accompanying code is under `DRFF-R2/code/`. The two folders are `signal_collection/` for data acquisition and `Technical_Validation/` for technical validation.

### Read a recording

In the paper’s example, `mavic3_1_Ascend_c17_u1_d2.mat` identifies the first Mavic 3 unit (`mavic3_1`) ascending (`Ascend`), recorded by receiver 1 (`u1`) on day 2 (`d2`). The condition code `c17` depends on the subset. See Table 3 in the paper for the mapping.

The `RF0_I` and `RF0_Q` fields contain the in-phase and quadrature components. The sampling rate (`Fs`) and center frequency (`CenterFrequency`) are both in Hz.

### Attribution and citation

The original dataset is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). When sharing or adapting the data, credit the creators, link to the source and license, and indicate any changes. Please cite both the dataset and the paper in research publications.

- **Dataset** — Haolin Zheng and Ning Gao (2026). [DRFF-R2: Multi-Scenario UAV Radio Frequency Signal Dataset](https://doi.org/10.57760/sciencedb.36815). Science Data Bank.
- **Paper** — Haolin Zheng, Ning Gao, Zhenghang Zhu, Zhijun Huang, Shi Jin, and Michail Matthaiou (2026). [A Multi-Scenario UAV RF Dataset with Real-World Acquisition and Signal Processing Benchmarking](https://doi.org/10.1038/s41597-026-08490-8). *Scientific Data*.
