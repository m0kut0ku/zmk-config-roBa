# AGENTS.md

このリポジトリ（`zmk-config-roBa`）で作業する AI エージェント向けのガイドラインです。

## 1. プロジェクト概要・前提環境

- **ハードウェア**: `roBa` v2（`seeeduino_xiao_ble` ベース、左右分割）
  - 右側: トラックボールあり（PMW3610）
  - 左右とも: **ロータリーエンコーダーなし**（`CONFIG_EC11=n`）
- **対象 OS / 配列**: **Windows・US 配列（101/102 キー）・Microsoft IME**
  - IME 切替には変換・無変換ではなく `LANG1`（IME ON）/ `LANG2`（IME OFF）を使用する
  - 記号・ショートカットは US 配列を前提とする
- **ZMK 構成**: ZMK `v0.3-branch` + `kumamuk-git/zmk-pmw3610-driver`（`config/west.yml`）

## 2. 主要ファイルと役割

- `config/roBa.keymap`: キーマップ・レイヤー・コンボ・トラックボール制御の**正本**
- `boards/shields/roBa/`: ハードウェア定義（`.dtsi`, `.overlay`, `.conf`）
  - `roBa_R.conf`: PMW3610 設定、`CONFIG_EC11=n`、`CONFIG_ZMK_STUDIO=y`（`LOCKING=n`）
  - `roBa_L.conf`: `CONFIG_EC11=n` など
- `build.yaml`: GitHub Actions のビルドマトリクス（`roBa_R` に `studio-rpc-usb-uart` スニペット付き、`roBa_L`、`settings_reset`）
- `keymap_drawer.config.yaml`: `keymap-drawer` 用の表示ラベル変換設定（`LANG1`/`LANG2`/`&mkp`/`&bootloader` など）
- `mise.toml`: ローカルツール管理（`pipx:keymap-drawer`）
- `README.md`: キーマップの仕様・操作説明
- `docs/build.md`: GitHub Actions およびローカル Docker でのビルド手順
- `.build/` / `firmware/`: ローカルビルド用キャッシュ・成果物（`.gitignore` 対象のためコミットしない）

## 3. 設計上の重要ルール・制約

- **レイヤー構成と優先度**:
  - `BASE(0) < MOUSE(1) < FN(2) < NUM(3) < NAV(4) < SYS(5) < SCROLL(6)`
  - 手動レイヤーは自動 `MOUSE` より優先し、`SCROLL` は最優先とする
- **自動 MOUSE 制御**:
  - ドライバー側の `automouse-layer` は `<0>` で無効化し、ZMK 標準の `&zip_temp_layer MOUSE 700`（`require-prior-idle-ms = <300>`）を使用する
- **物理位置番号（0-indexed）の整合性**:
  - `&zip_temp_layer` の `excluded-positions` や `combos` の `key-positions` は物理位置番号に依存している
  - キー配置を変更・移動した場合は、これらの位置番号がずれていないか必ず確認する
- **コンボの適用範囲**:
  - `combos` は原則 `layers = <BASE>;` に限定し、手動レイヤー（NUM / NAV など）と競合させない

## 4. 変更時のワークフロー・運用ルール

- **ドキュメント・キーマップ図の同期**:
  - `config/roBa.keymap` のキー配置・コンボ・レイヤー挙動を変更したら、`README.md` の該当説明・表も同時に更新する
  - 新しい特殊バインディングを追加した場合は `keymap_drawer.config.yaml` の更新要否も確認する
  - レイアウトを変更したら `mise` 経由で `keymap` コマンドを実行し、`keymap-drawer/roBa.yaml` と `keymap-drawer/roBa.svg` も同時に更新する:
    - `~/.local/bin/mise exec -- keymap -c keymap_drawer.config.yaml parse -z config/roBa.keymap -o keymap-drawer/roBa.yaml`
    - `~/.local/bin/mise exec -- keymap -c keymap_drawer.config.yaml draw -j config/roBa.json keymap-drawer/roBa.yaml -o keymap-drawer/roBa.svg`
- **Kconfig・ハードウェア設定（`.conf` / `.dtsi` / `.overlay`）の変更**:
  - Kconfig 設定（`CONFIG_*`）は `boards/shields/roBa/roBa_R.conf`（右側）と `roBa_L.conf`（左側）で管理されている
  - トラックボールや ZMK Studio など右側固有の設定は `roBa_R.conf` のみ、BLE 出力やスリープなど左右共通で効かせたい設定は**両方の `.conf`** を更新する
  - ローカル Docker でビルドする際、`config/` 配下を変更した場合は `.build/zmk/config/` へのコピー（`cp -R config/. .build/zmk/config/`）が必要（`config/west.yml` 変更時は `west update` も必要）。詳細は `docs/build.md` を参照
- **Git コミット規約**:
  - コミットメッセージは **Conventional Commits** に従い、説明文は**日本語**で記述する（例: `feat: NUMレイヤーの数字キーを通常のNUMBER_*に変更`、`docs: AGENTS.mdを追加`）
  - `docs/research/` 等に作業メモや未追跡ファイルが残っている場合があるため、`git add -A` ではなく変更ファイルを明示してステージングする
- **ビルド・検証方法**:
  - **GitHub Actions**: `.github/workflows/build.yml` により `push` / `pull_request` / `workflow_dispatch` でビルドされる
  - **ローカル Docker**: `docs/build.md` のコマンド（`ZMK_EXTRA_MODULES` 方式）でビルド可能
- **ユーザーへの案内事項**:
  - 通常のキーマップ変更や `roBa_R.conf` のみの変更であれば右側（`roBa_R-seeeduino_xiao_ble-zmk.uf2`）のみ書き換えればよい
  - `roBa_L.conf` や左右共通のハードウェア・Kconfig 設定を変更した場合は、変更対象に応じて左側（`roBa_L`）または左右両方の UF2 を書き換えるよう案内する
  - ZMK Studio で編集した配列が本体に保存されている場合は、書き込み後に Studio の「Restore Stock Settings」が必要
