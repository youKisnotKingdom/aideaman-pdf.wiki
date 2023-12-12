Gitのローカルリポジトリとリモートリポジトリの関係、および`add`, `commit`, `push`の流れを示すUML図をMarkdown形式で記述します。

### Git ローカルリポジトリとリモートリポジトリの関係

```mermaid
graph LR
    subgraph Local Machine
        WD[Working Directory]
        SA[Staging Area]
        LR[Local Repository]
    end

    subgraph Remote Server
        RR[Remote Repository]
    end

    WD -- "edit/add files" --> SA
    SA -- "git commit" --> LR
    LR -- "git push" --> RR
    RR -- "git fetch/pull" --> LR
    LR -- "checkout" --> WD
```

### Gitの`add`, `commit`, `push`の流れ

```mermaid
graph LR
    WD[Working Directory] -->|git add| SA[Staging Area]
    SA -->|git commit| LR[Local Repository]
    LR -->|git push| RR[Remote Repository]
```

これらのコードはMarkdownファイルに貼り付けることで、対応するUML図としてレンダリングされます。`mermaid`はMarkdown内で図を描画するためのシンプルな言語です。ただし、これらの図が正しく表示されるかは、使用するMarkdownレンダリングエンジンに依存します。GitHubのMarkdownプレビューや一部のMarkdownエディタでは、これらの図が正しくレンダリングされるはずです。