# Does Navigation Fine-Tuning Increase Ego-Motion Decodability in VLA Hidden States?

**English** | [中文](#中文)

Wenjun Cheng, Behrad Rabiei, Yue Hu, Yulun Tian — University of Michigan, Ann Arbor

[![paper](preview.png)](paper.pdf)

📄 **[Read the paper (PDF)](paper.pdf)**

- Compares Qwen3-VL-2B-Instruct with a navigation-finetuned variant on pairwise ego-motion estimation.
- 81,900 image pairs from BEHAVIOR-1K and 12,325 from ScanNet++.
- Text prompting is near chance; linear probes on frozen hidden states show navigation fine-tuning raises motion-class accuracy from 0.79 to 0.84 and improves turning-angle and distance regression.

---

## 中文

**《导航微调是否提升了 VLA 隐藏状态中自运动的可解码性？》**

📄 **[阅读论文 (PDF)](paper.pdf)**

- 在成对自运动估计任务上，比较 Qwen3-VL-2B-Instruct 与其导航微调版本。
- 使用 BEHAVIOR-1K 的 81,900 对图像和 ScanNet++ 的 12,325 对图像。
- 直接用文本提问接近随机水平；但在冻结隐藏状态上做线性探针，导航微调将运动类别准确率从 0.79 提升到 0.84，并改善了转角与位移距离的回归。
