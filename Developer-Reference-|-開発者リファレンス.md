# 日本語版
## 開発者リファレンス

SkyshareのCollaboratorとなって一緒に開発をしませんか？OSSとしてより丁寧に、プロジェクトとしてより円滑に、プロダクトとしてより素晴らしいものを作っていきたいメンバーは大歓迎です！

## ブランチルールについて

> This project is structured by basis 5 branches: `main`,`hotfix`,`develop`,`preview/*`,`feature/*`

本プロジェクトは`main`,`hotfix`,`develop`,`preview/*`,`feature/*`の基本5ブランチの構成となっています。

![branch-ja drawio](https://github.com/nkte8/skyshare/assets/91360587/20e4209c-143e-487d-a785-abd55a245bd6)

「main」「hotfix」「develop」は制限が厳しく、コードオーナーのみが自由に操作できます。Collaboratorは`preview/issue_*`,`feature/issue_*`といったブランチを使うことを推奨しています。

## previewとfeatureブランチの違いについて

本プロダクトはCloudflare Pages上で動いています。なのであなたのCommitがPushされた際、コードオーナーのCloudflareアカウント上でビルドとデプロイが実施されます。
Cloudflare Pagesは1ヶ月500デプロイの上限がありますので、効率的な開発のためにデプロイ数を抑えたいと考えています。

本プロジェクトでは、Collaboratorは`preview/issue_*`ブランチのみでCloudflare Pagesをデプロイ可能です。**よい開発のために、`feature/issue_*`でコーディングを行い、`preview/issue_*`へ`squash merge`することでレビューとテスト、`develop`へのマージをする運用のご協力をお願いします。**

***

# English version

## Developer Reference

Shoud you be Collaborator of Skyshare Developper with me? We welcome Skyshare developpers, wanna the codes beautiful as OSS, wanna the project smoothly, wanna the product awesome!!

## About Branch rule 

This project is structured by basis 5 branches: `main`,`hotfix`,`develop`,`preview/*`,`feature/*`

![branch drawio](https://github.com/nkte8/skyshare/assets/91360587/9121a18f-1b3e-4ddb-a845-16e194bbd846)

`main`,`hotfix`,`develop` branch is strict, it allow code owner only to edit free. I recommend Collaborators should use branches, `preview/issue_*` and `feature/issue_*`

## Difference preview or feature

This product running on Cloudflare Pages. So when your commit pushed, it start build&deploy the code on code owner's Cloudflare account.
Cloudflare Pages have deploy limit, One month 500 build on a project. So, I should save count of deploy for efficient develop.

On the project, it's configured `preview/issue_*` only deploy on Cloudflare Pages from Collaborators. **For happy developing, Please cooperate to operation: work on `feature/issue_*` branch, `squash merge` to `preview/issue_*` for review, testing and merge for develop**
