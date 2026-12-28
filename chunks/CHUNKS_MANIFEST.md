# CHUNKS_MANIFEST · givegpt.rar · base64 分块（8 块）

**目标文件**：`givegpt.rar`，46936 字节，SHA-256 `29ba88b59b6cd8282cee4f5369654ccc9543af13ce7b2fedd7f0e65cf5b54d35`。
**拼法**：按 part01 → part08 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 62584 个字符的 base64 串；`base64.b64decode(...)` 后应为 46936 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `5fc43f06b59b7b3f00dc9353155d187f4aaf4377d0305f8e78bc2e195a77fc58` | 6000 | `8378000769514ca7ebe188ed3c11e9d0ccf56fb9ac2bb13842388b9d10be8f99` |
| `part02.txt` | 8000 | `642476e299815fdd6410e8eee2d2855c9012faaff84f2a0493f4c49be12340b7` | 6000 | `824bab4f5a9d6250f077eaa9297277ab8538973900ca1c0e748c7c78c079c4b2` |
| `part03.txt` | 8000 | `dba50408519d3a0cbccfdfee90a02e3ccb6444d1ff9aa62f111f599894c550dc` | 6000 | `e01047da232ecee4d3013cff45829cd8fcd014a21b64fc72e429eb47cf68c571` |
| `part04.txt` | 8000 | `49b29985a4b1d9d0c3659152a30271fce4e35d81ae7f567afedc87662ea2066e` | 6000 | `47fef7cf8a09deeb9429af39aff50181f88b904d582216807325b9eed01ae8f2` |
| `part05.txt` | 8000 | `07f8ea3784f66dc06a9c1ef12f407703bdb5b6d4fbd560acf95fb5c8ac8279cc` | 6000 | `0b0d061bf0a114834c6d7dad3df9956d1f9f64744afca79c24c934ac073a503e` |
| `part06.txt` | 8000 | `02a679126f1a11968d48725b078527423ded988825a06fa212d76c1d8f0ae71a` | 6000 | `25ebb9ec2e1f40dc35a19c63f8f55795138513d4b56b29415a7ec911fc517074` |
| `part07.txt` | 8000 | `d889e93adbba0d378a0ed3d748883e2f21b470f70781fdad5de57debd51f70d1` | 6000 | `bbc2741fb5f2f8d9e187dbdc23d0b1b5bffb42240e8bfd9ad43c5987c5ff7cc2` |
| `part08.txt` | 6584 | `7091b63760bb22e0917da3705ed32853f858ba9e1c902afc15c3138c159617b0` | 4936 | `a0e171066788fc867157e86d98e482bed930800a3ab87233bd5e5dc5bc16b365` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "5fc43f06b59b7b3f00dc9353155d187f4aaf4377d0305f8e78bc2e195a77fc58", "decoded_bytes": 6000, "decoded_sha256": "8378000769514ca7ebe188ed3c11e9d0ccf56fb9ac2bb13842388b9d10be8f99"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "642476e299815fdd6410e8eee2d2855c9012faaff84f2a0493f4c49be12340b7", "decoded_bytes": 6000, "decoded_sha256": "824bab4f5a9d6250f077eaa9297277ab8538973900ca1c0e748c7c78c079c4b2"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "dba50408519d3a0cbccfdfee90a02e3ccb6444d1ff9aa62f111f599894c550dc", "decoded_bytes": 6000, "decoded_sha256": "e01047da232ecee4d3013cff45829cd8fcd014a21b64fc72e429eb47cf68c571"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "49b29985a4b1d9d0c3659152a30271fce4e35d81ae7f567afedc87662ea2066e", "decoded_bytes": 6000, "decoded_sha256": "47fef7cf8a09deeb9429af39aff50181f88b904d582216807325b9eed01ae8f2"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "07f8ea3784f66dc06a9c1ef12f407703bdb5b6d4fbd560acf95fb5c8ac8279cc", "decoded_bytes": 6000, "decoded_sha256": "0b0d061bf0a114834c6d7dad3df9956d1f9f64744afca79c24c934ac073a503e"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "02a679126f1a11968d48725b078527423ded988825a06fa212d76c1d8f0ae71a", "decoded_bytes": 6000, "decoded_sha256": "25ebb9ec2e1f40dc35a19c63f8f55795138513d4b56b29415a7ec911fc517074"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "d889e93adbba0d378a0ed3d748883e2f21b470f70781fdad5de57debd51f70d1", "decoded_bytes": 6000, "decoded_sha256": "bbc2741fb5f2f8d9e187dbdc23d0b1b5bffb42240e8bfd9ad43c5987c5ff7cc2"}, {"part": "part08.txt", "chars": 6584, "text_sha256": "7091b63760bb22e0917da3705ed32853f858ba9e1c902afc15c3138c159617b0", "decoded_bytes": 4936, "decoded_sha256": "a0e171066788fc867157e86d98e482bed930800a3ab87233bd5e5dc5bc16b365"}]
```

