# CUDA-Q Academic 中文入門完整版

本專案整理自 NVIDIA 官方課程 [CUDA-Q Academic](https://github.com/NVIDIA/cuda-q-academic) 的 `quick-start-to-quantum` 單元，改寫為繁體中文入門完整版（涵蓋原課所有段落、程式碼與練習，並補上中文註解、生活類比與進階折疊區塊）。

## 課程目錄（Quick Start to Quantum）

| 課次 | 主題 | Notebook |
|---|---|---|
| 第一課 | 從一個量子位元開始 | [01_CUDA-Q_Lab1_入門完整版.ipynb](quick-start-to-quantum/01_CUDA-Q_Lab1_入門完整版.ipynb) |
| 第二課 | 多個量子位元與糾纏 | [02_CUDA-Q_Lab2_入門完整版.ipynb](quick-start-to-quantum/02_CUDA-Q_Lab2_入門完整版.ipynb) |
| 第三課 | 第一個變分量子程式 | [03_CUDA-Q_Lab3_入門完整版.ipynb](quick-start-to-quantum/03_CUDA-Q_Lab3_入門完整版.ipynb) |
| 第四課 | 第一個混合變分程式 | [04_CUDA-Q_Lab4_入門完整版.ipynb](quick-start-to-quantum/04_CUDA-Q_Lab4_入門完整版.ipynb) |

## 使用說明

- 每個 `.ipynb` 皆已內嵌所有插圖與實跑輸出（使用 CUDA-Q 0.17.0、`qpp-cpu` 模擬器），下載後可直接在 JupyterLab、VS Code 或 Google Colab 開啟閱讀與執行。
- 若直接在 GitHub 網頁預覽時，部分內嵌圖片受 GitHub 安全政策限制未顯示，建議下載檔案後於本機 Jupyter / VS Code 或 Colab 開啟。

## 零線代版（Quick Start to Quantum）

`quick-start-to-quantum-zero-la/` 是同一套 Lab 1–4 的另一個版本，寫給國高中生或線性代數基礎不好的讀者。向量、矩陣、複數與張量積都在用到之前從零講起，並保留原課的所有段落、程式、圖片與練習；較難的內容放在「進階（可跳過）」。

| 課次 | Notebook |
|---|---|
| 第一課 | [01_CUDA-Q_Lab1_零線代版.ipynb](quick-start-to-quantum-zero-la/01_CUDA-Q_Lab1_零線代版.ipynb) |
| 第二課 | [02_CUDA-Q_Lab2_零線代版.ipynb](quick-start-to-quantum-zero-la/02_CUDA-Q_Lab2_零線代版.ipynb) |
| 第三課 | [03_CUDA-Q_Lab3_零線代版.ipynb](quick-start-to-quantum-zero-la/03_CUDA-Q_Lab3_零線代版.ipynb) |
| 第四課 | [04_CUDA-Q_Lab4_零線代版.ipynb](quick-start-to-quantum-zero-la/04_CUDA-Q_Lab4_零線代版.ipynb) |

製作方式：由外部主筆模型撰寫初稿，第一輪由兩個不同模型各自獨立審稿，主筆裁決並修正，再由另一個全新工作階段做最後複審，主筆再依複審意見裁決並修正。各 notebook 已內嵌插圖與實跑輸出（CUDA-Q 0.17.0、`qpp-cpu`），並在最後附上版本說明，列出實際使用的模型。
