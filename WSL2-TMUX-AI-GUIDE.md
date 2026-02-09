# Windows + WSL2 + tmux + AI CLI 完全ガイド

## ✅ インストール完了状況

- **WSL2**: すでに動作中 ✓
- **tmux**: v3.4 インストール済み ✓
- **Python**: v3.11.14 インストール済み ✓
- **Aider**: v0.86.1 インストール済み ✓
- **Claude Code**: 動作中（あなたが今使っているツール） ✓

---

## 🚀 使い方

### 1. tmux を起動する

```bash
tmux
```

### 2. 画面を分割する

#### 縦分割（左右に分ける）

```
Ctrl+B → |
```

または

```
Ctrl+B → %
```

#### 横分割（上下に分ける）

```
Ctrl+B → -
```

または

```
Ctrl+B → "
```

### 3. ペイン間を移動する

**新しい設定（おすすめ）:**

- `Alt + 左矢印` - 左のペインへ
- `Alt + 右矢印` - 右のペインへ
- `Alt + 上矢印` - 上のペインへ
- `Alt + 下矢印` - 下のペインへ

**従来の方法:**

```
Ctrl+B → 矢印キー
```

### 4. 各ペインでAIツールを起動

#### ペイン1: Claude Code（既に動作中）

```bash
# すでに動作しています
```

#### ペイン2: Aider（Git連携AI）

```bash
aider
```

初回起動時にAPIキーを設定:

```bash
# OpenAI APIキー
export OPENAI_API_KEY="your-api-key"

# または Anthropic APIキー
export ANTHROPIC_API_KEY="your-api-key"

# 環境変数を永続化したい場合
echo 'export OPENAI_API_KEY="your-api-key"' >> ~/.bashrc
```

#### ペイン3: 通常のシェル（コマンド実行用）

```bash
# ここでgit、npm、テストなどを実行
git status
npm run build
```

---

## 🎨 実践例：3ペイン構成

### 構成イメージ

```
┌──────────────────┬──────────────────┐
│                  │                  │
│  Claude Code     │  Aider           │
│  (AI開発)        │  (Git連携AI)     │
│                  │                  │
├──────────────────┴──────────────────┤
│                                     │
│  通常シェル                          │
│  (git, npm, tests)                  │
│                                     │
└─────────────────────────────────────┘
```

### セットアップ手順

```bash
# 1. tmux起動
tmux

# 2. 横分割（上下に分ける）
Ctrl+B → -

# 3. 上のペインを選択
Alt + 上矢印

# 4. 縦分割（左右に分ける）
Ctrl+B → |

# 5. 左上ペイン: Claude Code（既に動作中）
# 何もしない

# 6. 右上ペインに移動してAider起動
Alt + 右矢印
aider

# 7. 下ペインで通常作業
Alt + 下矢印
git status
```

---

## 📋 よく使うtmuxコマンド

### 基本操作

| 操作              | コマンド                |
| ----------------- | ----------------------- |
| tmux起動          | `tmux`                  |
| tmux終了          | `exit` (各ペインで実行) |
| セッション一覧    | `tmux ls`               |
| セッションに接続  | `tmux attach`           |
| セッションから抜ける | `Ctrl+B → d` (デタッチ) |

### ペイン操作

| 操作              | コマンド          |
| ----------------- | ----------------- |
| 縦分割            | `Ctrl+B → \|`     |
| 横分割            | `Ctrl+B → -`      |
| ペイン移動        | `Alt + 矢印キー`  |
| ペインを閉じる    | `exit` または `Ctrl+D` |
| ペイン最大化      | `Ctrl+B → z`      |
| ペインサイズ変更  | `Ctrl+B → H/J/K/L` |

### 設定

| 操作              | コマンド          |
| ----------------- | ----------------- |
| 設定を再読み込み  | `Ctrl+B → r`      |
| 設定ファイル      | `~/.tmux.conf`    |

---

## 🔧 カスタマイズ

### 配色を変更する

設定ファイル `~/.tmux.conf` を編集:

```bash
nano ~/.tmux.conf
```

### Tokyo Nightテーマ風にする

```bash
# ステータスバー
set -g status-style 'bg=#1a1b26 fg=#a9b1d6'
set -g pane-active-border-style 'fg=#7aa2f7'
```

### Draculaテーマ風にする

```bash
# ステータスバー
set -g status-style 'bg=#282a36 fg=#f8f8f2'
set -g pane-active-border-style 'fg=#bd93f9'
```

---

## 💡 実践的な使い方

### パターン1: 複数AIを同時に相談

```
左ペイン: Claude Code で実装
右ペイン: Aider でコードレビュー
下ペイン: テスト実行
```

### パターン2: フロント・バック同時開発

```
左上: フロントエンド開発（Claude）
右上: バックエンド開発（Aider）
下: サーバー起動・ログ確認
```

### パターン3: 学習・実験

```
左: AIに質問
右: コード実装
下: 動作確認
```

---

## 🆘 トラブルシューティング

### tmuxが文字化けする

```bash
export LANG=ja_JP.UTF-8
export LC_ALL=ja_JP.UTF-8
```

### 色が正しく表示されない

```bash
# .bashrc または .zshrc に追加
export TERM=screen-256color
```

### マウスが効かない

設定ファイルを確認:

```bash
# ~/.tmux.conf に以下があることを確認
set -g mouse on
```

---

## 📚 次のステップ

### より高度な設定

1. **tmux-powerline** - ステータスバーを強化
2. **tmux-resurrect** - セッションを保存・復元
3. **tmux-continuum** - 自動保存

### インストール例（tmux-powerlineの代わりにシンプルな設定）

すでに `~/.tmux.conf` に基本的な見た目の設定が含まれています。

---

## ✨ まとめ

これであの画面と同じ環境が完成しました！

**構成:**
- ✅ WSL2（Linux環境）
- ✅ tmux（画面分割）
- ✅ Claude Code（AIコーディング）
- ✅ Aider（Git連携AI）
- ✅ カスタム設定済み

**今すぐ使える:**

```bash
# tmux起動
tmux

# 画面を分割
Ctrl+B → | （縦分割）
Ctrl+B → - （横分割）

# ペイン間を移動
Alt + 矢印キー

# Aider起動
aider
```

あとは好きなようにカスタマイズして、AI開発工場を作り上げてください！

---

**ヒント:** tmuxセッションから抜けたい時は `Ctrl+B → d` でデタッチできます。後で `tmux attach` で戻れます。
