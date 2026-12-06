# SingleIDの耐量子暗号（PQC）への対応について

文書更新日:2026-12-06

SingleIDでは、サービスの通信と電子証明書を用いた認証について、耐量子暗号（PQC）への対応を検討しています。**2027年2月上旬を目途に、対応方針と今後のスケジュールを公表する予定です。**

## 背景

2026年12月2日、米国の主要テクノロジー企業9社は、米国国立標準技術研究所（NIST）が標準化した耐量子暗号への移行を加速するよう求める米国政府の指針を支持する[共同声明（OpenAI掲載、英語）](https://openai.com/index/joint-statement-post-quantum-cryptography/)を発表しました。

12月5日には、AnthropicとOpenAIが[共同声明（Anthropic掲載、英語）](https://www.anthropic.com/news/joint-statement-cryptography)を発表しました。両社の研究者は、未公開のAIモデルを評価する中で、インターネットで使われている一部の暗号技術に数学的な弱点を別々に発見したと報告しています。両社は、この発見はNISTの耐量子暗号標準には影響せず、一般の利用者への差し迫った脅威でもないとの見解を示しています。一方で、自社システムの耐量子暗号への移行を数年先から2027年上半期に前倒しし、重要なシステムではさらに早く移行を完了する方針です。

## SingleIDで使用している証明書

SingleIDのWebシステムとクラウドRADIUSでは、Let's Encryptが発行するサーバ証明書を使用しています。

SingleIDの認証局は、お客様の端末で認証に使用するクライアント証明書に加え、サーバ証明書も発行しています。たとえば、[FortiGateのリモートアクセスVPN設定例](../../singleid-pocguide/fortigate/vpn-group-password-cert-ikev2.md)では、VPNクライアントがFortiGateを認証するために、SingleIDが発行したサーバ証明書を使用します。

Let's Encryptが提供を予定している新形式の証明書については、利用端末やネットワーク機器の対応状況を踏まえて採用時期を判断します。

## 2027年2月上旬の公表に向けた取り組み

* **通信の鍵交換**：利用端末やネットワーク機器からSingleIDへの接続と、SingleIDから外部サービスへの接続について、現在の鍵交換方式を確認し、移行に必要な変更を整理します。
* **電子証明書による認証**：無線LAN、有線LAN、VPN、Webサービスへのログインについて、サーバ証明書とクライアント証明書をどこで発行し、どこで検証するかを整理します。OS、ネットワーク機器、認証局、連携サービスの対応状況を確認し、お客様の環境で確認が必要な項目を明らかにします。

調査結果をもとに、優先して取り組む機能と検証の順序を決め、2月上旬に公表する対応計画に反映します。新たな知見や関連製品の対応状況を踏まえて優先順位と実施時期を見直し、早期対応が必要と判断した場合は、公表予定を待たずに本ページでお知らせします。

お客様に設定変更や証明書の更新をお願いする場合は、対象環境と必要な手順を併せてご案内します。

## 関連製品・サービスの対応状況

最終確認日：2026年12月6日

SingleIDのWebポータル、[クライアント接続設定](../../singleid-pocguide/clients/index.md)、[Microsoftクラウド連携](../../singleid-adminguide/microsoft_entra/index.md)、[ネットワーク機器連携](../../singleid-pocguide/index.md)に関連する各社の発表をまとめています。

鍵交換への対応は、耐量子署名を使った証明書による認証への対応を意味しません。以下はSingleIDとの組み合わせでの動作確認結果ではありません。表の「—」は、このお知らせに掲載する情報がないことを示し、製品が非対応であることを示すものではありません。

| 製品・サービス | 通信の暗号化（鍵交換） | 証明書による認証・配布 |
| :--- | :--- | :--- |
| Google Chrome | Chrome 131以降はTLS 1.3の[ハイブリッド鍵交換（X25519MLKEM768）](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html?m=0)に対応しています。 | Googleは2027年3月15日から、ECDSA P-256鍵の認証局を証明書チェーンに含むWebサイトを、Chromeで[既定の信頼対象から外す予定](https://blog.google/security/keeping-https-connections-safe-in-chrome/)です。 |
| Microsoft Edge | デスクトップ版Edge 131以降はTLS 1.3の[ハイブリッド鍵交換](https://techcommunity.microsoft.com/blog/post-quantum-crypto-tech-blog/browsers-and-post-quantum-cryptography/4579454)に対応しています。 | — |
| Apple | iOS 26、iPadOS 26、macOS Tahoe 26などでは、対応サーバとの[TLS 1.3接続でX25519MLKEM768](https://support.apple.com/ja-jp/122756)を使用できます。 | — |
| Mozilla Firefox | X25519MLKEM768に対応しています。Mozillaは、ハイブリッド鍵交換が使えない場合に[P-384を優先する方針](https://blog.mozilla.org/en/mozilla/post-quantum-transition/)を公表しています。 | — |
| Let's Encrypt | — | 耐量子署名ML-DSAを使う新形式の証明書（Merkle Tree Certificates、MTC）は、[2027年2月上旬の一般提供が目標](https://letsencrypt.org/2026/12/03/crypto-algorithms)です。現行のECDSAルートCA・中間CAの鍵はP-384です。 |
| Microsoft Windows | Windows 11 24H2以降の[TLS機能](https://techcommunity.microsoft.com/blog/microsoft-security-blog/preparing-for-a-post-quantum-future-with-tls-in-windows/4572619)は、2026年10月の更新でML-KEM鍵交換に対応しています。 | 同じ更新でTLSのML-DSA証明書による認証に対応しています。この発表だけでは、802.1X接続時のEAP-TLSでの対応は確認できません。 |
| Microsoft Entra・Intune | — | 利用できる証明書は[Microsoft Entra CBA](https://learn.microsoft.com/ja-jp/entra/identity/authentication/concept-certificate-based-authentication)と[IntuneのSCEP証明書プロファイル](https://learn.microsoft.com/ja-jp/intune/device-configuration/certificates/scep-profiles)の資料を参照してください。耐量子証明書への対応は、WindowsのTLS機能とは別に確認が必要です。 |
| Fortinet FortiGate | FortiOS 7.6.6の資料では、[IKEv2のハイブリッド鍵交換](https://docs.fortinet.com/document/fortigate/7.6.6/administration-guide/229631/post-quantum-cryptography-for-ipsec-key-exchange)を案内しています。 | FortiOS 8.0.0の資料では、[IKEv2のML-DSA・SLH-DSAによる署名認証](https://docs.fortinet.com/document/fortigate/8.0.0/new-features/316673)を案内しています。設定例は拠点間VPNです。リモートアクセスVPNでのFortiClientやSingleIDの証明書との組み合わせは別途確認が必要です。 |

SingleIDとの連携に関係する情報が各社から公表され次第、製品・サービスを随時追加します。
