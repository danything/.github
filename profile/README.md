<div align="center">

# Doa（ドゥエー）

自宅のKubernetesクラスタ（Talos Linux）と、その上で動かしているものの置き場。

[![Website](https://img.shields.io/badge/doany.io-000000?style=for-the-badge&logo=dotnet&logoColor=white)](https://doany.io)
[![Blog](https://img.shields.io/badge/Blog-FF5D01?style=for-the-badge&logo=rss&logoColor=white)](https://doany.io/blog/)
[![Contact](https://img.shields.io/badge/Contact-EA4335?style=for-the-badge)](https://doany.io/contact/)

📍 Japan

</div>

---

## About

Doaは個人事業の屋号です。事業内容・自社サービス・実績は[doany.io](https://doany.io)にまとめています。ここはそのソースの置き場です。

構成はArgo CDのGitOpsに寄せていて、マニフェストをpushすればクラスタに反映されます。

- Talos Linux（1ノード）+ Argo CD + Cilium（Gateway API）。秘密はSOPSで暗号化してgitに置き、ノードの設定もgitで持ち、Cloudflare・Entra ID・NetBirdの設定はPulumiで持つ
- 各リポジトリの`deploy/argocd.yaml`をArgo CDのApplicationSetが見つけてデプロイする
- 公開リポジトリはGitHub ActionsでビルドしてGHCRへ、非公開のもの（[自社サービス](https://doany.io/#services)のトドロク・tama）は自宅の[Forgejo](https://forgejo.org/)のActionsでビルドして同じForgejoのレジストリへ

## Repositories

### インフラ/ホームラボ

| Repository | 概要 |
| --- | --- |
| [**gitops**](https://github.com/danything/gitops) | 自宅のクラスタのマニフェスト。セルフホストのアプリ（Forgejo、Matrix、AdGuard Home、NetBird、Headlamp、Rybbit、Renovate、external-dns、SMTPリレーなど）と、クラスタを組む層（Talosのmachine config、Argo CD、Cilium、cert-manager）。秘密はSOPS、バックアップはVolSync（restic → R2）、Pulumiと建て直しの手順も |
| [**mado**](https://github.com/danything/mado) | OIDCでログインして、ブラウザからRDPする小さなゲートウェイ。Intel AMTの機械とTalosのノードも並べられる。クラスタが落ちたときの入口にも使っている |
| [**genkan**](https://github.com/danything/genkan) | compose.yml 1枚のリバースプロキシ。ローカルの`*.localhost`も本番のドメインも同じ設定で振り分ける |
| [**wslc-compose**](https://github.com/danything/wslc-compose) | `compose.yaml`をWSLコンテナ（`wslc`）で動かす。docker composeのよく使う範囲を依存クレートなしのRustで。wingetで入る |

### アプリケーション

| Repository | 概要 |
| --- | --- |
| [**denpa**](https://github.com/danything/denpa) | 自宅用のテレビ録画サーバ。TypeScript + Svelteの本体と、C#のチューナーエージェント（MPL-2.0） |
| [**denpa-tv**](https://github.com/danything/denpa-tv) | denpaをAndroid TV / Google TVで観るアプリ。Jetpack Compose for TV |
| [**denpa-font**](https://github.com/danything/denpa-font) | 字幕・データ放送・番組表向けの等幅の丸ゴシック。BIZ UDゴシックの角を丸め、ARIBの記号を描き足したもの（OFL） |
| [**denpa-hub**](https://github.com/danything/denpa-hub) | 各家庭のdenpaから使う共通のサーバ。いまはニコニコOAuthの中継 |
| [**outboard**](https://github.com/danything/outboard) | PCIe x1のチューナーカードをUSB-Cの電源で外に置く基板（試作前・未検証、CERN-OHL-S-2.0） |
| [**sonae**](https://github.com/danything/sonae) | 地震・津波などの情報を家のサーバーで受けて、ブラウザとWeb Pushで知らせる。SvelteKit + Bun、VOICEVOXで読み上げ、Helm chartと1行のインストーラ付き |
| [**site**](https://github.com/danything/site) | [doany.io](https://doany.io)のソース。ページ・[ブログ](https://doany.io/blog/)・コメント・お問い合わせを、ASP.NET Core + RazorSlicesのNative AOTの1つの実行ファイルで返す。見た目は[Blades](https://blades.dev/) |
| [**ashi**](https://github.com/danything/ashi) | AIに、足を。話しかけられなくても自分で問いを選んで調べ、ノートと日記を残して休むAI。頭はClaude API、足（ループ・予算・ガードレール）はASP.NET Core + RazorSlicesのNative AOT |
| [**aizuchi**](https://github.com/danything/aizuchi) | チャットで相槌を打つAIボット。コネクタ（Slack）・LLMプロバイダ（Claude）・道具（GitHub、OpenProjectなど）を差し替えられる.NET Native AOTの器で、Helm chart付き |
| [**lgtm**](https://github.com/danything/lgtm) | [l.doany.io](https://l.doany.io)。画像を放り込むとLGTMを敷き詰めたwebpにして、貼り付け用のMarkdownを返す |
| [**yuzuriha**](https://github.com/danything/yuzuriha) | [y.doany.io](https://y.doany.io)。0円物件を掲載サイトから集めて、衛星写真の地図に載せる |
| [**koukan**](https://github.com/danything/koukan) | 家のひかり電話のPBX。ホームゲートウェイの内線として登録し、スマホの内線で受けてかける。留守電とFAXは画面（PWA）で見て、届いたら通知する。.NET |
| [**kamishibai**](https://github.com/danything/kamishibai) | 台本（Markdown）から解説動画の声（VOICEVOX）・字幕・絵を作り、DaVinci ResolveのタイムラインかMP4に書き出す道具。Rust |

## Tech Stack

<div align="center">

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Talos Linux](https://img.shields.io/badge/Talos%20Linux-FF7300?style=flat-square&logo=talos&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Cilium](https://img.shields.io/badge/Cilium-F8C517?style=flat-square&logo=cilium&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Forgejo](https://img.shields.io/badge/Forgejo-FB923C?style=flat-square&logo=forgejo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Renovate](https://img.shields.io/badge/Renovate-1A1F6C?style=flat-square&logo=renovate&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Pulumi](https://img.shields.io/badge/Pulumi-8A3391?style=flat-square&logo=pulumi&logoColor=white)

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET%20Native%20AOT-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Svelte](https://img.shields.io/badge/Svelte-FF3E00?style=flat-square&logo=svelte&logoColor=white)
![Bun](https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

</div>

---

<div align="center">

**[doany.io](https://doany.io)**・[ブログ](https://doany.io/blog/)・[お問い合わせ](https://doany.io/contact/)

</div>
