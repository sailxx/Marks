[English](README.md) · [العربية](README.ar.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · **日本語** · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

<div align="center">


<br>

<img src="assets/readme/hero-en.svg" width="100%" alt="Marks — Brave のブックマークを 1 つのポップアップに表示">

<a href="https://github.com/sailxx/Marks/archive/refs/heads/main.zip"><img src="assets/readme/cta-en.svg" height="52" alt="ダウンロード ZIP"></a>

</div>

Marks では、1 つのポップアップから Brave ブックマークを開いたり、追加したり、削除したりできます。最新のブックマークが最初に表示され、明るいテーマと暗いテーマをサポートし、ネットワーク接続や外部依存関係なしで動作します。

<img src="assets/readme/controls-en.svg" width="100%" alt="クリック — 開く、Ctrl+クリック — 背景、✕ — 削除、+ 追加 — 現在のタブを保存">

## コントロール

| アクション | 結果 |
| --- | --- |
| ブックマークをクリックします | 新しいタブで開きます。 |
| `Ctrl` + ブックマークをクリック | バックグラウンドタブで開きます。 |
| ✕を選択して確定 | ブックマークを削除します。 |
| 選択 `+ Add` | 現在のタブをブックマークとして保存します。 |

## インストール

1. ダウンロード [ZIP](https://github.com/sailxx/Marks/archive/refs/heads/main.zip) そして開梱します。
2. 開ける `brave://extensions` そして開発者モードをオンにします。
3. 選択 **開梱した状態でロードする**, 次に、以下が含まれるフォルダーを選択します `manifest.json`.

Marks は 3 つの権限を使用します。 `bookmarks` ブックマークを管理します, `activeTab` 追加フォームの現在のタブを読み取り、 `favicon` ウェブサイトのアイコンを表示します。
