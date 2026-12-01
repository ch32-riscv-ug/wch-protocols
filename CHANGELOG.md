# Changelog

この repo の版ごとの変更。版はタグ(`vX.Y.Z`)で示す。外の repo からは、タグを付けた GitHub の URL と、明示したアンカー(`#cmd-rst-out` の形)で引く([README](README.md#status))。

## Unreleased(v1 の準備)

v1 に向けた組み直し。protocol の事実の正本をこの repo に一本化し、外から引ける識別子と機械可読の表を用意した。

### 資料の置き場(2026-12-01)

- oep-bench `docs/management.ja.md`「資料の置き場」の規則で整理した。事実と結論は protocols に書き、日付の付いた記録は残さない。
- `experiments/`(実験と台帳、E 番号)、`references/`(調査と設計の検討)、`captures/`(capture と解析 script)を消した。今も通る結論は先に protocols へ移した(例: SWIO の read の充電、X035 の ndmreset の後の止まり続け、page の時間、WCH の loader の目録、IAP の系列ごとの番地、entry 方式の表)。根拠は「実測 日付」で書く。E 番号で引いていた所は、結論のある節に向け直す。
- 残す理由のある波形は wireskein-captures に移した(`wire-linke-p4-2026-09-25/`、`v103-linke-long-2026-11-06/`、`linke-speed-codes-2026-09-25/`)。OEP の前身の検討の結論は oep-spec・oep-probe-arduino にある。消したものは git の履歴に残る。

### 識別子と形式

- `protocols/*.ja.md` のすべての見出しと、すべての WCH-Link コマンドに、明示した ASCII のアンカー(`<a id="…"></a>`)を付けた。見出しの文字を直してもアンカーは変わらない。`tools/check_anchors.py` が、見出しにアンカーがあることと、仕様の文書へのアンカー付きリンクが解決することを確かめる。
- `.ja.md` のパスは変えない(英語版は後から隣に `.md` として足す)。
- WCH-Link のコマンド表の正本を [protocols/data/wchlink-commands.csv](protocols/data/wchlink-commands.csv) にした(schema は [protocols/data/README.ja.md](protocols/data/README.ja.md)、版は `protocols/data/VERSION` = 1)。要求は frame 全体(`81 cmd len payload…`)で書き、len と payload を取り違える余地をなくした。列は status、根拠の種類、範囲(probe の variant と fw、chip)、受理と効果、他の実装での名前、出典。pc-to-link §4 / §5 / §5b / §7 / §8 / §10b の表は `tools/gen_command_tables.py` が CSV から作る。

- AttachChip の family byte の表(pc-to-link §9)の正本を [`protocols/data/families.csv`](protocols/data/families.csv) にした。表は `tools/gen_command_tables.py` が作る(`--check` で一致を確かめる)。
- firmware image の大きさ・sha256・V3.00 の版の値は、`ch32-device-data` の `index/link_firmware.csv` を正本として引き、§10b に写さない。§10b には読み方(BL の大きさ、`bcdDevice` = 版、`minor = Ver − 20`)と、csv に無い 1 つ前のセットの値だけを残した。

### status 語彙

- 定義を [README](README.md#status) の 1 か所にまとめ、他の文書(guides/advanced、experiments/README §6、pc-to-link、bootloader-survey)はリンクにした。
- `refuted`(自前の実機で主張が成り立たないと確かめた)を足した。「受理された」と「効果があった」を別に判定し、範囲の外へ status を広げない規則を書いた。
- WCH OpenOCD の source を読んだだけで `verified` にしていた GetRomRam / RstOut / DisableDebug / ChipReset を、`single-source` / `conflict` に直した。語彙の外の表示(reference、実装済み(未実機)、教訓)を除いた。

### 取り込んだ事実(ch32rv の文書と実測から)

- **RstOut** は `81 0d 01 13`(on)/ `81 0d 01 14`(off)。LinkE fw 2.22 は `00` で受理する(NRST の電気的な効果は未測定)。CH549 Link fw 2.12 は `ff`(非対応)。`81 0d 02 01 13` は GetProbeInfo と読まれ(LinkE 2.22 `02 16 12 00`、CH549 2.12 `02 0c 01 00`)、続く DMI の読みを busy にする。
- **SetPower** は LinkE 2.22 でも CH549 2.12 でも受理されるが、測った範囲では電源は切れない(`refuted`)。
- DMI のページ消去が FTER を立てた後に止まると、CH32V003 の FLASH_CTLR に `0x00020000` が残り、reset まで WCH の stub も 1 ページ目しか書かない。
- family byte の実測: V205 `0xce`、X315 `0xe6`、V407 `0xa6`、M030 `0x8e`、V006 `0x4e`。ChipInfo の UID の byte 順と `[12:16]` の値。
- 高速 read の窓(16 KiB)と word 境界、取り消した転送の残り。1 セッション 1 回の書込み、LinkE が host の stub をそのまま走らせる規約、buffer load の幅、option byte の注意、エラー応答の形。
- factory ISP: CH32X035(BTVER 2.60)の USB は `1a86:55e0` で `verified`。入り方、IspEnd の応答を読むまで reset しないこと、待ち時間、WRPR に補数 byte が無いこと、RDPR 中は bootloader が走らないこと。wch-iap / serial-and-print の VID の記述を直した。
- H417 のコア 1 の halt / resume / step。
- ch32rv の旧 protocol 文書にだけあった事実: CH32V00x の DM が ackhavereset まで DMSTATUS を reset 時の値で固着させること、RV32E(V003)の GPR が x0-x15 だけなこと、HW trigger の mcontrol の設定と V307 / X035 での発火([riscv-debug-module](protocols/riscv-debug-module.ja.md#basic-operations))。CH643 版 stub の `c.ebreak` が `+0x158` にあること、V103 attach quirk の症状(`0x110` の default handler、halt → resume だけでも壊れる)、minichlink が公式 unbrick を X 系列で不安定としてコメントアウトしていること、firmware image と版の対応表(`ch32-device-data` の `index/link_firmware.csv`)、AttachChip の chip ID とメモリの device ID が 11 chip で一致すること([pc-to-link](protocols/pc-to-link.ja.md#chip-id-vs-memory))。X035 の読み出し保護の詳細(`FLASH_OBR` `0x03ffff7e`、RVSWD の読み出し fault、`ra` `0x684`)、保護中の app が数秒で止まること、debug chip ID `0x035e0611`、実行できないデータで FLASH の LOCK が外れなくなること、WeAct X035 板の電源の事情([pc-to-device-isp](protocols/pc-to-device-isp.ja.md#x035-read-protect))。
- [custom-bootloader](protocols/custom-bootloader.ja.md#hid-stubs) の chip 判別の番地を直した: chip id は V003 が `0x1FFFF7C4`、V103 が `0x1FFFF884`、M030 が `0x1FFFF384`、V00x(V002/V004/V005/V006/V007)・V20x/V30x・X035・L103・H41x などは `0x1FFFF704`(逆に書いていた)。minichlink `pgm-b003fun.c` の判別順と、[pc-to-link](protocols/pc-to-link.ja.md#chip-id-vs-memory) / ch32-device-data `index/device_ids.csv` を出典にした。
- `wchlink-commands.csv` の `aliases` 列を埋めた(wlink v0.1.3、WCH OpenOCD `wlinke.c` `13c6f14`、minichlink `b28d285`、probe-rs v0.32.0。版は [protocols/data/README](protocols/data/README.ja.md#alias-sources))。WCH OpenOCD の原文で `conflict` の 2 行を決めた: ChipReset は `81 0b 01 02`(`81 0b 02` は転記の誤り)で `single-source`。cmd `0x01` の CheckFlashProtection / UnprotectFlash は probe-rs にしか無く、他の 3 実装は同じ sub を cmd `0x06`(CheckReadProtect / Unprotect)で送るので、probe-rs の番号の取り違えとして `single-source` にした。RstOut on(`81 0d 01 13`)は minichlink も同じ frame を送るので `attested`。wlink の SetRSTPin は `81 0d 02 0e 13` と別の frame を使う。
- SDI monitor の線(L103、`more/l103/monitor_sdi`)を全区間復号し、要約 [`monitor_sdi.dmi.txt`](captures/fixtures/wire-linke-p4-2026-09-25/more/l103/monitor_sdi.dmi.txt)(158 KB)を置いた。LinkE は DMDATA0 を約 29.5 µs ごとに読み、0 以外なら**文字数に関係なく** DMDATA1 を読んでから DMDATA0 に 0 を書く(「4 文字以上のときだけ DMDATA1 を読む」を直した。[link-to-target](protocols/link-to-target.ja.md#sdi-monitor)、[serial-and-print](protocols/serial-and-print.ja.md))。「49〜52 clock の frame」は 25 MHz の収録に hold filter を掛けたせいで、filter なしではすべて 53 clock の frame として読める。
- CH32X035(BTVER 2.60)は、読み出し保護中でも BOOT キーで入れた factory bootloader が列挙され、WriteConfig で保護を外せる。ただし外した設定は次の reset から効く(同じ session の書き込みは照合で失敗する)([pc-to-device-isp](protocols/pc-to-device-isp.ja.md#x035-read-protect)。ch32rv 0.38.0 の実測)。
- WCH-LinkE(2.23)は GetProbeInfo(`81 0d 01 01`)で SDI print の転送を止め、CDC を UART bridge に戻す([pc-to-link](protocols/pc-to-link.ja.md#cmd-get-probe-info) の SDI print の節と命令表。ch32rv 0.35.4 で V307 に 1 つずつ送って確かめた)。
- `captures/tools/rvswd_stream.py`(`.sr` を chunk ごとに読む rvswd.py)と `captures/tools/rvswd_sdi_monitor.py`(SDI monitor の要約)を足した。`rvswd.hold()` を同じ結果の vector 演算にし、`rvswd.frames_from_samples()` を分けた(既存の出力は変わらない)。

- `verified` を根拠に合わせて直した: wcfg の `Ver` と `bcdDevice` の対応は binary の照合なので `attested`(実機で突き合わせたのは LinkE `v42` = 2.22 だけ)。resume の「直後に ~10ms sleep」は probe-rs だけの手順なので `single-source` にし、resume の手順を ch32rv の実機(V00x は 1 回の resumereq を取らないことがあり、書き直す)に合わせた。
- 既知不良版 2.11 の範囲を書いた(CH549 の WCH-Link RISC-V fw 2.11 + V103、LinkE では出ていない)。family byte の表の脚注を直した(`0x01` は CH549 Link 2.12 でも測った。ch32rv の `family_name` と同じ表)。ISP の VID:PID の出所に ch32rv の `ISP_IDS` を足した。
- 汎用 probe の設計メモの DMI の組を `(addr7, data32, op2)` にした。long 形式の末尾 1 bit は parity ではない(link-to-target §3)。

### 文書

- 仕様の本文から経緯の語り(「以前は…と書いた」、日付つきの進捗)を除き、今の状態だけを書いた。未決の問いの一覧は残した。
- repo の中の食い違いを直した: DmiOp が透過かどうか、long 形式の parity と target の応答、coverage の「最大の穴」、索引の古い status。
- README を索引に戻し、この repo が protocol の事実の正本であることと、外からの引き方を書いた。
- 切れたリンクと、repo の外を指すパスを直した。WCH IAP のシリーズ数は書き写さず、wch-iap §2 の表を指す。guides の線上の status と既知不良版 2.11 の範囲を仕様に揃えた。
- WCH IAP の USB の device は 2 通り(`wch-iap.ja.md#usb-mode`): vendor(`1A86:55E0`、bulk)と HID(`1A86:FE17`、interrupt、64 B report・report ID なし)。V205 / V407 / L103 / H417 の EVT の既定は HID、X315 は vendor(`usb_inf.h` の `DEF_USB_IAP_MODE`)。「IAP 経路は vendor 側」は誤りだったので直した。コマンドと置き場は世代 B と同じ。世代の数は書かない(wch-iap §0 の表が正)。bootloader-survey の「世代 D」は、この USB の軸の名前として書き直した。

### 削除(履歴は書き換えていない)

- `captures/fixtures/wire-linke-p4-2026-09-25/versions/`(ch32rv の版ごとの比較、418 ファイル、21.5 MB)。結論(線上の列は ch32rv の版に依らない)は fixture の README に残した。
- 同 `more/` のうち、仕様が根拠として引いていないもの(228 ファイル、26.0 MB)。残したのは `l103/monitor_sdi*`、`l103/dmiop_*`、`l103/redo_redetect_*`、`<target>/repeat*`。
- `experiments/out.txt`(誤って入った PowerShell のエラー出力)。
- `references/data/harness-wiring/`(生成物。出所の lock が無い)。
- `protocols/dmi-bridge.ja.md`(OEP に置き換わった draft)。リンクは削除前の版(`717e17a`)を指す。
