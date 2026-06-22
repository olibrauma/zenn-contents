---
title: "Tauri ライブラリの意外な使い道 — headless な CLI を作ってみた"
emoji: "💻"
type: "tech"
topics: ["rust", "tauri", "wry", "mermaid", "cli"]
published: false
---

## Tauri のエンジンは GUI 以外に使えるか？

[Tauri](https://tauri.app/) は Electron の代替として知られるデスクトップアプリフレームワークです。Chromium をバンドルする Electron と違い、OS ネイティブの WebView (Linux: WebKitGTK / macOS: WKWebView / Windows: WebView2) を使うことで軽量なアプリを作れます。

この「OS ネイティブの WebView を操作する」部分を担っているのが、Tauri 内部のライブラリ **[wry](https://github.com/tauri-apps/wry)** と **[tao](https://github.com/tauri-apps/tao)** です。これらは crates.io で独立して公開されており、Tauri とは無関係に使えます。

今回、この wry + tao を使って **GUI を持たない headless CLI ツール** を作りました。ブラウザエンジンが必要だけど Chromium をバンドルしたくない、という僕のユースケースにぴったりハマりました。

## 作ったもの

### gazu — Pandoc 用 Mermaid フィルター

[gazu](https://github.com/olibrauma/gazu) は、Pandoc で Mermaid コードブロックを SVG に変換するフィルターです。

```bash
pandoc input.md --output output.html --filter gazu
```

既存の [raghur/mermaid-filter](https://github.com/raghur/mermaid-filter) は図ごとに Puppeteer + Chromium を起動するため、遅く、バイナリサイズも嵩みます。gazu は全図を 1 回のバッチで処理します。

**mermaid-filter との比較 ([3 図](https://github.com/olibrauma/gazu/blob/main/util/bench/fixture.md), less is better):**

![Faster and less memory consumption](/images/tauri-library-for-cli-tool/perf.jpg)

なぜこれほど差が出るのか。gazu の Mermaid → SVG 変換エンジンは、Tauri 内部のライブラリである [wry](https://github.com/tauri-apps/wry) (WebView ラッパー) を使って OS ネイティブの WebView で mermaid.js を実行します。Chromium をバンドルする Puppeteer とは根本的にアプローチが異なります。

### Mermaid → SVG エンジン: sekien (CLI & ライブラリ)

この wry ベースのレンダリングエンジンは、他の Rust アプリからも使えるよう [sekien](https://github.com/olibrauma/sekien) として独立したライブラリにしています。gazu は sekien のライブラリ API を呼び出しています。

```rust
use sekien::{render_stream, RenderOutcome};

let diagrams = vec!["graph LR\n  A --> B".to_string()];
render_stream(diagrams, None, |outcome| {
    match outcome {
        RenderOutcome::Svg(svg) => println!("{svg}"),
        RenderOutcome::Error(e) => eprintln!("error: {e}"),
    }
})
.unwrap();
```

sekien は CLI としても使えます。公式の Mermaid CLI ([mmdc](https://github.com/mermaid-js/mermaid-cli)) と同じ機能を、99% も小さいわずか 5 MB のシングルバイナリで提供します。

```bash
printf 'graph LR\n  A --> B' | sekien > diagram.svg
```

## headless にするための工夫

wry + tao は本来 GUI アプリ用なので、ウィンドウなしで動かすにはいくつかの工夫が要ります。

### Linux: Xvfb を自前で起動する

WebKitGTK は X11 ディスプレイへの接続を要求します。デスクトップ環境がない CI や SSH セッションでも動くように、sekien は **内部で Xvfb (仮想フレームバッファ) を起動** しています。

```rust
// linux_display.rs (簡略)
pub fn ensure_display() -> Result<()> {
    std::env::set_var("GDK_BACKEND", "x11");
    std::env::set_var("WEBKIT_DISABLE_COMPOSITING_MODE", "1");
    spawn_xvfb()?;
    Ok(())
}
```

ポイント:

- 既存の `$DISPLAY` は無視し、常に自前の Xvfb を使う。Xwayland 経由だとウィンドウが一瞬見えてしまうため
- `-displayfd` でサーバーの準備完了を待ってから GTK を初期化する (ソケットファイルの存在だけでは不十分)
- `-terminate` フラグにより、sekien の終了時に Xvfb も自動終了する

### macOS / Windows

macOS (WKWebView) と Windows (WebView2) ではディスプレイ接続が必須です。headless 環境 (SSH 越しなど) では動作しません。ただし通常のデスクトップ環境であれば、ウィンドウは画面外に配置されるため見えません。

### 環境変数で雑音を抑える

headless で WebView を動かすと、GPU やアクセシビリティバス関連の警告が stderr に出ます。以下の環境変数で抑制しています。

```rust
// GPU 合成を無効化し、ソフトウェアレンダリングを強制
std::env::set_var("WEBKIT_DISABLE_COMPOSITING_MODE", "1");
std::env::set_var("LIBGL_ALWAYS_SOFTWARE", "1");
// AT-SPI アクセシビリティバスへの接続を抑止
std::env::set_var("NO_AT_BRIDGE", "1");
```

## なぜ Mermaid でこれが成立するのか

「wry で headless CLI」は汎用テクニックに聞こえますが、実際にうまくハマる条件は限られます。gazu / sekien が成立するのは、Mermaid が以下の条件をすべて満たすからです。

1. **入力がテキスト** — Mermaid 記法という DSL で図を記述するため、CLI の入力として自然に扱える
2. **出力もテキスト** — mermaid.js が DOM 操作で SVG (XML テキスト) を組み立て、それを取り出すだけ。WebView の描画エンジンの差が結果に入り込まない
3. **ブラウザ JS が必須** — mermaid.js は DOM に依存しており、Node.js 単体では動かない。だからこそ wry で OS ネイティブの WebView を使う意味がある

他の候補を考えてみると、どれかの条件が欠けます。

- **D3.js** — ブラウザ JS + SVG 出力だが、汎用ライブラリなので「テキスト → 図」の CLI にならない (条件 1 が欠ける)
- **Chart.js** — Canvas ベースで PNG 出力。WebView の描画結果がそのまま出力になるため、エンジン差が問題になる (条件 2 が欠ける)
- **PlantUML, Graphviz** — Java や C で自前レンダリングするため、そもそもブラウザが不要 (条件 3 が欠ける)

wry + tao を Tauri の外で使うこと自体は可能ですが、Chromium バンドルに対する明確な優位性が出るのは、これらの条件が揃ったときだけです。Mermaid はその特異な交差点にいました。

## まとめ

wry + tao は Tauri 専用ではなく、単体で使える WebView ランタイムです。ただし headless CLI としてハマるかどうかはユースケース次第です。Mermaid は「テキストから図を生成する Diagram as Code ツールで、出力が SVG で、ブラウザ JS が必要」という条件がすべて揃った稀有な例でした。同じ条件が揃う場面があれば、このアプローチは劇的に効くかもしれません。

- [gazu](https://github.com/olibrauma/gazu) — Pandoc 用 Mermaid フィルター
- [sekien](https://github.com/olibrauma/sekien) — Mermaid → SVG CLI & ライブラリ
