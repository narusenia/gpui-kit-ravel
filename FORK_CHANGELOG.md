# Ravel Fork Changelog (`gpui-kit-ravel`)

Ravel 向けのフォーク差分を新しい順に記録する。上流への追従・rebase や Ravel 側のピン rev 更新時にこのファイルへ追記する。

## 2026-12-25 (`chore/bump-gpui-ce-escape-window-wgpu`)

- `gpui-ce-ravel` のピンを `50686be0`（`fix/ravel-macos-escape-window-close-and-wgpu-size`: macOS 素の Escape 配送修正・クローズ済みウィンドウへの遅延コールバック抑止・Windows `CW_USEDEFAULT` サーフェスサイズ正規化）へ追従。

## 2026-12-10 (`feat/ravel-host-hooks`)

- **`gpui-component::ThemeRegistry`**:
  - `replace_themes(&mut self, themes: Vec<ThemeConfig>)` を追加し、ホストが JSON 再シリアライズなしでテーマ集合を丸ごと置換できるようにした（削除されたテーマファイルも正しく消える）。
  - `load_themes_from_str` / `reload` で `is_default: true` のテーマファイルが 2 回目以降のリロードで自分自身をスキップしてしまうバグを修正（組み込みデフォルトへリセットしてからファイル由来テーマを上書き適用）。
- **`gpui-component::setting`**:
  - `SettingField<T>::get_value` / `SettingField<T>::set_value` および `AnySettingField::value_any` / `AnySettingField::set_value_any` を公開し、ホストのテストから設定フィールドの読み書き配線を直接検証できるようにした。
- **`gpui-component::Root`**:
  - `Root::tooltip_overlay` を `pub` にし、`Root::set_tooltip_overlay` を追加してホストが独自レンダラ付きの `gpui_base::TooltipOverlay` を `Root` の単一オーバーレイスロットへ差し込めるようにした（ウィンドウごとの二重ツールチップオーバーレイ解消）。

## 2026-12-10 (`38ebd638` — `chore/align-deps-with-gpui-ce`)

- `notify` / `resvg` / `windows` などの推移依存バージョンを `gpui-ce-ravel` と揃えて `Cargo.lock` の重複パッケージを削減。

## 2026-12 (`6ed6e038`, `b751abf5`, `7eafdc2a`, `5789c1c8`)

- `gpui-ce-ravel` の公開デバッグ bounds アクセサおよび macOS `NSNotFound` センチネル修正へ追従。
- `PopupMenu` / `AppMenuBar` のキーコンテキスト名を公開し、ホスト側のキーバインド述語で開いたメニューへ譲れるようにした。
- hex カラー変換で切り捨てではなく丸めを使うよう修正。
