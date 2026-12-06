> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `pg_track_settings` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `pg_track_settings/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# pg_track_settings — Windows x64

pgextwin is the issuer for **unofficial Windows x64 builds** of [pg_track_settings](https://github.com/rjuju/pg_track_settings), packaged from the official upstream source (`2.1.2`, commit `36a23f3c6d684c40140da1a24b1c3ee0e707b77a`). pg_track_settings tracks PostgreSQL configuration and per-database/role setting changes over time, along with server restart timestamps.

## Compatibility

Target PostgreSQL majors for this repository: **15–18** (`windows-x64`).

`pg_track_settings` is a **SQL-only extension** (`default_version = '2.1.2'`) with no native DLL and no `shared_preload_libraries` requirement.

## Installation

1. Back up your installation and review the [upstream pg_track_settings documentation](https://github.com/rjuju/pg_track_settings).
2. Extract the ZIP matching your PostgreSQL major and copy `share/extension/` contents (`pg_track_settings.control` and `pg_track_settings--*.sql`) into your PostgreSQL `share/extension/` directory.
3. Run `CREATE EXTENSION pg_track_settings;` in each database that needs the extension.

## License

This is an independent, unofficial Windows package; see [LICENSE](LICENSE) for the upstream license notice.
