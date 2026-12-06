---
name: roba-keymap
description: roBa v2（トラックボールあり・エンコーダーなし）固有の物理キー位置番号（0〜42）と、キーマップ編集・検証・図更新ワークフロー。config/roBa.keymap のコンボ、excluded-positions、キー配置を変更するときに使用する。
---

# roBa キーマップ編集・検証ガイド

`roBa`（v2・トラックボールあり・エンコーダーなし・43キー）の `config/roBa.keymap` を編集する際のリファレンスと標準手順です。汎用的な ZMK 構文や Hold-Tap 設計は `keymap-ai` スキルを参照してください。

## 1. 物理位置番号（0-indexed, 0〜42）

`combos` の `key-positions` や `&zip_temp_layer` の `excluded-positions` は以下の番号を使用します。

```text
[Row 0]  0(Q)   1(W)   2(E)   3(R)   4(T)                     5(Y)   6(U)   7(I)   8(O)   9(P)
[Row 1] 10(A)  11(S)  12(D)  13(F)  14(G)  15(内上) 16(内上) 17(H)  18(J)  19(K)  20(L)  21(-)
[Row 2] 22(Z)  23(X)  24(C)  25(V)  26(B)  27(内下) 28(内下) 29(N)  30(M)  31(,)  32(.)  33(/)
[Row 3] 34(Ctl) 35(Win) 36(Alt) 37(外) 38(中) 39(内) 40(内) 41(外)                     42(右下)
```

### よく参照する位置番号
- **親指クラスタ**: `37`（左・外: IME OFF/SYS）、`38`（左・中: Space/NUM）、`39`（左・内: IME ON/NAV）、`40`（右・内: Backspace）、`41`（右・外: Enter/FN）
- **モディファイア / 特殊キー**: `34`（Ctrl）、`35`（Win）、`36`（Alt）、`22`（Z/Shift）、`42`（Delete）
- **トラックボール周辺**: `7`（I/SCROLL）、`18`（J/MB1）、`19`（K/MB3）、`20`（L/MB2）
- **内側 4 キー**: `15`（左・内上）、`27`（左・内下）、`16`（右・内上）、`28`（右・内下）

## 2. 編集時のチェックポイント

1. **レイヤー優先度**: `BASE(0) < MOUSE(1) < FN(2) < NUM(3) < NAV(4) < SYS(5) < SCROLL(6)` を維持する。
2. **自動 MOUSE 制御**:
   - トラックボール操作で一時有効化される `MOUSE` レイヤーで誤解除させたくないキーは `&zip_temp_layer` の `excluded-positions` に含める。
   - キー位置を移動したら `excluded-positions` と `combos` の `key-positions` の番号を必ず見直す。
3. **コンボのスコープ**: `combos` は原則 `layers = <BASE>;` に限定する。
4. **Windows / US 配列 / MS-IME 前提**:
   - IME 切替は `LANG1`（ON）/ `LANG2`（OFF）を使用する。

## 3. 変更後の標準ワークフロー

1. `config/roBa.keymap` を編集する。
2. 該当する説明や表を `README.md` に反映する。
3. 新しい特殊バインディングを増やした場合は `keymap_drawer.config.yaml` の更新要否を確認する。
4. `mise` タスクで構文チェックと YAML / SVG 生成を実行する:
   ```bash
   ~/.local/bin/mise run draw
   ```
5. （任意）ローカル Docker 環境がある場合はビルド検証を行う:
   ```bash
   ~/.local/bin/mise run build
   ```
6. 変更ファイルを明示してステージングし、Conventional Commits（日本語）でコミットする。
