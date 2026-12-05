# t-pot-aws

マルチハニーポットプラットフォーム [T-Pot](https://github.com/telekom-security/tpotce) を、AWS上に CloudFormation で構築するテンプレートです。

- 1つのスタックで、専用VPCの作成から T-Pot（Hive）の無人インストールまで行います
- ハニーポット用のポート（TCP/UDP 1〜64000）だけをインターネットに公開し、管理ポートは閉じたままにします
- 管理画面には AWS Systems Manager Session Manager のポートフォワードで入ります（キーペア不要）

> [!WARNING]
> - **自己責任で使ってください。** ハニーポットはインターネットからの攻撃を受けるためのサーバーです。乗っ取られる可能性をゼロにはできません。
> - **会社のアカウントでは使わず、個人の専用アカウントで使ってください。** 他のリソースがあるアカウントやVPCには置かないでください。
> - **ハニーポットには大事なデータを置かないでください。**
> - **AWSの利用料金がかかります。** 既定の構成（東京リージョン、t3.xlarge）で1日あたり約$6です。インスタンスを停止するだけでは料金が残るので、使い終わったらスタックごと削除してください。
> - T-Potは初期設定で、観測したデータをドイツテレコムのコミュニティ（[Sicherheitstacho](https://www.sicherheitstacho.eu/)）に送信します。

## 構成

```mermaid
flowchart LR
    attacker["🌐 インターネット<br>（攻撃者・スキャナー）"]
    pc["💻 ローカルPC<br>（ブラウザ）"]

    subgraph aws["AWS"]
        ssm["Systems Manager<br>Session Manager"]

        subgraph vpc["VPC 10.64.0.0/16"]
            igw["Internet Gateway"]

            subgraph subnet["パブリックサブネット 10.64.0.0/24"]
                subgraph sg["Security Group"]
                    subgraph ec2["EC2 t3.xlarge / Debian 13"]
                        hp["ハニーポット群<br>Cowrie / Dionaea / Honeytrap など"]
                        elk["Elastic Stack<br>Kibana / Attack Map"]
                        nginx["nginx :64297<br>（Web UI）"]
                    end
                end
            end
        end
    end

    attacker -- "TCP/UDP 1〜64000" --> igw --> hp
    hp --> elk --> nginx
    pc -- "ポートフォワード<br>localhost:64297" --> ssm -- "SSM Agent経由" --> nginx
```

| リソース | 設定 |
| --- | --- |
| VPC | 10.64.0.0/16 |
| サブネット | 10.64.0.0/24（パブリック、1AZ） |
| インターネットゲートウェイ／ルートテーブル | 0.0.0.0/0 → IGW |
| セキュリティグループ | インバウンド：TCP/UDP 1〜64000（0.0.0.0/0）<br>アウトバウンド：TCP 80・443、TCP/UDP 53 |
| IAMロール | `AmazonSSMManagedInstanceCore` のみ |
| EC2 | t3.xlarge（4vCPU / 16GiB）、Debian 13 |
| EBS | gp3 128GiB、暗号化あり |
| インスタンスメタデータ | IMDSv2必須、ホップ数1 |
| AWS Budgets（任意） | 月額予算、80%と予測超過でメール通知 |

## 前提

- AWS CLI v2（個人アカウントのプロファイルを設定済み）
- [Session Manager plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html)

  ```bash
  # macOS の場合
  brew install --cask session-manager-plugin
  ```

以降のコマンドの `<プロファイル>` は、ご自身のプロファイル名に置き換えてください。リージョンは東京（`ap-northeast-1`）を例にしています。

## 構築手順

### 1. デプロイする

```bash
aws cloudformation deploy --profile <プロファイル> --region ap-northeast-1 \
  --stack-name t-pot --template-file t-pot.yaml --capabilities CAPABILITY_IAM \
  --parameter-overrides BudgetEmail=<通知先メールアドレス>
```

予算アラートが不要なら、`--parameter-overrides` の行は省略できます。

完了したら、インスタンスIDを確認します。

```bash
aws cloudformation describe-stacks --profile <プロファイル> --region ap-northeast-1 \
  --stack-name t-pot --query 'Stacks[0].Outputs' --output table
```

### 2. インストールの完了を確認する

スタックの作成が終わっても、T-Potのインストールは EC2 の UserData で続いています（10分前後）。
Session Manager でインスタンスに入り、ログを確認します。

```bash
aws ssm start-session --profile <プロファイル> --region ap-northeast-1 --target <インスタンスID>
sudo tail -f /var/log/tpot-userdata.log
```

最後に `T-Pot install finished, rebooting` と出ていれば成功です。1分後に自動で再起動します。

### 3. Web UIのパスワードを確認する

再起動後、もう一度 Session Manager で入ります。

```bash
sudo cat /root/tpot-web-credentials   # Web UIのユーザー名とパスワード
sudo -u admin -i dps                  # コンテナの一覧（起動直後は starting が多いので数分待つ）
```

### 4. Web UIを開く

ローカルのターミナルでポートフォワードを開始します。実行したターミナルは開いたままにしてください。

```bash
aws ssm start-session --profile <プロファイル> --region ap-northeast-1 --target <インスタンスID> \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["64297"],"localPortNumber":["64297"]}'
```

`Waiting for connections...` と表示されたら、ブラウザで https://localhost:64297 を開きます。
自己署名証明書の警告はそのまま進み、手順3のユーザー名とパスワードでログインします。
ランディングページから Kibana や Attack Map を開けます。

## パラメータ

| パラメータ | 既定値 | 説明 |
| --- | --- | --- |
| `InstanceType` | `t3.xlarge` | T-Pot（Hive）は RAM 16GB が必要です |
| `VolumeSize` | `128` | ルートボリュームのサイズ（GiB）。長期間動かすなら 256 を推奨します |
| `LatestAmiId` | `/aws/service/debian/release/13/latest/amd64` | Debian 13 の AMI。T-Pot のインストーラは Debian 13 / Ubuntu 26.04 しか受け付けません |
| `TPotCommit` | （固定のコミット） | インストールする T-Pot のコミット。再現性のため固定しています |
| `WebUser` | `tpotadmin` | Web UI のユーザー名。パスワードはインスタンス内で生成します |
| `BudgetAmountUsd` | `100` | 予算アラートの月額（USD） |
| `BudgetEmail` | （空） | 予算アラートの通知先。空なら予算は作成しません |

> [!CAUTION]
> 観測中はスタックを更新しないでください。AMI の ID が新しいものに解決し直されるとインスタンスが作り直され、観測データが消えます。

## 費用の目安（東京リージョン、オンデマンド）

| 項目 | 単価 | 1日あたり |
| --- | --- | --- |
| EC2 t3.xlarge | $0.2176/時間 | 約$5.22 |
| EBS gp3 128GiB | $0.096/GB・月 | 約$0.40 |
| パブリックIPv4 | $0.005/時間 | 約$0.12 |
| 合計 |  | 約$5.7 |

t3 インスタンスは、CPU 使用率が高い状態が続くと追加料金（CPU クレジット）がかかることがあります。

## 削除

```bash
aws cloudformation delete-stack --profile <プロファイル> --region ap-northeast-1 --stack-name t-pot
```

VPC、EC2、EBS を含むすべてのリソースが削除されます。観測データも消えるので、必要なものは先に保存してください。

## うまくいかないとき

| 症状 | 確認するところ |
| --- | --- |
| スタックの作成が `ROLLBACK` になった | CloudFormation の「イベント」で、最初に `FAILED` になったリソースの理由 |
| Session Manager で接続できない | 起動直後は SSM Agent のインストール中です。数分待ってから再試行する |
| インストールが途中で止まった | `/var/log/tpot-userdata.log` の末尾 |
| Web UI が開かない | `dps` で `nginx` と `kibana` が `healthy` になっているか |

## ライセンス

[MIT](LICENSE)

T-Pot 本体は [telekom-security/tpotce](https://github.com/telekom-security/tpotce) のライセンスに従います。このリポジトリには T-Pot のコードは含まれていません。
