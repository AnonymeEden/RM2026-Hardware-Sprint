# Day 5：LDO

时间：1.5 h
目标：反馈分压、dropout、耗散/结温、负载瞬态。

## 电路文件

- ldo.asc：可调 LDO（LT1963A，Vref≈1.21 V）或行为模型（Vref=1.2 V）；V1=12 V，R1=31.6 kΩ，R2=10 kΩ，Cout=10 µF，负载 PULSE(0.1 1 5m 1u 1u 10m 20m)，.tran 0 20m

## 步骤

1. 查 datasheet：Vref、dropout、θJA。
2. 目标 5 V，Vref=1.2 V：R1/R2=5/1.2−1=3.167；取 R2=10 kΩ，R1=31.6 kΩ（或 30 kΩ，Vout≈4.8 V）。算完再 Run。
3. 负载阶跃 0.1 A→1 A：看 Vout 下陷；加 10 µF/100 µF 输出电容，比较。
4. Vin 12 V→5.5/5.0/4.5 V：找 dropout，记录 Vout 开始掉的 Vin。
5. 算耗散：P=(Vin−Vout)×I。12 V→5 V/1 A=7 W；θJA=50°C/W → ΔT=350°C。

## 交付

- Vout 计算 vs 仿真（至少一个点）。
- dropout 截图。
- 耗散/结温估算。
- 一句话：什么时候必须用 Buck。

## 自检

- [ ] 会算反馈电阻
- [ ] 知道 dropout 是什么
- [ ] 会算 P 和 Tj
- [ ] 能解释负载瞬态下陷

## 常见坑

- 忘了 Vref 是 1.2 V，不是 0.6 V；按 datasheet 来。
- 只算电压，不算热；7 W 在 SOT-23 里会炸。
- 负载阶跃的上升时间太慢，看不到下陷；用 1 µs 级。

## 对应标准

完成标准 1（LDO 任务）；口述会问“为什么不用 LDO 从 24 V 降到 5 V”。
