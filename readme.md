# ALTRDF

This is the source code for the paper **"ALTRDF"**.

## Code Availability

All source code will be made publicly available after the paper is accepted.



## About the Datasets

We evaluate ALTRDF on four widely used CSVD datasets:

- **FFmpeg**, a multimedia processing project for audio/video encoding, decoding, and format conversion.
- **LibPNG**, a library for processing PNG image files.
- **LibTIFF**, a library for processing TIFF image files.
- **VLC**, a cross-platform multimedia player and framework.

The original datasets can be downloaded from [TransferRepresentationLearning](https://github.com/DanielLin1986/TransferRepresentationLearning).

The data should be processed into text files, where each line follows the format below:

```text
label<SPLIT>source code<SPLIT>expert metrics
```

**Notes:**

- `<SPLIT>` is the separator between the label, source code, and expert metrics.
- `label` indicates whether the program module is vulnerable or non-vulnerable.
- `source code` is the function-level code snippet.
- `expert metrics` should contain numerical software metrics extracted from the source code.
- Semantic metrics are generated from the source code using CodeBERT during feature extraction.



## Results

ALTRDF achieves an average AUC of `0.848` across 12 cross-project scenarios. Compared with six representative baseline methods, ALTRDF improves the average AUC by `3.9%` to `27.1%`.

## References

[1] Z. Cai, Y. Cai, X. Chen, G. Lu, W. Pei, J. Zhao, CSVD-TF: Cross-project software vulnerability detection with TrAdaBoost by fusing expert metrics and semantic metrics, Journal of Systems and Software 213 (2024) 112038.

[2] Z. Yuan, X. Chen, J. Zhang, W. Zeng, CSVD-AES: Cross-project software vulnerability detection based on active learning with metric fusion, Information and Software Technology (2026) 108015.

[3] M. Fu, C. Tantithamthavorn, LineVul: A transformer-based line-level vulnerability prediction, in: 2022 IEEE/ACM 19th International Conference on Mining Software Repositories (MSR), 2022, pp. 608-620.

[4] M. Zhou, Z. Feng, Deep forest, National Science Review 6 (1) (2019) 74-86.

[5] Z. Feng, D. Guo, D. Tang, N. Duan, X. Feng, M. Gong, L. Shou, B. Qin, T. Liu, D. Jiang, M. Zhou, CodeBERT: A pre-trained model for programming and natural languages, in: Findings of EMNLP, 2020, pp. 1536-1547.
