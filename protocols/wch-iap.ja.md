<a id="wch-iap"></a>

# WCH IAP(EVT 同梱の app 内 bootloader)— UART / USB からの書込 protocol

状態: **attested(WCH 公式 EVT ソースから転記。シリーズは §2 の表。実装可)**。自前 capture は未 → `verified` 化には WCHMcuIAP_WinAPP.exe の実 capture が要る。層は L3(IAP protocol)+ L4(target 側 flash 手順)。

WCH の各シリーズ EVT に入っている `IAP/`(`USB_UART` / `UART_USB_IAP` / `USART_IAP`)は、**ユーザーが自分で焼く bootloader**(IAP)と、それに対応した APP の 2 プロジェクト構成。一度 IAP を焼けば、以後は WCH-Link 無しで UART または USB から APP を更新できる。factory ISP([pc-to-device-isp.ja.md](pc-to-device-isp.ja.md)、`0xAx` 系)とは**全くの別 protocol**。host 側は EVT 同梱の `WCHMcuIAP_WinAPP.exe`(Windows)のみで、他 OS の実装は存在しない — 本書はそれを書けるようにするための仕様。

<a id="generations"></a>

## 0. 世代(ここを混ぜると実装が壊れる)

同じ `0x80..0x84` のコマンドでも、**IAP の置き場・entry フラグの極性・UART sync・USB ID が世代で違う**。

| 世代 | シリーズ | IAP の置き場 | APP の配置 | CheckNum の意味 | UART sync | USB |
|---|---|---|---|---|---|---|
| **A: BOOT 領域常駐** | V003 / V00X(V006 系) | **BOOT 領域**(V003: 1,920 B @`0x1FFFF000`、V00X: 3,328 B @`0x1FFF0000`)。link は `ORIGIN=0` | **`0x08000000` から user flash 全部** | **「APP が有効」**の印(あれば APP へ) | `AA 55` | 無し(UART のみ) |
| **B: user flash 先頭(V4 系)** | V20x / V205 / V307 / V407 / X035 / X315 / L103 / M030 / H417 | user flash 先頭 `0x08000000`〜(20 KB、H417 は 24 KB) | **`0x08005000`**(H417 `0x08006000`)。APP の ld は `ORIGIN=0x00005000` | **「IAP に留まれ」**の要求(あれば IAP に留まる)| `AA 55` | `1A86:55E0`(vendor bulk) |
| **C: 旧式** | V103 | user flash 先頭 | `0x08005000` | **フラグ無し**(pin のみ) | **`57 AB`** | **`4348:55E0`**(CH372 driver 要) |

**極性が A と B で逆**なのが最大の罠。A では END が CheckNum を**書き**、APP からの JUMP_IAP が CheckNum を**消す**。B では END が CheckNum を**消し**、APP からの JUMP_IAP が CheckNum を**書く**。

<a id="entry"></a>

## 1. entry(IAP に留まるか APP へ行くか)

IAP 起動直後の判定。`UPGRADE_MODE` で command 方式 / IO 方式を選ぶ(既定 command)。

```
世代 A(V003 / V00X):
    if (*(u32*)FLASH_Base != 0xFFFFFFFF && *(u32*)CalAddr == CheckNum) → APP
    else → IAP に留まる
世代 B(V4 系):
    if (*(u32*)FLASH_Base != 0xFFFFFFFF && *(u32*)CalAddr != CheckNum) → APP
    else → IAP に留まる
世代 C(V103)/ IO 方式:
    if (Pxn が LOW(GND)) → APP      ※ 内部 pull-up。浮かせば IAP、GND で APP
    else → IAP に留まる
```

- 世代 B の「APP 未書込」の比較値は family の消去後の読み出し値: V20x / V307 / V407 / X315 / H417 の EVT は `*(u32*)FLASH_Base != 0xe339e339`、V205 / X035 / L103 / M030 は `!= 0xFFFFFFFF`(V003 / V00X も `0xFFFFFFFF`)。値は RM の明文と実機の debug 読みの両方と一致する([pc-to-link §6](pc-to-link.ja.md#flash-controller))。上のコードの `0xFFFFFFFF` は A 系統の family での値。(EVT 転記、attested)
- `FLASH_Base` の先頭 word が消去後の値(APP 未書込)なら常に IAP。
- `CheckNum = 0x5AA55AA5`。`CalAddr` は **user flash 最終 page の最後の word**(下表)。APP はこの page を使わないこと。
- IO 方式の pin: **PA0**(V4 系・V103、13 例)、**PC0**(V003 / V00X)、**PB4**(M030)。10 回読んで 7 回以上 LOW なら APP。
- **APP から IAP へ戻る**: APP が `CMD_JUMP_IAP`(`0x84`)を受けたら、世代 A は `CalAddr` の page を消去、世代 B は `CalAddr` の page を読み出し・当該 word だけ CheckNum に差し替えて再書込(`Program_Buf_Modify` → erase → fast program)。その後 APP 側が `NVIC_SystemReset()`。

<a id="jump-to-app"></a>

### APP への制御移行

| 世代 | 方法 |
|---|---|
| A | `FLASH->BOOT_MODEKEYR = 0x45670123, 0xCDEF89AB; FLASH->STATR bit14(MODE) = 0(user); NVIC_SystemReset()` — **software reset で BOOT 領域から user 領域へ切替**([custom-bootloader.ja.md](custom-bootloader.ja.md) §2a) |
| B | USB / USART / AFIO clock を無効化 → `NVIC_EnableIRQ(Software_IRQn); NVIC_SetPendingIRQ(Software_IRQn)`。**`SW_Handler` が APP 先頭へ jump する**。⚠ この `SW_Handler` は MounRiver のプロジェクトテンプレート側 startup(`.cproject` が参照する `startup_ch32x035_3.3v.S` / `startup_ch32v20x_D6.S` 等)にあり、**EVT 同梱の共有 startup では既定の無限ループ**。自作 BL では「周辺 de-init → `FLASH_Base` へ jump(先頭は `jal _start`)」を自前で書く |
| C | 同 B(`Software_IRQn`)。加えて USB を `RB_UC_RESET_SIE` で止め、GPIOA/B・USART3 を DeInit |

<a id="series-parameters"></a>

## 2. シリーズ別パラメータ(EVT から転記)

| series | 世代 | IAP 領域 | `FLASH_Base`(APP) | `CalAddr` | program 単位 / erase | UART | pin(TX/RX) | baud | USB peripheral | USB VID:PID |
|---|:--:|---|---|---|---|---|---|---|---|---|
| CH32V003 | A | BOOT 1,920 B @`0x1FFFF000` | `0x08000000` | `0x08003FFC` | **64 B** / ERASE で**全消去** | USART1 | PD5/PD6 | 460800(`BRR=0x34`@24 MHz HSI、`0x68`@48 MHz) | — | — |
| CH32V00X(V006) | A | BOOT 3,328 B @`0x1FFF0000` | `0x08000000` | `0x08003FFC`(16K−4 のまま) | 256 B / 全消去 | USART1 | PD5/PD6 | 460800(同上) | — | — |
| CH32V103 | C | user 先頭 | `0x08005000`(APP ld) | **無し** | 128 B / page | **USART3** | PB10/PB11 | **57600** | USBFS(旧 API) | **`4348:55E0`** |
| CH32V20x | B | user 先頭 20 KB | `0x08005000` | `0x08037FFC`(224K−4) | 256 B / page | USART3 | PB10/PB11 | 460800 | USBFS(`User/`)/ USBD(`CONFIG/`) | `1A86:55E0` / USBD 側は `4348:55E0` |
| CH32V205 | B | 〃 | `0x08005000` | `0x0803FFFC`(256K−4) | 256 B / page | USART2 | PA2/PA3 | 460800 | USBFS + USBHS | **`1A86:FE17`(HID、既定)**/ `1A86:55E0`(vendor) |
| CH32V307 | B | 〃 | `0x08005000` | `0x08077FFC`(480K−4) | 256 B / page | USART3 | PB10/PB11 | 460800 | USBFS + USBHS | `1A86:55E0` |
| CH32V407 | B | 〃 | `0x08005000` | `0x080F7FFC`(992K−4) | 256 B / **4 KB erase**(10 KB buffer) | USART2 | PA2/PA3 | 460800 | USBHS | **`1A86:FE17`(HID、既定)**/ `1A86:55E0`(vendor) |
| CH32X035 | B | 〃 | `0x08005000` | `0x0800F7FC`(62K−4) | 256 B / page | USART2 | PA2/PA3 | 460800 | USBFS | `1A86:55E0` |
| CH32X315 | B | 〃 | `0x08005000` | `0x08037FFC` | 256 B / 4 KB erase | USART2 | **PA4/PA5** | 460800 | USBHS | `1A86:55E0`(vendor、既定)/ `1A86:FE17`(HID) |
| CH32L103 | B | 〃 | `0x08005000` | `0x0800FFFC`(64K−4) | 256 B / page | USART2 | PA2/PA3 | 460800 | USBFS | **`1A86:FE17`(HID、既定)**/ `1A86:55E0`(vendor) |
| CH32M030 | B | 〃 | `0x08005000` | `0x0800FFFC` | **128 B** / page | USART1 | **PC0/PC1** | 460800 | USBFS | `1A86:55E0` |
| CH32H417 | B | user 先頭 **24 KB** | **`0x08006000`** | `0x08077FFC` | 256 B / 4 KB erase(10 KB buffer) | USART1 | **PB6/PB7** | 460800 | USBFS + USBHS(V3F / V5F 別 core) | **`1A86:FE17`(HID、既定)**/ `1A86:55E0`(vendor) |

- USB は **EP2 OUT/IN、64 B**、`bcdDevice = 0x0100`。device の種類は 2 通り(<a id="usb-mode"></a>):
  - **vendor**(`1A86:55E0`、vendor class `FF/80/55`、bulk): V20x / V307 / X035 / M030 の EVT と、X315 の EVT の既定。
  - **HID**(`1A86:FE17`、interface class 3、interrupt、vendor 定義の report 64 B・report ID なし): **V205 / V407 / L103 / H417 の EVT の既定**。`usb_inf.h` の `DEF_USB_IAP_MODE`(`_VENDOR` 0 / `_HID` 1)で切り替える(この 5 series の EVT が持つ。X315 だけ既定が vendor)。
  - どちらでもコマンドと応答のバイト列は §3.3 と同じ。HID では応答も 64 B の report 全体で返る(`00 status` の後は 0)。置き場・極性・UART sync は世代 B(§0)のまま。
- **`1A86:55E0` は factory ISP と PID が同じで、CH32X035 の factory ISP は VID も同じ `1a86:55e0`**(BTVER 2.60 で実測。[pc-to-device-isp.ja.md](pc-to-device-isp.ja.md) §1)。VID では区別できないので、正体判定は必ず protocol で行う(factory ISP は `0xA1` Identify に答える。WCH-Link の IAP mode `4348:55e0` も同じ問題を持つ)。
- `CalAddr` は **Code FLASH 総容量の最終 word**(零等待領域の末尾ではない)。V20x 224 KB → `0x08037FFC`、V307 480 KB → `0x08077FFC`、V407 992 KB → `0x080F7FFC`。例外は 3 つ: V00X は全品種の最小 16 KB の末尾、**X315 は V20x と同じ `0x08037FFC`**(総容量 480 KB の途中。範囲内なので動く)、H417 は 480 KB 品種の末尾(960 KB 品種では途中)。(EVT 転記、attested)
- IAP 側の linker script で BL のサイズを実際に縛っているのは 13 project 中 5 つだけ(V003 1,920 B / V00X 3,328 B / V205 20 KB / V407 20 KB / H417-V3F 24 KB)。X315 と H417-V5F の `.ld` は series 既定と同じ値で、残りの 6 つには `.ld` が無い。EVT の IAP はサイズを超えてもビルドが通る。(EVT 転記、attested)
- UART は **8N1、フロー制御なし**。世代 A は `BRR` 直書きなので**システムクロックを変えると baud がずれる**(24 MHz HSI 前提)。

<a id="frames"></a>

## 3. frame

<a id="frame-uart-ab"></a>

### 3.1 UART(世代 A / B)

```
request:
  AA 55 | Cmd | Len | [addr(4) — ERASE / VERIFY のみ] | [data(Len) — PROM / VERIFY のみ] | sum_lo | sum_hi | 55 AA
response(END 以外):
  AA 55 | 00 | status | 55 AA          status: 00 = OK / 01 = ERROR
```

- `sum` = **Cmd + Len + addr の 4 byte + data の各 byte の 16 bit 和**、little-endian。
- 末尾 sync は先頭の**反転順**(`55 AA`)。1 byte でも合わなければ frame ごと無視(応答なし)。
- **VERIFY は addr(4) と data(Len) の両方**を持つ。ERASE は addr のみ、PROM は data のみ。
- **END には応答が無い**(device は即 APP へ jump する準備に入る)。
- `Len` は最大 64(V003 は `data[64]`)。実用上 host は 56〜60 byte 単位で送る。

<a id="frame-uart-c"></a>

### 3.2 UART(世代 C: V103)

```
request:  57 AB | Cmd | Len | Rev(2) | data(Len) | sum(1?)     ※ isp_cmd = {Cmd, Len, Rev[2], data[60]}
response: 00 | status                                          ※ sync 無し
```

frame の末尾処理は EVT の該当 `UART_Rx_Deal` を実機で確認すること(本書は構造体定義と送信側から転記)。

<a id="frame-usb"></a>

### 3.3 USB(世代 B / C)

**EP2 OUT の 64 B packet に `isp_cmd` をそのまま載せる**。sync も checksum も無い(USB が framing を担う)。vendor は bulk、HID は interrupt の 64 B report(report ID なし)で、中身は同じ([§2 の USB の種類](#usb-mode))。

```
PROM:            Cmd | Len | data[≤62]
ERASE / VERIFY:  Cmd | Len | addr[4] | data[≤56]
END / JUMP_IAP:  Cmd | Len
response(EP2 IN、END 以外): 00 | status     (2 byte)
```

世代 C(V103)は `Cmd | Len | Rev[2] | data[60]` の 4 byte ヘッダ。

<a id="commands"></a>

## 4. コマンドの意味(device 側の実装から)

| cmd | 名 | 世代 A(V003/V00X) | 世代 B(V4 系)| 世代 C(V103) |
|---|---|---|---|---|
| `0x80` | **PROM** | data を内部 buffer に貯め、**page(64/256 B)たまるごとに** fast program → `Program_addr += page` | 同じ。**page ごとに erase してから program**(256 B、V4x7/X315/H417 は 4 KB ごとに erase して 256 B × 16 を program) | 同じ(128 B) |
| `0x81` | **ERASE** | **`FLASH_EraseAllPages()` = user flash 全消去**(addr は無視) | **`FLASH_Unlock_Fast()` のみ**(消去は PROM 内で page ごと。addr は無視) | unlock のみ |
| `0x82` | **VERIFY** | 初回 VERIFY で **PROM の残り buffer を 0xFF pad して書き切る**(flush)。以後 `Verify_addr` から順次比較 | 同じ | 同じ |
| `0x83` | **END** | `CalAddr` の page を消去して **CheckNum を書く**(APP 有効化)→ lock → `End_Flag` | `CalAddr` の page を**消去**(要求クリア)→ lock → `End_Flag` | lock のみ |
| `0x84` | **JUMP_IAP** | IAP 側では no-op(SUCCESS)。**APP 側**が受けたら CalAddr page を消去 → reset | IAP 側では no-op。**APP 側**が CheckNum を書いて reset | (無し) |

**実装上の要点**:

1. **addr フィールドは device 側で使われない。** PROM は `FLASH_Base` から順次、VERIFY も `Verify_addr` を順次進める。host は**先頭から連続して**送ること(飛び地の書込は不可)。
2. **PROM の最後の端数は VERIFY を送るまで flash に書かれない。** image が page の倍数でない場合、host が VERIFY を送らないと末尾が欠ける。WCHMcuIAP は常に VERIFY を全域で行う。
3. 世代 A の ERASE は **全消去**なので、END で書く CheckNum も毎回消える → END が毎回書き直す設計。世代 B は page 単位消去なので CalAddr page は PROM 範囲外なら残る。
4. 応答は各 frame ごとに 1 つ。**END だけ応答なし**。device は `End_Flag` を見て 10 ms 後に APP へ。
5. `Len` が 0 の PROM は無害(何も貯まらない)。

<a id="host-sequence"></a>

### 典型的な host シーケンス

```
[APP が動いているとき]  JUMP_IAP(0x84) → APP が reset → IAP mode で再列挙(USB)/ 再起動(UART)
ERASE(0x81, addr=0)                      → AA 55 00 00 55 AA
PROM(0x80, data 56B) × N                 → 各 AA 55 00 00 55 AA
VERIFY(0x82, addr, data 56B) × N         → 各 AA 55 00 00 55 AA(不一致なら 00 01)
END(0x83)                                → 応答なし。~10 ms 後に APP 起動
```

WCHMcuIAP(V1.50 以降)は `.hex` / `.bin` 両対応、UART 既定 460800(変更可)。USB は driver 不要(vendor bulk。V103 の `4348:55E0` のみ CH372 driver)。

<a id="app-contract"></a>

## 5. APP 側に要る実装(IAP 対応 APP の契約)

- **link origin を `FLASH_Base`(`0x00005000`)にする**(世代 A は `0`)。vector table は APP 先頭。
- **`CalAddr` の page を使わない**(最終 page。データ保存に流用しない)。
- IAP へ戻す経路として、UART / USB の受信で `0x84` を受けたら §1 の手順で flag を操作して `NVIC_SystemReset()`。EVT の APP サンプルはこの受信部(`RecData_Deal` の `CMD_JUMP_IAP` 分岐)だけを持つ。
- 世代 A では APP 側からの reset に `SystemReset_StartMode(Start_Mode_BOOT)`(`STATR` bit14 = 1)を併用して **BOOT 領域から再起動**させる。

<a id="derived-iap"></a>

## 6. 派生 IAP(同じ EVT にある別経路)— 何ができるか

| 例 | transport | 形式 | 配置 |
|---|---|---|---|
| **HOST_IAP**(V103/V20x/V205/V307/V407/X035/X315/L103/M030/H417) | target が **USB host** になり USB メモリを読む | ルートの **`/APP.BIN`** を読み **series の APP 先頭**へ書き(下)、flag を書いて APP へ(FAT12/16/32) | PC 不要の現場更新 |
| **ETH_IAP**(V20x/V307) | TCP **port 1000**(WCHNET) | file header `{ "WCHNET\0\0"(8B), fileLen(u32) = bin + 512, checkSum(u32) }` + 512 B info + bin。**V20x: BIM 40 KB / USER 44 KB @`0x0800A000` / BACKUP 44 KB @`0x08015000` / flag @`0x0801FF00`(計 128 KB)。V307: BIM 40 KB / USER 108 KB @`0x0800A000` / BACKUP 108 KB @`0x08025000` / flag @`0x0803FF00`(計 256 KB)**、`IMAGE_FLAG_UPDATE = 0x57434820`("WCH "、両者共通)。BACKUP に受けてから USER へ copy(A/B 型) | 遠隔更新。手順書は「WCHNET IAP Upgrade Solution Tutorial」 |
| **BLE OTA**(V20x `OnlyUpdateApp_IAP` / `BackupUpgrade_IAP`) | BLE GATT(OTAprofile) | **同じ `0x80..0x84`**(`0x84` は **CMD_IAP_INFO**)。`IMAGE_IAP` 16 KB @`0x08000000` / `IMAGE_A` 240 KB @`0x08004000` / OTA flag @`0x08077000`。erase は `{cmd, len, addr(2), block_num(2)}`、block 4 KB / page 256、`IAP_LEN=247` | Backup 型は A/B 2 image |

- **HOST_IAP の BL 予約は UART/USB IAP より大きい**(USB host stack のぶん)。APP 先頭: V103 / V20x `0x08005000`、V307 / X035 `0x08006000`、V205 / V407 / X315 / L103 / M030 `0x08008000`、H417 `0x0800C000`。image は 13 project すべて `/APP.BIN`。APP の検査は `CalAddr` ではなく、APP 先頭の直下の 256 B(`DEF_VERIFY_CODE_START_ADDR`〜`_END_ADDR`、使うのは 16 B)で行う。EVT の誤り 2 件: X035 は verify 領域が `0x08007F00`–`0x08008000` で APP(`0x08006000`〜)の内側に食い込む。V20x は同梱 APP の `Link.ld` が `ORIGIN = 0x00000000, LENGTH = 32K` で、BL の書き込み先 `0x08005000` と合わない。(EVT 転記、attested)
- BLE OTA の `BackupUpgrade_IAP` は IAP 16 KB + IMAGE_A 216 KB + IMAGE_B 216 KB = 448 KB で、OTA_DATAFLASH は `0x08077000`(476 KB)。`OnlyUpdateApp_IAP` も同じ `0x08077000` を使う。どちらも CH32V20x の Code FLASH 224 KB を超える番地で、480 KB の V307 級向けの定義(`ota.h` は 2018/12/14 付)。V20x ではそのままでは動かない。(EVT 転記、attested)

→ 「WCH の IAP コマンド体系(`0x80..0x84`)は transport を替えて再利用されている」。自作 BL でこの体系を踏襲すれば、WCHMcuIAP 互換の host が流用できる可能性がある(要 capture)。

<a id="capture-todo"></a>

## 7. verified 化に要る capture / 実機確認

1. **WCHMcuIAP_WinAPP.exe の UART capture**(460800)で §3.1 の frame と §4 の順序(ERASE→PROM→VERIFY→END、VERIFY の addr 値、END 後の待ち)を照合。
2. 同 USB capture(`1A86:55E0`、EP2)で §3.3 と 64 B packet の埋め方(`Len` の実値)を確認。
3. 世代 C(V103)の UART 末尾(checksum の有無)を実機で確認。
4. 世代 B の `SW_Handler` の実体(MRS テンプレート startup)を入手して jump 手順を確定。
5. 世代 A で ERASE 後に END が書く CheckNum と、APP 側 JUMP_IAP の page 消去が **同じ page** を指すこと(`CalAddr & 0xFFFFFFC0` = V003 の 64 B 境界)を実機確認。

<a id="references"></a>

## 参照

- 一次資料: 各 EVT `EXAM/IAP/*/…_IAP/User/{iap.h,iap.c,main.c}`、`…_APP/User/iap.c`、`*_IAP使用说明.pdf`(V1.1)、`WCHMcuIAP_WinAPP.exe`。
- factory ISP との区別・`55E0` の衝突: [pc-to-device-isp.ja.md](pc-to-device-isp.ja.md)
- BOOT 領域(世代 A の置き場)・boot mode 切替レジスタ・BootAsUser: [custom-bootloader.ja.md](custom-bootloader.ja.md) §2a
- USART printf / SDI print(print 側): [serial-and-print.ja.md](serial-and-print.ja.md)
- BL への entry の方式: [custom-bootloader.ja.md](custom-bootloader.ja.md#entry-methods) §4
