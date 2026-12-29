# engineering-guidelines

人間と AI エージェントが共通で使う、ソフトウェア開発のガイドラインをまとめたリポジトリである。

## 目的

AI エージェントが実装する場合も、人間が実装する場合と同じ品質の基準が必要である。成果物に責任を持つのは人間であり、エージェントも既存のコードや設計を読んで作業するためである。

人間とエージェントが同じガイドラインに従い、保守性と拡張性の高いソフトウェアを作ることを目的とする。

## ガイドライン一覧

| ガイドライン | 内容 |
| --- | --- |
| [コーディングガイドライン](./guidelines/coding-guidelines.md) | 読みやすく保守しやすいコードを書くための、詳細実装のルール |

## 使い方

使うガイドラインを、Claude Code の [rules](https://code.claude.com/docs/ja/memory#organize-rules-with-claude/rules/)として配置する。

```bash
mkdir -p ~/.claude/rules
cp guidelines/coding-guidelines.md ~/.claude/rules/
```

## 開発

Markdown の検査には markdownlint を使う。

```bash
npm ci
npm run lint:md
```
