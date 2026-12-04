# BizBoost ダウンロード（Windows・Mac）

BizBoost のセットアップ（Windows `BizBoostSetup.exe`・Mac `BizBoostSetup.dmg`）の公式ダウンロード置き場です。

## ダウンロード（常に最新版）

- **Windows**: https://github.com/mikoto-co-jp/bizboost-download/releases/latest/download/BizBoostSetup.exe
- **Mac**: https://github.com/mikoto-co-jp/bizboost-download/releases/latest/download/BizBoostSetup.dmg
- **SHA256（改ざん確認用）**: https://github.com/mikoto-co-jp/bizboost-download/releases/latest/download/SHA256SUMS.txt

## 仕組み（運用者向け）

このリポの 3 本の workflow は **`yamatovision/bluelamp-download` の同名の workflow を `uses` で呼ぶだけ**です（箱 n=6105）。BlueLamp 版と BizBoost 版は同じ 1 本の道から出ます＝片方だけ古くなりません。
ビルド元は BlueLamp と同じ 1 つのコードベース `yamatovision/bluelamp-installer`（private）の `main` で、フォークではありません。
版で違う値（成果物の名前・署名の表示名・URL・出す先のリポ）は呼ばれる側の `.github/scripts/brand.sh` の表だけが持ちます（⛔ このリポに写さない）。

| workflow | 起動 | 作る物 |
|---|---|---|
| `release-macos.yml` | 手動 dispatch のみ | `build/build-mac.sh --brand bizboost` → 署名・公証（App Store Connect の API 鍵）・staple → pre-release `mac-<sha7>`（dmg） |
| `build-release.yml` | 毎日 06:47 JST の自動検知＋手動 dispatch | `build/build.ps1 -Brand bizboost`（内側と外側を署名）→ `mac-<sha7>` の dmg を取り込み → pre-release `build-<sha7>`（exe・dmg・SUMS の 3 点）。GA は作らない |
| `promote-release.yml` | 手動 dispatch のみ | 検証した `build-<sha7>` を GA（releases/latest）へ昇格。**GA を作る経路はこれ 1 本だけ** |

撃つ順: `gh workflow run release-macos -R mikoto-co-jp/bizboost-download` → `gh workflow run build-release -R mikoto-co-jp/bizboost-download` → 検証 → `gh workflow run promote-release -R mikoto-co-jp/bizboost-download -f tag=build-<sha7>`

- 秘密はこのリポに置いたまま、呼ぶときに明示で渡します（`secrets: inherit` は org を越えないため）: `INSTALLER_DEPLOY_KEY`・`GCP_WORKLOAD_IDENTITY_PROVIDER`・`GCP_SIGNING_SERVICE_ACCOUNT`・`APPLE_CERTIFICATE`・`APPLE_CERTIFICATE_PASSWORD`・`APPLE_API_KEY_P8`。欠けていると呼ばれる側の最初のジョブ（preflight）で名前を出して赤で落ちます
- 一時 keychain のパスワードは秘密に置かず、job の中で使い捨ての乱数を作ります
- GCP の Workload Identity の provider は `bizboost-download-provider`（このリポの repository_id 一致 かつ `ref == refs/heads/main`）。⇒ **dispatch は main からだけ通ります**

## コード署名

`BizBoostSetup.exe` は **GlobalSign OV コードサイニング証明書 `CN=MIKOTO, K.K.`**、`BizBoostSetup.dmg` は **Developer ID Application: MIKOTO, K.K.** で署名されます。

🚨 **署名者は「株式会社命」であり、BizBoost の提供元表記（株式会社グローバルイノベーションズ）とは異なります。**
これは意図的な決定です（主君裁定 2026-09-02：GI 名義の証明書は取得しない）。

- Windows の秘密鍵は **GCP Cloud KMS の HSM 内**にあり、リポジトリにも GitHub Secret にも存在しません
- 署名時に埋め込む証明書チェーン（**公開情報**）は `yamatovision/bluelamp-download` の `codesign/full-chain.pem` を使います（このリポには写しを持ちません）
- **署名構成の正本は `yamatovision/bluelamp-download` の `codesign/README.md`**（ここに写すと 2 つの説明が別々に古くなるので写していません）

