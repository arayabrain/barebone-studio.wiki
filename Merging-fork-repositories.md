## 概要

Araya で管理されている barebone-studio (optinist) からの 各 fork 先 repository では、commit history が tracking/maintenance されており、
repository 間での merge が可能となっている。 （多少のconflictは都度発生する）

- fork repository の例
  - https://github.com/arayabrain/optinist-for-server

以下で、barebone-studio -> fork repository への merge 手順を解説する。

## 手順

### 前提

  - fork 先リポジトリを、`optinist-for-xxxxx` として説明する
  - `optinist-for-xxxxx` に、 `barebone-studio の deveop-main branch` をマージする、という手順を解説する

### フローイメージ

```mermaid
graph TD
    %% Repository relations
    subgraph optinist[repo: optinist]
    end
    subgraph barebone_studio[repo: barebone-studio]
        B_dev[develop-main]
    end
    subgraph optinist_for_xxxxx[repo: optinist-for-xxxxx]
        C_merge[merge/barebone-studio]
        C_dev[develop-main]
    end

    %% Fork relations
    optinist -->|fork| barebone_studio
    barebone_studio -->|fork| optinist_for_xxxxx

    %% Branch merge relations
    B_dev -->|merge| C_merge
    C_merge -->|merge| C_dev
```

### 環境準備

  1. local へ fork リポジトリを clone
      ```bash
      git clone {optinist-for-xxxxx's URL}
      git switch develop-main
      ```
  2. local の fork リポジトリ へ、merge 作業用の branch を作成（まだ存在しない場合）
      ```bash
      git checkout -b merge/barebone-studio develop-main
  3. local の fork リポジトリ へ、barebone-studio の remote url を追加
      ```bash
      git remote add barebone-studio https://github.com/arayabrain/barebone-studio.git

      # 同名の version tag の競合を回避するために、upstream (ここでは barebone-studio) の tag fetch を無効化
      git config remote.barebone-studio.tagOpt --no-tags

      git fetch barebone-studio
      ```
  1. barebone-studio の develop-main branch をcheckout
      ```bash
      git checkout -b barebone-studio/develop-main barebone-studio/develop-main
      ```

### マージ作業

#### Local作業

  1. `merge/barebone-studio` branch へ、`barebone-studio/develop-main` branch を merge
      ```
      git switch merge/barebone-studio
      git merge barebone-studio/develop-main
      ```
      - 通常、ここで一定のconflictが発生する。解消を実施する
  2. conflict解消作業
      - `barebone-studio/develop-main` branch で、conflict解消を実施する
      - conflictの発生しやすいファイル
        - 設定ファイル系 … pyproject.toml, package.json, yarn.lock, etc.
        - frotnend build data … frontend/build
          - 基本的には、frotnend build の差分は、merge 前にすべて rollback する形でよい
          - なお上記の課題（frontend/build は fork先へはmerge不要）があることから、frontend/build は 今後 repository から管理対象外とする見込み
  3. conflictの解消後の作業
      1. 動作テスト
          - ソースコード のconflict解消~merge が成功しても、既存のロジック等に破損・問題がないかは保証されていない。動作テストを実施し、動作保証する
      2. 動作テスト で問題がなければ、修正内容を commit & remote push する

#### Remote (GitHub) 作業

- `optinist-for-xxxxx/develop-main` への merge
  - github 上で、 `optinist-for-xxxxx/merge/barebone-studio` -> `optinist-for-xxxxx/develop-main` への merge PRを作成する
  - `optinist-for-xxxxx/develop-main` への merge 完了後、念のため develop-main branch で再度 動作テストを行っておく。
