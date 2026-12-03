# MacroPlacement（不含已另存的 testcase 與 enablement）

`no-datasets` 分支是 [TILOS-AI-Institute/MacroPlacement](https://github.com/TILOS-AI-Institute/MacroPlacement) commit `20eddb6`（2026-01-05）的快照，拿掉了下面這些已經放在其他 repo 的路徑：

| 拿掉的路徑 | 放在哪個 repo |
|---|---|
| `Testcases/ariane133`、`Testcases/ariane136`、`Flows/*/ariane133`、`Flows/*/ariane136` | [Ariane](https://github.com/chihyu-wang-tsmc/Ariane) |
| `Testcases/bp_quad`、`Flows/*/bp_quad` | [BlackParrot](https://github.com/chihyu-wang-tsmc/BlackParrot) |
| `Testcases/mempool`、`Flows/*/mempool_tile`、`Flows/*/mempool_group` | [MemPool](https://github.com/chihyu-wang-tsmc/MemPool) |
| `CodeElements/FormatTranslators/test/CTAriane`、`CodeElements/Plc_client/test/ariane` | [CT-Ariane](https://github.com/chihyu-wang-tsmc/CT-Ariane) |
| `Enablements/`、`Flows/util`、`Flows/scripts`、`Flows/figures` | [Enablements_FlowUtils](https://github.com/chihyu-wang-tsmc/Enablements_FlowUtils) |

## 下載

```bash
git clone --depth 1 --single-branch -b no-datasets https://github.com/chihyu-wang-tsmc/MacroPlacement.git
```

一定要加 `--single-branch -b no-datasets`，不然會抓到 `main`，也就是含全部 dataset 的完整 repo。

## 組回完整 repo

上表五個 repo 裡的檔案都放在 `MacroPlacement/` 底下，路徑和原 repo 一樣。把它們 `MacroPlacement/` 裡的內容複製到這個 repo 的根目錄，就能組回完整的 MacroPlacement。

## 授權

MacroPlacement 採 BSD 3-Clause 授權（見 `LICENSE`）；各設計的 RTL 保留原專案的授權。
