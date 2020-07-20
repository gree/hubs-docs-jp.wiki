---
id: hubs-cloud-aws-known-issues
title: AWSの既知の問題
sidebar_label: 既知の問題点
---

#### 次のエラーがでます。"Value for parameter availabilityZone is invalid. Subnets can currently only be created in the following availability zones: X, Y

これはAWSの既知の問題です。 [[https://github.com/widdix/aws-cf-templates/issues/36]] を参照してください。 これを修正するには、「詳細」セクションの「サブネットアベイラビリティーゾーン」の値を調整して、X、Yに一致する別のサブネット構成を選択し、再試行する必要があります。
