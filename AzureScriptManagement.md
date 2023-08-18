## 自動化スクリプトを管理する。

Azure上でworkload用スクリプトを登録して管理しやすいツールについては、[Azure Logic Apps](https://learn.microsoft.com/ja-jp/azure/logic-apps/create-automation-tasks-azure-resources) が適しているかもしれません。Azure Logic Appsは、Azureリソースを管理および監視するための自動化タスクを作成することができます。

また、[Azure Automation](https://www.rworks.jp/cloud/azure/azure-column/azure-entry/24300/)も考慮に入れることができます。
これらのツールは、Azure上でスクリプトを登録して管理するためのツールです。

## 比較

Azure Logic AppsとAzure Automationは、どちらもAzure上でスクリプトを登録して管理するためのツールです。

Azure Logic Appsは、ビジュアルデザイナーを使用して自動化されたワークフローを作成することができます。これにより、コードを書くことなく、事前構築済みの操作から選択することで、アプリ、データ、サービス、システムを統合および管理するワークフローをすばやく構築できます。

一方、Azure Automationは、PowerShellスクリプトを使用して自動化されたタスクを実行することができます。Azure上のリソースの管理や監視などのタスクを自動化することに適してます。

- [Azure における統合と自動化の適切なサービスを選ぶ - Microsoft Official](https://learn.microsoft.com/ja-jp/azure/azure-functions/functions-compare-logic-apps-ms-flow-webjobs)
- [#AzureLogicApps で #AzureAutomation の REST API を実行する（Azure Directory OAuth編） - Qiita](https://qiita.com/shibatea/items/5737a80d5ff18d0b7e93)



