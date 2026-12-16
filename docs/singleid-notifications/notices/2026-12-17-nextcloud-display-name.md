# Nextcloud連携における表示名の仕様変更のお知らせ

文書更新日:2026-12-17

NextcloudとのSAML連携で、表示名に使用する属性 `fullname` の値が変更されました。

Nextcloudの**SSOとSAML認証**設定で、**表示名にマップする属性**に `fullname` を設定している場合、表示名は姓（英字）のみになります。

名と姓の両方を英字で表示するには、設定値を `firstName lastName`（半角スペース区切り）に変更してください。詳しくは[NextcloudのSAML認証設定](../../singleid-appguide/nextcloud.md#nextcloudのsaml認証設定)をご覧ください。
