# リポジトリ運用ルール（案）

## 現状の構成・課題

- [git_repo_report_(asking).md](https://github.com/user-attachments/files/26050526/git_repo_report_.asking.md)


## AIによる提案

- [git_repo_report_(gemini).md](https://github.com/user-attachments/files/26050530/git_repo_report_.gemini.md)
- [git_repo_report_(gpt).md](https://github.com/user-attachments/files/26050531/git_repo_report_.gpt.md)
- [git_repo_report_(claude).md](https://github.com/user-attachments/files/26050532/git_repo_report_.claude.md)

## AIによる提案等をふまえての構成案

### barebone-studio

| branch役割 | 現行branch名 | 更新後branch名 | 備考 |
| - | - | - | - |
| Araya主開発用branch  (python 3.11 + 追加機能) | develop-feature | develop-main | |
| Related repositories のメンテナンス用 (python 3.9) | develop-main | support/v* | 現在時点(2026-3)の旧optinistはvesion 2系のため、`support/v2` とする |
| | | | |

### その他

- develop-feature を develop-main へ merge した段階で、アプリケーションバージョンを v3.0 とする
- support branch の運用について：
  - support branch は github 上で保護する
  - support branch に対して作業する場合は、`(feature|fix|..)/{version}/{content}` のbranch名 書式とする
    - 例: `fix/v2/workflow-bug`
    - 補足: 厳密に `support/v2/fix/workflow-bug` のように正規化することもできるが、運用負荷が高いため、簡易な省略形式を採用する

###  araya-optinist

| branch役割 | 現行branch名 | 更新後branch名 | 備考 |
| - | - | - | - |
| Araya主開発用branch | develop-subscription (v1.0時点) | develop-main (v1.1以降) | 2026-5 に develop-main へ切替済み（develop-subscription は利用終了） |
| 旧バージョン（更新終了）のメンテナンス用 | develop-main | support/v* | 現在時点(2026-5)では `support/v0` を用意 |
| | | | |

- 検討事項
  - [ ] 当初は barebone-studio の v3系 が araya-optinist の v1 系に対応する形となる。 このバージョンの対応・管理方式を、別途ルールとして明記しておく必要がある