
# 男性のIQ分散がもたらす乖離についての検討・IQ175までの上側テール比率

以下は、男女のIQ分布における分散の性差（Greater Male Variability）を定量的に検討したものです。心理学・精神測定学の文献で広く支持される知見（男性の標準偏差が女性より概ね5〜15%大きい）に基づき、3つのモデルケースを設定して上側テール比率（tail ratio）を計算しました。

・Case 1 -> 分散差がやや大きめのパラメータ（文献の上限寄り）  
平均100、男性σ=16、女性σ=14

・Case 2 -> 約10%のSD差（文献で最も典型的・中間的な値として推奨）  
平均100、男性σ=15.5、女性σ=14.1

・Case 3 -> 小さな男性平均優位を加味した現実寄りケース  
男性平均102・σ=15.5、女性平均100・σ=14.5

これらは正規分布を仮定した理論的・シミュレーション的な推定値です。実際のIQデータではテストの種類・年齢・文化・時代により数値が変動し、また極端テールでは正規近似の限界もあります。集団レベルの統計的傾向を示すものであり、個人の能力を予測・判断するものではありません。参考資料としてご活用ください。

---

Case 1（σ差大め）

| IQ閾値 | 男性確率     | 女性確率     | 比率 (M/F) |
|--------|--------------|--------------|------------|
| >130   | 3.04×10⁻²   | 1.61×10⁻²   | 1.89   |
| >140   | 6.21×10⁻³   | 2.14×10⁻³   | 2.91   |
| >145   | 2.46×10⁻³   | 6.54×10⁻⁴   | 3.76   |
| >150   | 8.89×10⁻⁴   | 1.78×10⁻⁴   | 5.01   |
| >160   | 8.84×10⁻⁵   | 9.11×10⁻⁶   | 9.71   |
| >170   | 6.07×10⁻⁶   | 2.87×10⁻⁷   | 21.18  |
| >175   | 1.38×10⁻⁶   | 4.23×10⁻⁸   | 32.71  |

Case 2（現実的SD差）

| IQ閾値 | 男性確率     | 女性確率     | 比率 (M/F) |
|--------|--------------|--------------|------------|
| >130   | 2.65×10⁻²   | 1.67×10⁻²   | 1.59   |
| >140   | 4.93×10⁻³   | 2.28×10⁻³   | 2.16   |
| >145   | 1.85×10⁻³   | 7.08×10⁻⁴   | 2.61   |
| >150   | 6.28×10⁻⁴   | 1.95×10⁻⁴   | 3.21   |
| >160   | 5.42×10⁻⁵   | 1.04×10⁻⁵   | 5.19   |
| >170   | 3.15×10⁻⁶   | 3.44×10⁻⁷   | 9.15   |
| >175   | 6.53×10⁻⁷   | 5.21×10⁻⁸   | 12.54  |

Case 3（平均差+SD差）

| IQ閾値 | 男性確率     | 女性確率     | 比率 (M/F) |
|--------|--------------|--------------|------------|
| >130   | 3.54×10⁻²   | 1.93×10⁻²   | 1.84   |
| >140   | 7.11×10⁻³   | 2.90×10⁻³   | 2.45   |
| >145   | 2.77×10⁻³   | 9.56×10⁻⁴   | 2.89   |
| >150   | 9.78×10⁻⁴   | 2.82×10⁻⁴   | 3.47   |
| >160   | 9.13×10⁻⁵   | 1.75×10⁻⁵   | 5.21   |
| >170   | 5.74×10⁻⁶   | 6.91×10⁻⁷   | 8.31   |
| >175   | 1.24×10⁻⁶   | 1.16×10⁻⁷   | 10.74  |


# Greater Male Variability in IQ: Upper Tail Ratio Analysis up to IQ 175

This is a technical note that quantitatively examines the sex difference in variance in IQ distributions (Greater Male Variability). Based on findings widely supported in the psychological and psychometric literature — that the standard deviation for males is generally 5–15% larger than for females — we calculated upper tail ratios under three model scenarios.

- **Case 1**: Parameters with a relatively large variance difference (closer to the upper end of values reported in the literature)  
  Mean = 100, Male SD = 16, Female SD = 14

- **Case 2**: Approximately 10% SD difference (the most typical and intermediate value recommended in the literature)  
  Mean = 100, Male SD = 15.5, Female SD = 14.1

- **Case 3**: A more realistic scenario that also incorporates a small male mean advantage  
  Male: Mean = 102, SD = 15.5  
  Female: Mean = 100, SD = 14.5

For each case, we provide detailed parameter definitions, literature-based rationale, and notes under “Case Notes,” along with estimated upper tail probabilities and male-to-female ratios from IQ 130 to 175 under “Results.”

These values are **theoretical estimates** derived from normal distribution assumptions and simulations. Actual IQ data can vary depending on the type of test, age group, culture, and historical period. In the extreme tails, the normal approximation also has limitations. The results represent **group-level statistical tendencies** and should not be used to predict or judge individual abilities. Please use this material for reference purposes only.

## Case Notes

Each case is defined with the following parameters and rationale:

- **Case 1**: Uses a relatively large male–female SD difference (closer to the upper range found in the literature).
- **Case 2**: Uses an approximately 10% SD difference, which is considered the most representative value in psychometric research.
- **Case 3**: Incorporates both a modest male mean advantage (+2 points) and an SD difference, making it closer to some real-world observations.

## Results

### Case 1 (Larger SD difference)

| IQ Threshold | Male Probability | Female Probability | Ratio (M/F) |
|--------------|------------------|--------------------|-------------|
| >130         | 3.04×10⁻²        | 1.61×10⁻²          | 1.89        |
| >140         | 6.21×10⁻³        | 2.14×10⁻³          | 2.91        |
| >145         | 2.46×10⁻³        | 6.54×10⁻⁴          | 3.76        |
| >150         | 8.89×10⁻⁴        | 1.78×10⁻⁴          | 5.01        |
| >160         | 8.84×10⁻⁵        | 9.11×10⁻⁶          | 9.71        |
| >170         | 6.07×10⁻⁶        | 2.87×10⁻⁷          | 21.18       |
| >175         | 1.38×10⁻⁶        | 4.23×10⁻⁸          | 32.71       |

### Case 2 (Realistic SD difference)

| IQ Threshold | Male Probability | Female Probability | Ratio (M/F) |
|--------------|------------------|--------------------|-------------|
| >130         | 2.65×10⁻²        | 1.67×10⁻²          | 1.59        |
| >140         | 4.93×10⁻³        | 2.28×10⁻³          | 2.16        |
| >145         | 1.85×10⁻³        | 7.08×10⁻⁴          | 2.61        |
| >150         | 6.28×10⁻⁴        | 1.95×10⁻⁴          | 3.21        |
| >160         | 5.42×10⁻⁵        | 1.04×10⁻⁵          | 5.19        |
| >170         | 3.15×10⁻⁶        | 3.44×10⁻⁷          | 9.15        |
| >175         | 6.53×10⁻⁷        | 5.21×10⁻⁸          | 12.54       |

### Case 3 (Mean difference + SD difference)

| IQ Threshold | Male Probability | Female Probability | Ratio (M/F) |
|--------------|------------------|--------------------|-------------|
| >130         | 3.54×10⁻²        | 1.93×10⁻²          | 1.84        |
| >140         | 7.11×10⁻³        | 2.90×10⁻³          | 2.45        |
| >145         | 2.77×10⁻³        | 9.56×10⁻⁴          | 2.89        |
| >150         | 9.78×10⁻⁴        | 2.82×10⁻⁴          | 3.47        |
| >160         | 9.13×10⁻⁵        | 1.75×10⁻⁵          | 5.21        |
| >170         | 5.74×10⁻⁶        | 6.91×10⁻⁷          | 8.31        |
| >175         | 1.24×10⁻⁶        | 1.16×10⁻⁷          | 10.74       |

# Citation

If you use or refer to this note, please cite it as follows:

```
@misc{iq_tail_ratio_2026,
  author       = {Aesthetic Vulpes},
  title        = {Greater Male Variability in IQ: Upper Tail Ratio Analysis up to IQ 175},
  year         = {2026},
  howpublished = {GitHub repository},
  url          = {https://github.com/didvc/iq},
  note         = {Theoretical simulation based on normal distribution assumptions. Group-level statistics only. This is a technical note, not software.}
}
```

<!-- BEGIN gh-mutual-linking -->

---

### Related projects

- [**rpm-iq-exam**](https://github.com/didvc/rpm-iq-exam) — Free online IQ test based on Raven's Progressive Matrices with React and TypeScript. Cognitive assessment tool for pattern recognition and logical reasoning.
<!-- END gh-mutual-linking -->