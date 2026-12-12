# EKS 検証環境

`eks.yml` は、単一の CloudFormation スタックで VPC と期限付きの EKS を管理します。依存関係は同じテンプレート内の参照と `DependsOn` で解決します。

| 操作 | スタックの動作 |
| --- | --- |
| 初回デプロイ | VPC、2 AZ のプライベートサブネット、NAT 用サブネット、ルートテーブル、IAM ロール、Scheduler グループを作成 |
| EKS の有効化 | EKS、マネージドノードグループ、管理者アクセス、NAT Gateway、EIP、削除スケジュールを作成 |
| 期限到達 | EventBridge Scheduler が CloudFormation の `UpdateStack` を呼び、`EksEnabled=false` に更新。EKS、ノード、NAT、EIP、削除スケジュールが削除される |
| 再デプロイ | 同じスタックを `EksEnabled=true` と新しい期限で更新。既存の VPC とサブネットにクラスターを再作成 |

## デプロイと再デプロイ

AWS CLI が認証済みで、利用するリージョンとプロファイルが設定されていることを確認します。CloudFormation が引き受けられる既存のサービスロールを指定します。そのロールには、テンプレート内の EC2・EKS・IAM・Scheduler リソースの管理と必要な `iam:PassRole` を許可してください。デプロイの実行者にも、CloudFormation にそのサービスロールを渡す権限が必要です。期限切れ時の更新で、CloudFormation はスタックに関連付けられた同じサービスロールを使用します。 [CloudFormation のサービスロール](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-iam-servicerole.html)

初回のみ、リポジトリのルートから PowerShell で実行します。

```powershell
$cfnRole = '<CloudFormation サービスロール ARN>'
$adminRole = '<Kubernetes 管理者の IAM ロール ARN>'

aws cloudformation deploy --template-file cloudformation/eks.yml --stack-name eks-test --capabilities CAPABILITY_IAM --role-arn $cfnRole
```

EKS の初回有効化と再デプロイは同じ手順です。以下は実行から 24 時間後を期限にする例です。

```powershell
$expiry = [DateTime]::UtcNow.AddHours(24).ToString("yyyy-MM-dd'T'HH:mm:ss")
aws cloudformation deploy --template-file cloudformation/eks.yml --stack-name eks-test --capabilities CAPABILITY_IAM --role-arn $cfnRole --parameter-overrides EksEnabled=true ExpiresAtUtc=$expiry ClusterAdminArn=$adminRole
```

Kubernetes API は既定でプライベートです。管理者は VPC に到達できる端末から、登録した IAM ロールを使って接続します。特定の公開 IP から接続する場合は `AdminPublicCidr=<接続元IPv4のCIDR>` をパラメータに追加できます。ノードはプライベートサブネットで動作し、検証用に 2 AZ で 1 台の NAT Gateway を共有します。

## 削除の確認

期限後は CloudFormation のイベントで更新完了を確認します。出力から `ClusterName` が消え、`VpcId` が初回と同じであれば基盤を再利用できます。Scheduler の成功は更新 API の受理を示すため、リソースの削除結果は CloudFormation で確認します。期限をまたぐ更新や直前の延長を避け、削除の完了後に次の有効化を行ってください。削除に失敗した場合はスタックイベントで原因を解消し、`EksEnabled=false` で更新します。

再作成したクラスターに Kubernetes オブジェクトやボリュームのデータは引き継がれません。ロードバランサーや永続ボリュームを使う検証では、必要なデータを退避し、Service・Ingress・PVC などを期限前に整理してください。 [EKS クラスター削除の前提条件](https://docs.aws.amazon.com/eks/latest/userguide/delete-cluster.html)

## GitHub Actions からオレゴンで EKS を起動

[EKSセットアップ](../.github/workflows/eks-setup.yml) は既存の `eks-test` スタックを更新します。先に **EKS基盤構築** で基盤を作成してください。実行ブランチは `main`、GitHub Environment は `eks-test-oregon` です。

- 基盤ワークフローの `AWS_DEPLOY_ROLE_ARN` と `AWS_CFN_SERVICE_ROLE_ARN` を再利用します。
- 同じ Environment の Secrets に、Kubernetes 管理用の IAM ロール ARN を `AWS_EKS_ADMIN_ROLE_ARN` として追加します。
- 基盤用権限に加えて、CloudFormation サービスロールに [EKS 用の追加ポリシー](eks-service-role-policy.json) を適用します。この例はオレゴンの `eks-test` スタック用です。`<AWS_ACCOUNT_ID>` をデプロイ先の12桁のアカウント ID に置き換え、IAM 管理者が既存ポリシーを維持したまま追加してください。

ノードグループ用のサービスリンクロールがないアカウントでは、IAM 管理者が `aws iam create-service-linked-role --aws-service-name eks-nodegroup.amazonaws.com` で `AWSServiceRoleForAmazonEKSNodegroup` を事前作成します。既存ロールがあるアカウントではそのロールを再利用できます。 [EKS ノードグループのサービスリンクロール](https://docs.aws.amazon.com/eks/latest/userguide/using-service-linked-roles-eks-nodegroups.html)

管理者権限のある AWS プロファイルで、リポジトリのルートから実行します。

```powershell
$accountId = aws sts get-caller-identity --query Account --output text
(Get-Content -Raw cloudformation/eks-service-role-policy.json).Replace('<AWS_ACCOUNT_ID>', $accountId) |
    Set-Content -Encoding utf8NoBOM eks-service-role-policy.local.json
aws iam put-role-policy --role-name eks-test-cloudformation --policy-name EksLifecycle --policy-document file://eks-service-role-policy.local.json
```

Actions から **Run workflow** を選び、`ttl_hours`（既定 24 時間）を入力します。期限はスタック更新の開始時刻から計算します。クラスターとノードグループが `ACTIVE` になると、VPC ID、クラスター名、ノードグループ名、UTC の削除予定時刻が実行結果の Summary に出ます。期限削除が完了した後、同じワークフローを再実行できます。

## GitHub Actions から EKS を削除

[EKS削除](../.github/workflows/eks-cleanup.yml) は CloudFormation を `EksEnabled=false` に更新し、EKS・ノード・NAT Gateway・EIP を削除します。更新完了後に、基盤の VPC ID が変わっていないことを確認します。

- **定期実行**は毎時17分（UTC）です。期限切れの EKS を削除します。EventBridge Scheduler の期限削除を補助するためのチェックです。
- **手動実行**は Actions の **Run workflow** から `main` を選びます。期限前でも EKS を削除します。必要なデータの退避と、クラスターから作成したロードバランサーやボリュームの整理を済ませてください。

既存の GitHub Environment と OIDC ロールを使用します。基盤だけの状態では CloudFormation を更新せずに終了します。作成・削除が進行中の場合、定期実行は次回のチェックに回します。公開リポジトリでは60日間リポジトリの活動がないと GitHub の定期実行が自動停止します。[GitHub Actions の schedule 仕様](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)
