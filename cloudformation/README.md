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
