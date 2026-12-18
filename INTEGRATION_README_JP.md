# Chibiaoiro/openwrt-ckb01 への LTE 移植 (baiyunquan 版から)

## できたこと / できなかったこと

このチャット環境では、OpenWrt の実ビルド(カーネルのコンパイル、
GitHub Actions 相当のビルド)と実機フラッシュテストはできません。
その代わりに、両方のリポジトリを実際に clone し、ファイル単位で
比較した上で、**実際に適用できるオーバーレイ(パッケージ・設定・
README)** をこの場で作成しました。これを Chibiaoiro/openwrt-ckb01
の fork に重ねて、既存のビルド手順(`build.sh` または GitHub Actions)
でビルドしてください。

## 調査で分かったこと

1. **MHI/MSI の基礎部分は既に共有済みです。**
   Chibiaoiro の `patches/0997-ckb01-dts-msi-gicv2m.patch` のコメントに
   「(baiyunquan's A/B-verified fix, shared via GitHub issue 2026-12-04.)」
   と明記されており、GICv2m/MSI修正は両者で既に一致しています。
   `0995-mhi.patch` / `0996-...-no-runtime-pm.patch` も Chibiaoiro 側に
   既にあり、MHI自体のブリングアップは重複して持ち込む必要はありません。

2. **足りないのは LTE データ経路のユーザー空間部分だけです。**
   baiyunquan 側の `packages/ckb01-modem`(QMI/QRTR 制御デーモン、
   netifd プロトコル `ckb01_qmi`、SMS バックアップ等一式)が
   Chibiaoiro には存在しません。これが今回のLTE機能の本体です。

3. **ハートビートデーモンが重複しています(ビルドが壊れる原因)。**
   Chibiaoiro には既に `package/ckb01-heartbeat`(`ckb01-hb`、SDX55の
   ウォッチドッグへ応答する本体)があります。baiyunquan の
   `ckb01-modem` パッケージは `/etc/init.d/ckb01-heartbeat` という
   **同名のファイル**を別の目的(状態確認用の簡易Webページ、
   `169.254.10.1:19888`)でインストールしようとします。そのまま
   両方を入れると `opkg`/`ipkg` のファイル衝突でビルドが失敗します。
   → 本オーバーレイでは `ckb01-modem-status` にリネーム済みです。

4. **DHCPの問題の原因を特定しました。**
   Chibiaoiro が同梱する `files/etc/config/network` / `dhcp` は、
   実質 OpenWrt のデフォルトテンプレートのままです。LAN1・LAN2が
   両方とも `br-lan` に束ねられ、`wan` インターフェース自体が
   定義されていません。つまり**物理ポートのどちらに挿しても
   DHCPサーバーとして動作**し、既存のルーター配下に挿すと
   二重DHCP(rogue DHCP)になり、既存ネットワークの端末がIPを
   失ったり誤ったリースを受け取ったりします。
   → `files/etc/uci-defaults/99-ckb01-cellular-network` で、
   baiyunquan と同じ構成(LAN1→WAN、LAN2→LAN、cellular独立)に
   分離し、ファイアウォールゾーンも合わせて調整しました。

## 適用手順

1. このオーバーレイの `package/ckb01-modem/` を、Chibiaoiro の
   fork の `package/ckb01-modem/` としてコピーします。
2. `files/etc/uci-defaults/99-ckb01-cellular-network` を、同じ
   パスに配置します。
3. `config.seed.append` の内容を、Chibiaoiro の `config.seed` の
   末尾に追記します。
4. 通常どおり `build.sh`(または GitHub Actions)でビルドします。

## ビルド後、実機で必ず確認してほしいこと(未検証の部分)

- **`ckb01_qmi.sh` は netifd プロトコルスクリプトです。** 中身は
  baiyunquan 版のまま移植しているため、Chibiaoiro 側の起動順序
  (スティックレス起動・設定復元のタイミング)と競合しないか、
  実機で確認が必要です。特に `/etc/init.d/ckb01-modem` や
  `ckb01-radio` の起動順(`START=`)が、Chibiaoiro 独自の
  `ckb01-settings` / `ckb01-apps` の復元処理と噛み合うかは
  このチャットでは検証できていません。
- **データ通信そのものは、baiyunquan版のドキュメント内でも
  「経路の実装はしたが実際の疎通は未確認」とされています。**
  このリポジトリを移植しても、LTE接続が実際に確立する保証には
  なりません。
- あなたの本体は現在 **SIMロック(`code-required`)で止まっている**
  ため、このオーバーレイを適用しても、SIMロックが解除されない
  限りデータ通信は確立しません。これは今回の移植作業とは別の
  問題です。

## このオーバーレイに含めなかったもの

- `luci-app-ckb01-modem` / `modemmanager` 系パッケージは含めて
  いません。設定UIが欲しい場合は追加移植が必要です。
- カーネル側の config-default は変更していません。Chibiaoiro は
  既に modem/MHI を認識できているため(今回いただいたログの通り)、
  追加のカーネル CONFIG は不要と判断しました。
