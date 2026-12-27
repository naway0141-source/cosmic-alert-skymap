<!--
Title: 宇宙速報 天球マップ / Cosmic Transient Sky Map
Author: Yukinari NAWA & GEMINI & MUSE
Created: 2026
License: MIT License
-->

# 宇宙速報 天球マップ / Cosmic Transient Sky Map

ガンマ線バースト（GRB）・重力波・超新星・ニュートリノ・高速電波バースト（FRB）の発生位置を、88星座の星座線入り天球図の上にプロットするウェブアプリです。GCN（General Coordinates Network）の速報を自動収集し、毎時更新しています。

A web app plotting gamma-ray bursts, gravitational-wave events, supernovae, neutrinos and fast radio bursts on a celestial sphere with the 88 constellations. Alerts from GCN are collected automatically and refreshed hourly.

## 使い方 / Usage

- GitHub Pages: https://naway0141-source.github.io/cosmic-alert-skymap/
- ドラッグで回転、ホイール／ピンチでズーム
- 右上のボタンで日本語／英語を切替
- イベント一覧をクリックするとその位置へカメラ移動し詳細を表示
- `?event=ID` で特定イベントへのディープリンク、`?lang=en` で英語起動
- デフォルトは major イベントのみ表示。「小イベントも表示」トグルで minor も表示

## 表示の約束 / Display rules

- GRB（橙）: 円＝誤差半径（表示下限0.9°）
- 重力波（水色）: 円＝位置領域の等価半径
- 超新星（マゼンタのダイヤ）、ニュートリノ（緑の三角）、FRB（金のリング）
- 新しいイベントほど明るく、最新の major イベントは脈動
- 観測地依存の表示（高度・方角）は入れていません

## データ / Data

イベントは GCN 速報（Fermi GBM、IceCube、CHIME、ADAPT 等）から自動収集しています。星座データはヒッパルコス星表に基づきます。

## ライセンス / License

MIT License
