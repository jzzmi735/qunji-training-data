# 群迹智辨 - 训练数据集（qunji-training-data）

《群迹智辨——复杂电磁环境下无人机集群目标智能识别系统》训练数据集（数据扩充部分）。
对应提交包 `05-...-训练数据集` 与 `05-...-数据扩充说明.md`。

## 内容

| 目录 | 内容 | 说明 |
|---|---|---|
| official-converted/ | 官方 3 批转换后标准 NPZ（radar_*.npz + manifest.json） | 官方原始 .mat/.mp4 由组织方提供，不在此分发 |
| official-windows/ | 707 个 4s 窗口三折切分明细（fold-*.json） | 批次隔离，无泄漏 |
| expanded-ab-sim-512/ | AB 监督仿真 512 条（固定翼 A / 多旋翼 B，700s，域对齐） | `simulate-ab` 生成，seed 20260813 |
| expanded-typed-sim-600/ | 类型化仿真 600 条（drone/balloon/bird，1Hz，含跟踪丢失段） | `simulate-data` 生成，seed 20260813 |
| expanded-external-350/ | 外部开源 350 条（Open Radar Initiative，CC BY-NC 4.0） | uav 50 / vehicle 201 / person 52 / bicycle 47 |

## 复现

```powershell
python -m qunji simulate-ab --output expanded-ab-sim-512 --count 512 --seed 20260813
python -m qunji simulate-data --output expanded-typed-sim-600 --count 600 --seed 20260813
python -m qunji import-external-radar --input moving_target_dataset.npy --output expanded-external-350
```

全部语料确定性生成（seed 20260813），同命令同结果。
详细建模与结果见提交包测试报告 6.5-6.7 节、设计报告 3.5b 节。
