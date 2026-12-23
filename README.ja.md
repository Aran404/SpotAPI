<p align="center">
  <img src="assets/spotapi-icon.svg" width="112" alt="SpotAPI ロゴ">
</p>

<h1 align="center">SpotAPI</h1>

<p align="center">
  <strong>型付き・非同期 Python API で Spotify アプリを作ろう。</strong>
</p>

<p align="center">
  Spotify の公開カタログ、プレイリスト、接続されたプレーヤーを扱えます。<br>
  <strong>公開データの利用に開発者アプリや API キーは不要です。</strong>
</p>

![ターミナルから実際の Spotify プレーヤーを操作する SpotAPI Connect](assets/cli-connect-demo.gif)

<p align="center"><sub>Connect · ターミナルから既存の Spotify プレーヤーで検索、ナビゲート、操作ができます。音声を再生するのは Spotify で、SpotAPI は操作コマンドを送信します。</sub></p>

Connect を起動します:

```bash
python -m pip install "spotapi[connect,browser]"
python -m playwright install chromium
python -m spotapi connect
```

これらのコマンドで初回のブラウザサインインを準備できます。すでに `SPOTIFY_COOKIE` または保存済みの Connect プロファイルがある場合は、`spotapi[connect]` のみをインストールし、ブラウザのダウンロードを省略できます。

<p align="center">
  <a href="#はじめに">はじめに</a> ·
  <a href="#ターミナルで探索する">探索</a> ·
  <a href="#python-で開発する">Python API</a> ·
  <a href="https://the-open-odyssey.pages.dev/docs/spotapi/">ドキュメント</a> ·
  <a href="SPONSORSHIP.md">スポンサー</a>
</p>

<p align="center">
  <a href="https://discord.gg/vcFvvTuQzn"><img src="https://img.shields.io/badge/Discord-Join_The_Open_Odyssey-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="Discord で The Open Odyssey コミュニティに参加"></a>
</p>

<p align="center">
  <strong>言語:</strong> <a href="README.md">English</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.es.md">Español</a> · <a href="README.fr.md">Français</a> · 日本語
</p>

## はじめに

Python 3.11 以上が必要です。まずは実際に検索してみましょう。Spotify へのログイン、Client ID、設定は一切不要です。

```bash
python -m pip install spotapi
python -m spotapi search "Daft Punk"
```

Python で同じ API を使えます:

```python
import asyncio
from spotapi import Public

async def main():
    results = await Public.search("Daft Punk", limit=5)
    for track in results.tracks:
        print(track.name, track.uri)

asyncio.run(main())
```

[その他の Python の例](#python-で開発する) · [プレイリストの監査と CSV エクスポート](examples/playlist_audit.py) · [API キー不要の Python ガイド](docs/no-api-key.md)

初回のリクエストでは Web プレーヤーのクエリを検出してキャッシュするため、時間がかかる場合があります。

インタラクティブなターミナルエクスプローラーを試してみましょう:

```bash
python -m pip install "spotapi[demo]"
python -m spotapi discover "Daft Punk"
```

サインインせずに、検索結果、アートワーク、Spotify リンクをナビゲートできます。[Discover の例](https://github.com/Aran404/SpotAPI/blob/main/examples/discover.py) · [トラブルシューティング](https://the-open-odyssey.pages.dev/docs/spotapi/troubleshooting/)

## ターミナルで探索する

CLI は検索だけではありません。アーティストの確認、トラックのクレジットの取得、公開プレイリストの一覧表示ができます:

```bash
python -m spotapi search "Daft Punk" --type artist --json
python -m spotapi get SPOTIFY_URL
python -m spotapi playlist items PLAYLIST_ID --limit 10
```

これらは開発者 API キーなしで動作します。アカウント操作 (お気に入りの曲、非公開プレイリスト、既存の Spotify プレーヤーの操作) には、ご自身の Spotify セッションが必要です。[アカウントガイド](https://the-open-odyssey.pages.dev/docs/spotapi/account/)と[プレーヤーガイド](https://the-open-odyssey.pages.dev/docs/spotapi/player/)を参照してください。

### Connect: Spotify プレーヤーを操作する

Connect は、検索、デバイス選択、次に再生する曲、再生操作、ライブアクティビティログを、キーボード操作しやすい 1 つのターミナルセッションにまとめます。サインイン済みの既存の Spotify プレーヤーを操作するもので、トラックのストリーミング、ダウンロード、復号は**行いません**。

`search Daft Punk`、`queue 1`、`pause`、`next`、`seek 1:30` が使えます。`Ctrl+P` でコマンドパレットが開きます。デバイスの選択や設定は [Connect ガイド](docs/connect.md)を参照してください。

## その他の機能を見る

SpotAPI は、同じライブラリで構築されたデスクトップ音楽エクスプローラー **Studio** も支えています。トラックを開き、クレジットを確認し、アーティストやアルバムをフォローし、タイミング付きの歌詞を表示できます。接続された Spotify プレーヤーがあれば、歌詞をクリックしてその行まで再生位置をシークできます。

![SpotAPI Studio デスクトップアプリケーションのプレビュー](examples/studio/preview.png)

[歌詞同期のデモを見る (GIF、約 11 MB)](assets/lyrics-sync-demo.gif) · Studio 自体は Spotify のトラック全体をストリーミングしません。

```bash
python -m pip install "spotapi[studio]"
python -m spotapi studio
```

Studio はネイティブの WebView を使用します。プラットフォームの要件と Spotify へのサインインについては [Studio のセットアップ](https://the-open-odyssey.pages.dev/docs/spotapi/studio/)で説明しています。歌詞を利用できるかどうかはソースとアカウントの権利によって異なります。シークには認証済みで操作可能なプレーヤーが必要です。

## SpotAPI を支援する

スポンサーは SpotAPI の無料提供を支え、メンテナンス、テスト、ドキュメントの資金を提供します。**30 日間の掲載は $50 から、注目枠は $79 から。** [プランと申し込みの詳細を見る](SPONSORSHIP.md)。

<details open>
<summary><strong>スポンサー</strong></summary>

<!-- Each sponsor gets a separate table. Add new cards before the closing details tag. -->

<table>
  <tr>
    <td width="100%">
      <p align="center"><a href="https://proxys.io/?refid=463043"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/sponsors/proxys-light.webp"><img src="assets/sponsors/proxys-dark.webp" width="220" alt="PROXYS.IO"></picture></a></p>
      <p>2016 年から 240 以上の国で住宅用、モバイル、ISP、データセンターの各プロキシを提供。柔軟な IP ローテーション、HTTP(S)/SOCKS5 対応、API アクセス、開発者や自動化プロジェクト向けの無料トライアルが利用できます。</p>
      <p><strong>SpotAPI ユーザー限定割引:</strong> <code>SPOT</code> — データセンタープロキシが 10% オフ; <code>SPOTREZ</code> — GB 単位で課金される住宅用プロキシが 35% オフ。</p>
      <sub>有料スポンサー · アフィリエイトリンク。購入により SpotAPI が報酬を受け取る場合があります。</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="100%">
      <p align="center"><a href="https://www.rapidproxy.io/?code=Z89BQULDV"><img src="assets/sponsors/rapidproxy.webp" width="220" alt="RapidProxy"></a></p>
      <p>Python による自動化と Web データ収集向けの信頼性の高い住宅用プロキシ。9,000 万以上の IP、世界各地の地域指定、ローテーションと固定セッション、HTTP(S)/SOCKS5 に対応。</p>
      <sub>有料スポンサー · アフィリエイトリンク。購入により SpotAPI が報酬を受け取る場合があります。</sub>
    </td>
  </tr>
</table>

</details>

## Python で開発する

関連する操作にはカタログセッションを再利用します:

```python
import asyncio
from spotapi import Catalogue


async def main() -> None:
    async with Catalogue() as spotify:
        results = await spotify.search("Daft Punk")
        if results.artists:
            artist = await spotify.get_artist(results.artists[0].uri)
            print(artist.name)


asyncio.run(main())
```

**大規模なプレイリストを扱っていますか？** [最大 10,000 件のプレイリスト内の項目を監査し](examples/playlist_audit.py)、重複したトラックや利用できない項目を特定して CSV にエクスポートできます。この例はプレイリスト全体をメモリに読み込まず、結果をページ単位で処理します。リポジトリをチェックアウトした環境で実行してください。

### 次のステップ

| 作りたいもの | まずはここから |
|---|---|
| 音楽検索や公開メタデータのツール | [公開カタログ](https://the-open-odyssey.pages.dev/docs/spotapi/catalogue/) |
| 重複トラックを正しく扱うプレイリスト整理ツール | [Playlist API](https://the-open-odyssey.pages.dev/docs/spotapi/account/) |
| 再生中の曲のライブ表示やコントローラー | [プレーヤーの例](https://github.com/Aran404/SpotAPI/blob/main/examples/player.py) |
| 個人用の音楽ダッシュボード | [アカウントと統計](https://the-open-odyssey.pages.dev/docs/spotapi/account/) |
| テンポとハーモニックキーを使った DJ クレート | [Playlist crate](https://github.com/Aran404/SpotAPI/blob/main/examples/playlist_crate.py) |
| 実験的なローカル音楽レコメンダー | [Taste Lab](https://github.com/Aran404/SpotAPI/blob/main/examples/taste_lab/README.md) |

## SpotAPI を選ぶ理由

- **認証情報なしで始められます。** 公開カタログの検索とメタデータの取得に Spotify 開発者アプリは不要です。
- **型付きの非同期の結果。** 辞書のキーを推測する代わりに Python のモデルを扱えます。
- **明示的な I/O。** モデルを読み取っても、別の HTTP リクエストが暗黙に発生することはありません。
- **読み取り専用のメタデータにとどまりません。** 認証済みのセッションがあれば、保存した音楽の管理、プレイリスト内の項目の編集、既存プレーヤーの操作ができます。
- **探索のための設計。** コードに組み込む前に、CLI、Discover、Studio を使って機能を把握できます。

SpotAPI は非公式の Spotify Web プレーヤーのエンドポイントを使用しているため、Spotify がそれらのエンドポイントを変更すると動作が変わる可能性があります。あらゆるユースケースで公式の Web API の代わりになるものでは**なく**、公開データへのアクセスと認証済みの再生へのアクセスは別物です。[API を比較する](https://the-open-odyssey.pages.dev/docs/spotapi/from-spotipy/) · [検証の範囲](https://the-open-odyssey.pages.dev/docs/spotapi/release-checks/#boundaries)

## ドキュメントと移行

[クイックスタート](https://the-open-odyssey.pages.dev/docs/spotapi/quickstart/) · [API リファレンス](https://the-open-odyssey.pages.dev/docs/spotapi/reference/) · [Spotipy から移行する](https://the-open-odyssey.pages.dev/docs/spotapi/from-spotipy/) · [CLI とディスカバリー](https://the-open-odyssey.pages.dev/docs/spotapi/discovery/) · [トラブルシューティング](https://the-open-odyssey.pages.dev/docs/spotapi/troubleshooting/)

**v1 からアップグレードしますか？** SpotAPI 2 は非同期ファーストで、互換性のない変更を含みます。既存の v1 アプリは移行中に `spotapi==1.2.8` に固定するか、新しい同期スクリプトでは `SyncCatalogue` を使用できます。[移行ガイド](MIGRATION.md)をお読みください。

## コントリビューション

バグ報告、再現可能な Issue、よく考えられたコントリビューションを歓迎します。[コントリビューション](CONTRIBUTING.md) · [テスト](tests/README.md) · [法的通知](LEGAL_NOTICE.md) · [GPL-3.0](LICENSE)

SpotAPI が何かを作る助けになったら、他の開発者が見つけやすくなるよう**[リポジトリにスターを付けてください](https://github.com/Aran404/SpotAPI)**。
