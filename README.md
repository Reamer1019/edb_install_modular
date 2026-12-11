# edb_install_modular

將 EDB Postgres Advanced Server 的標準安裝程序改寫成模組化的互動式腳本。原本從頭到尾依序執行的安裝文件，拆成可以單獨執行、整章執行或一次全部執行的步驟，每個步驟對應原文件的一個小節，並記錄執行狀態。

## 背景

依安裝文件手動操作時，中途某一步出錯就得自己判斷要從哪裡重來，也很難確認哪些設定已經套用。本腳本讓每個步驟可以獨立重跑、記錄完成狀態，並能隨時比對系統目前的實際值與目標值。

## 適用範圍

- **作業系統**：RHEL 8 / 9（或 Rocky Linux、AlmaLinux 8 / 9），使用 systemd。
- **部署架構**：單機安裝，不含 HA、Streaming Replication 等叢集設定。SSH 金鑰交換只處理 Standby / Witness 主機的免密碼連線。
- **磁碟**：假設系統碟以外的實體硬碟都用於資料庫。LVM 邏輯磁區橫跨多顆硬碟的情況不在偵測範圍內。
- **套件來源**：作業系統套件透過 `dnf install` 安裝；EDB 套件使用離線 repo（步驟 6.1）。若作業系統套件也需離線安裝，可用步驟 5.4 建立本機 ISO repo。
- **安全性**：以「安裝結果可正常運作」為優先，防火牆全開、SELinux 停用，正式環境請依需求調整。

## 需求

- root 權限
- `bash`、`systemd`、`dnf` / `yum`、`firewalld`，以及 `lsblk`、`findmnt`、`awk` 等標準工具
- 執行 6.1 前需先準備好 EDB 離線 repo（設定檔中的 `REPO_DIR`）

## 快速開始

```bash
./edb_install_modular.sh            # 進入互動面板
./edb_install_modular.sh --run-all  # 依序執行全部步驟（五 → 六 → 七）
./edb_install_modular.sh 5.7        # 只執行單一步驟
./edb_install_modular.sh 5          # 執行整章
./edb_install_modular.sh --check    # 只比對系統目前的值與目標值
```

首次執行會在腳本所在目錄產生設定檔 `edb_install_modular.conf`（已存在則直接讀取）。修改設定不需要改程式碼。

- 執行紀錄：`edb_install_logs/`（每次執行一個檔案）
- 步驟狀態：`.edb_install_state`

## 互動面板

面板以表格列出各步驟目前的狀態（已完成、失敗、未執行）與上次執行時間，並提示建議的下一步。

| 輸入 | 說明 |
| --- | --- |
| 步驟代號（如 `5.7`） | 執行單一步驟 |
| `5` / `6` / `7` | 執行整章 |
| `A` | 全部依序執行 |
| `S` | 顯示適用範圍 |
| `T` | 顯示改動前後的參數對照 |
| `P` | 在面板中修改設定值 |
| `F` | 顯示已完成步驟的實際設定值 |
| `V` | 讀取系統目前的實際值並與目標值比對 |
| `C` | 顯示設定檔路徑 |
| `H` | 顯示各步驟的詳細說明 |
| `Q` | 離開 |

## 設定檔參數

| 參數 | 說明 |
| --- | --- |
| `NEED_ZH_LOCALE` | 是否需要 `zh_TW.UTF-8` locale（`yes` / `no`） |
| `EDB_VER` | 要安裝的 EDB 版本 |
| `REPO_DIR` | EDB 離線 repo 路徑（6.1） |
| `ISO_MOUNT_DIR` | 安裝 ISO 掛載路徑（5.4，預設 `/mnt`） |
| `MAX_CONNECTIONS`、`MAX_WORKER_PROCESSES`、`AUTOVACUUM_WORKER_SLOTS`、`MAX_WAL_SENDERS`、`MAX_FILES_PER_PROCESS` | 用於推算 ulimit（5.7）、sysctl（5.9）數值，並寫入 GUC（6.6） |
| `PGDATA_BASE` | 資料目錄根路徑 |
| `LISTEN_ADDRESSES`、`PORT`、`SHARED_BUFFERS`、`MAX_PREPARED_TRANSACTIONS`、`MAX_REPLICATION_SLOTS`、`HUGE_PAGES` | 寫入 `postgresql.auto.conf` 的 GUC |
| `SHARED_PRELOAD_LIBRARIES` | 額外要預載的函式庫。留空則沿用 initdb 產生的預設值；有填值時會與版本預設值合併去重後寫入 |
| `REMOTE_HOSTS` | Standby / Witness 主機清單（每行 `"IP 主機名稱"`），供 7.3 使用 |

## 步驟

### 五、作業系統設定

| 代號 | 步驟 | 備註 |
| --- | --- | --- |
| 5.1 | 檢查 `PGDATA_BASE` 是否為獨立掛載的磁碟 | |
| 5.2 | 停用 SELinux | |
| 5.3 | 開放防火牆 | |
| 5.4 | 建立本機 ISO repo | 選用；互動模式會詢問，非互動模式略過 |
| 5.5 | 安裝必要套件 | 需先有套件來源，因此排在 5.4 之後 |
| 5.6 | 確認套件來源可用 | |
| 5.7 | ulimit（NOFILE / NPROC） | |
| 5.8 | Core dump 設定 | 5.8～5.10 共用 `/etc/sysctl.d/80-edb-postgres.conf` |
| 5.9 | sysctl：overcommit 與 dirty memory | |
| 5.10 | Hugepage 設定（估計值） | 精確值於 7.1 校正 |
| 5.11 | I/O scheduler 與 readahead | 5.11、5.12 共用 `edb-os-tuning.service` |
| 5.12 | CPU governor 設定 | |
| 5.13 | `PGDATA_BASE` 的 atime 設定 | |

### 六、EDB 安裝

| 代號 | 步驟 |
| --- | --- |
| 6.1 | 從離線 repo 安裝 EDB 套件 |
| 6.2 | 建立目錄（含 WAL 目錄的 noatime） |
| 6.3 | 複製並修改 systemd unit file |
| 6.4 | 設定 initdb 參數 |
| 6.5 | 執行 initdb |
| 6.6 | 寫入 GUC |

6.2 之後的步驟有先後相依，各步驟執行前會檢查前置條件，不符合時回報 `[CRIT]` 並中止。其中 initdb（6.5）只能在空目錄執行，因此必須先 initdb、再寫入 GUC（6.6）。

### 七、安裝後的作業系統設定

| 代號 | 步驟 |
| --- | --- |
| 7.1 | 精確設定 Hugepage（校正 5.10 的估計值） |
| 7.2 | 調整 core dump 權限 |
| 7.3 | 與 Standby / Witness 交換 SSH 金鑰 |

## 設計重點

- **狀態追蹤**：每個步驟執行後記錄完成時間與結果，面板依此顯示狀態並提示下一步。
- **冪等、不受執行順序影響**：多個步驟共用同一個設定檔時（5.8～5.10、5.11～5.12），各自只以標記區塊寫入自己的內容，不覆寫整個檔案。因此可以重複執行，也可以不依順序執行，結果都一致。
- **選用步驟不阻塞流程**：5.4 只有離線環境需要，非互動模式會自動略過。

## 授權

[MIT](./LICENSE)
