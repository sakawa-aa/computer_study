shellについての学習メモ

## シェル（Shell）とは？

### 定義
シェルは、**ユーザーとコンピュータのOSをつなぐ役を担う重要なプログラム**です。ユーザーがコンピュータに対して出した指令をOSに伝え、その指令を実際のコンピュータの動作につなげる、いわば「通訳者」の役割を果たします。

### シェルの仕組み
シェルはユーザーとカーネル（OSの中核）の仲介役として機能します。

**指令伝達の流れ：**
1. ユーザーからのコマンド入力
2. Shellがコマンドを受け取る
3. Shellがカーネルに指令を送る
4. カーネルが指令を受け取る
5. カーネルが指令の結果をShellに返す
6. Shellが結果をユーザーに表示する

---

## Shellとシェルスクリプトの違い

| 項目 | Shell | シェルスクリプト |
|------|-------|-----------------|
| 定義 | ユーザーとOSを結ぶプログラム本体 | Shellが実行する命令を記したファイル |
| 役割 | コマンド解釈・実行 | 実行内容の定義書・台本 |
| 形式 | プログラム | テキストファイル |

**覚え方：** Shellはプログラム本体で、シェルスクリプトはそのプログラムを機能させるための「指示書」です。

---

## Shellを使うメリット

### 1. コンパイルが不要
- 追加でシステムアクセス用のプログラムを用意する必要がない
- 修正・確認にかかる手間が削減される
- 開発スピードが迅速化される

### 2. 柔軟性・拡張性が高い
- 多くのOSで標準的に提供されている
- 幅広い環境で利用可能
- ほかのプログラミング言語やツールと連携できる
- 既存のシェルスクリプトに修正を加えるだけで新たなタスクに対応可能

### 3. 繰り返し作業を自動化し、業務効率化に貢献
- 定型的な作業の自動化が可能
- 手作業に比べて迅速な処理が実現
- ヒューマンエラーの削減
- 大規模・複雑なシステム管理に不可欠

### 4. 作業の効率化と自動化
- 複数のファイルを一括でリネーム
- 大量のログファイルから特定情報を抽出
- バックアップ作業の自動化
- GUIでは何度もクリックが必要な作業も、コマンド一つで実現

### 5. サーバー操作の基本
- WebサーバーやデータベースサーバーはGUIを持たずShellで操作
- サーバー管理を目指すなら必須のスキル

### 6. プログラミングへの第一歩
- 簡単なプログラミング言語のようなもの
- プログラミングの基本的な考え方が学べる
- 論理的な思考力が養われる
- 他のプログラミング言語習得に有利

---

## Shellの主な活用場面

### 1. バックアップの自動化
- 毎晩自動的にデータをバックアップ
- cronジョブとして設定して定期実行

### 2. ファイル・ディレクトリの管理
- ファイルのコピー、移動、削除
- 特定の拡張子を持つファイルの一括処理
- ファイル内容の比較や差分抽出
- 大量のデータ整理に役立つ

### 3. システム管理・メンテナンス
- ディスクスペース使用量の定期チェック
- システムログの定期的な分析
- 異常検出時の自動通知
- 問題の早期発見とシステム安全性強化

### 4. ソフトウェアのインストール・アップデート
- 複数システムで同じ環境を構築
- ソフトウェアの依存関係を管理
- 定期的なアップデート自動化

### 5. ネットワークの監視・操作
- ネットワーク状態の監視と自動通知
- リモートサーバへのファイル転送
- ネットワーク設定の変更
- リモートコマンド実行

### 6. データ処理・レポート生成
- ログファイルやデータベースから特定データを抽出
- 収集データの集計とレポート作成
- テキスト・CSVファイルの大量処理
- 作業時間を大幅に削減

---

## Shellの種類

### 主要なShell

#### 1. bash（Bash shell）
- sh系（Bシェル系）に分類
- もっともオーソドックスな種類
- Linuxのデフォルトシェル
- macOSにも導入済み
- 複雑なタスク実行やログ抽出に適している

#### 2. tcsh
- UNIX系で採用されているShell
- csh系（Cシェル系）の改良版
- C言語に似た文法で構成
- 使いやすいという利点

#### 3. zsh
- 高機能なShell
- sh系とcsh系の良いとこ取り
- カスタマイズ性に優れている
- 機能が充実している分、処理が重い傾向

### その他のShell

| Shell | 特徴 |
|-------|------|
| sh | オーソドックスで、多くのShellの基礎 |
| csh | UNIX系で採用、C言語に似ている |
| ksh | shの上位互換、コマンド履歴や補完機能搭載 |
| ash | 軽量、メモリが少ない環境に適している |
| fish | 使いやすさに優れ、対話形式で操作可能 |
| PowerShell | Windows環境での自動化・構成管理に特化 |
| Azure Cloud Shell | Azureをクラウドベースで管理、ブラウザから直接操作 |
| Google Cloud Shell | Google Cloudプラットフォーム管理をクラウドベースで実行 |

---

## シェルの良い点

### 1. 圧倒的な手軽さと即効性
- **環境構築不要：** OSに標準搭載されているため、追加インストール不要
- **即座に実行：** コマンドを打つとその場で結果が返される
- 試行錯誤が容易

### 2. システム操作の効率
- **ファイル・ディレクトリ操作：** 他の言語より圧倒的にシンプルで高速
- **プロセス管理：** 起動・停止・監視が直感的
- **既存コマンドの活用：** 強力なコマンド連携が容易

### 3. サーバー管理・自動化の強力な武器
- 多くのサーバー環境はGUIがなく、Shellが唯一の操作手段
- 定期的なバックアップ、ログ解析、サービス再起動の自動化が必須

### 4. パイプとリダイレクトの表現力
- **パイプ（|）：** 複数コマンドを連携させ、小さな機能から複雑な処理を実現
- **リダイレクト（>、<）：** ファイル入出力を制御し、ログや設定ファイルの操作に利用

---

## シェルの悪い点

### 1. 複雑なデータ構造の扱いに不向き
- リスト、辞書、オブジェクトなどの複雑なデータ構造が苦手
- 文字列操作は得意だが、JSONやXML解析には専用ツール（jqなど）が必要
- 数値計算も別途ツル（bcなど）が必要

### 2. エラーハンドリング・デバッグの難しさ
- エラーメッセージが不親切で、エラー箇所の特定が難しい
- 大規模シェルスクリプトの可読性が低下しやすい
- デバッグが困難（set -e、set -x などで対応可能だが限界あり）

### 3. 移植性の問題
- Bash、Zsh、Fishなど様々な種類で構文が微妙に異なる
- 特定OSやシェルに依存したスクリプトは他環境で動かない可能性
- Unix系とWindowsではコマンド体系が大きく異なる

### 4. セキュリティリスク
- ユーザー入力を不用意に受け付けるとセキュリティリスク
- コマンドインジェクション脆弱性の原因になる可能性
- eval コマンドのような強力なコマンド使用時は特に注意が必要

---

## Shellを使用する流れ

### ステップ1：シェルスクリプトの実行ファイルを作成
- テキストエディタ（vi など）で作成
- 先頭に `#!/bin/bash` を記述してシェルを指定
- 複数のプログラミング言語を組み合わせることも可能

**バックアップスクリプトの例：**
```bash
#!/bin/bash
# バックアップするディレクトリとバックアップ先の設定
SOURCE_DIR="/path/to/source"
DEST_DIR="/path/to/backup"

# 日付を付けたバックアップファイル名の作成
BACKUP_FILE="$DEST_DIR/backup_$(date +%Y%m%d%H%M%S).tar.gz"

# tarコマンドでディレクトリを圧縮してバックアップ
tar -czf $BACKUP_FILE $SOURCE_DIR

# バックアップ完了メッセージの表示
echo "Backup of $SOURCE_DIR completed successfully!"
```

### ステップ2：実行権限を付与して実行
1. **実行権限を与える：**
   ```bash
   chmod +x backup_script.sh
   ```

2. **実行する：**
   ```bash
   ./backup_script.sh
   ```

3. **定期実行をcronで設定：**
   ```bash
   crontab -e
   # 以下の行を追加（毎日午前2時に実行）
   0 2 * * * /path/to/backup.sh
   ```

---

---

## Windowsユーザーへの選択ガイド：コマンドプロンプト vs PowerShell

Windowsユーザーの場合、シェル操作には「**コマンドプロンプト**」と「**PowerShell**」の2つの選択肢があります。

### 詳細比較表

| 項目 | コマンドプロンプト | PowerShell |
|------|------------|-----------|
| **正式名称** | cmd.exe | Windows PowerShell / PowerShell Core |
| **登場時期** | Windows 1990年代から | 2006年から |
| **言語体系** | DOS系コマンド | .NET Framework ベース |
| **構文** | シンプル | より高機能（Bash寄り） |
| **パイプ機能** | テキスト処理のみ | オブジェクト指向（強力） |
| **スクリプト** | 基本的なみ | 本格的なプログラミング対応 |
| **学習難易度** | 低い | 中程度 |
| **プロフェッショナル向け** | ❌ いまは非推奨 | ✅ 推奨 |

### コマンドプロンプトの特徴

**メリット：**
- シンプルで理解しやすい
- 基本的なファイル操作に最適（cd、dir、copy、moveなど）
- 古くから存在するため、資料が多い
- 初心者に優しい

**デメリット：**
- 機能が限定的
- 複雑な自動化には向かない
- パイプ機能が弱い（テキスト処理のみ）
- Microsoft は現在サポートを縮小中

**使うべき場面：**
- ファイルの移動・削除などの基本的な操作
- 簡単なディレクトリ移動
- ちょっとした確認作業

### PowerShellの特徴

**メリット：**
- 非常に強力で拡張性が高い
- オブジェクト指向のパイプが使える
- スクリプト作成に最適
- Bash に似た文法で Unix/Linux ユーザーにも親切
- Microsoft が積極的にサポート中
- Windows 10/11 に標準搭載
- macOS や Linux にも対応している

**デメリット：**
- 学習曲線がある（初心者には少し複雑）
- 初期段階では習得に時間がかかる
- ヘルプを理解するのに時間がかかる場合がある

**使うべき場面：**
- シェルスクリプトを本格的に書きたい
- 複雑な自動化・バッチ処理
- サーバー管理や DevOps 作業
- 長期的なスキル習得

### 実装例の比較

**ファイルのリストアップ（テキスト形式で）：**

```cmd
REM コマンドプロンプト
dir /s | find "txt"
```

```powershell
# PowerShell（より強力）
Get-ChildItem -Recurse | Where-Object { $_.Name -like "*txt*" }
```

### エンジニアキャリアを目指す場合の選択

⭐ **エンジニアとして複数の言語を学ぶ予定なら、以下の優先順位で学ぶべき：**

1. **Bash（Linux/Unix）** → 最優先 ⭐⭐⭐
2. **PowerShell（Windows）** → 次点
3. **コマンドプロンプト** → 学ぶ必要なし（古い）

**理由：**
- 業界標準は **Linux/Unix** ベース
- クラウド開発（AWS、Azure、Google Cloud など）では Linux が主流
- GitやDocker、Node.js、Pythonなどの開発環境も Linux ベース
- サーバーサイドエンジニアの90%以上が Linux を使用
- 将来、Mac や Linux に環境を移した時に即座に対応できる
- Bash を学べば、他の shell（zsh、fishなど）への移行も容易

---

## Windows Subsystem for Linux（WSL）について

### WSLとは？

**WSL（Windows Subsystem for Linux）** は、Windows 10/11 上で **Linux 環境をネイティブに動作させる仕組み**です。

| 項目 | 説明 |
|------|------|
| **何か？** | Windows上で実際のLinuxカーネルが動作 |
| **どう使う？** | ターミナルからLinuxコマンドを実行 |
| **ファイルアクセス** | Windows と Linux のファイルを共有可能 |
| **バージョン** | WSL 2（現在の最新版）がおすすめ |

### WSLのメリット

#### 1. **Bash が使える**
```bash
# Windows のターミナルで直接 Linux コマンド実行
bash
```

#### 2. **Linux の標準開発環境**
- Node.js、Python、Ruby、Go、Rust など、ほぼすべてのプログラミング言語が Linux ベースで動作
- Docker が使える（コンテナ開発に必須）
- Git、npm、pipなど開発ツールがネイティブに動作

#### 3. **サーバー環境と同じ**
- 自分の PC でサーバー環境を再現可能
- 本番環境との差異がない
- デバッグが容易

#### 4. **MacやLinuxへの移行が容易**
- Bash のスキルは完全に互換
- コマンドやスクリプトがそのまま動作

#### 5. **複数の Linux ディストリビューション対応**
- Ubuntu（最も人気）
- Debian
- Fedora
- その他

### WSLのセットアップ（Windows 10/11）

**ステップ1：PowerShell（管理者権限）で実行**
```powershell
# WSL をインストール
wsl --install
```

**ステップ2：再起動して Ubuntu をセットアップ**
- ユーザー名とパスワードを設定

**ステップ3：Bash で Linux コマンド実行開始**
```bash
pwd
ls -la
mkdir projects
cd projects
```

---

## WSL Ubuntu で開発するとはどういうこと？

### 開発環境の変化

**WSL Ubuntu での開発とは：**
- **Windows のターミナルで Linux 環境を直接操作**
- **Linux の標準開発ツールを全て使用可能**
- **本番サーバーと同じ環境で開発できる**

### 具体的な開発例

#### 1. **Python 開発**
```bash
# Ubuntu で Python をインストール・実行
sudo apt update
sudo apt install python3 python3-pip
python3 --version
python3 -c "print('Hello from Ubuntu!')"
```

#### 2. **Node.js 開発**
```bash
# Ubuntu で Node.js をインストール
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
node --version
npm --version
```

#### 3. **Git を使ったバージョン管理**
```bash
# Ubuntu で Git を使用
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git clone https://github.com/example/repo.git
```

#### 4. **Docker コンテナ開発**
```bash
# Ubuntu で Docker をインストール
sudo apt install docker.io
sudo systemctl start docker
docker run hello-world
```

### WSL Ubuntu の特徴

| 項目 | 説明 |
|------|------|
| **ファイルシステム** | `/home/username/` が Ubuntu のホーム |
| **パッケージ管理** | `apt` コマンドでソフトウェアインストール |
| **プロセス管理** | Linux の標準プロセス管理 |
| **ネットワーク** | localhost が共有（Windows と Ubuntu で同じ） |
| **パフォーマンス** | Windows ファイルより高速 |

---

## VSCode と WSL の連携

### VSCode の WSL 拡張機能

**VSCode は WSL と連携して、Ubuntu 環境で開発できます。**

#### セットアップ方法

1. **VSCode をインストール**（Windows 側）
2. **「WSL」拡張機能をインストール**
   - VSCode の拡張機能検索で「WSL」と検索
   - Microsoft の WSL 拡張機能をインストール

3. **WSL に接続**
   - VSCode の左下に「><」アイコンが出現
   - クリックして「Connect to WSL」を選択
   - Ubuntu が選択肢に表示される

#### WSL 接続後の VSCode

**接続すると：**
- **Ubuntu のファイルシステムに直接アクセス**
- **Ubuntu のターミナルが VSCode 内で開く**
- **Ubuntu の Python/Node.js が使える**
- **デバッグ実行も Ubuntu 環境で動作**

### 実践的な開発ワークフロー

#### ステップ1：プロジェクト作成
```bash
# Ubuntu ターミナルでプロジェクト作成
mkdir ~/projects
cd ~/projects
mkdir my-python-app
cd my-python-app
```

#### ステップ2：VSCode で開く
```bash
# Ubuntu で code コマンドを実行
code .
# → VSCode が Ubuntu 環境で開く
```

#### ステップ3：Python 開発
```python
# main.py を作成
print("Hello from WSL Ubuntu!")
```

```bash
# Ubuntu で実行
python3 main.py
```

#### ステップ4：VSCode での実行・デバッグ
- VSCode のターミナルで `python3 main.py` を実行
- デバッガーでステップ実行可能
- ブレークポイント設定可能

### ファイル共有の仕組み

#### Windows と Ubuntu のファイル共有

```
Windows 側: C:\Users\YourName\projects\
Ubuntu 側: /mnt/c/Users/YourName/projects/
```

**特徴：**
- **Windows ファイル** → Ubuntu から `/mnt/c/` でアクセス
- **Ubuntu ファイル** → Windows から `\\wsl$\Ubuntu\home\username\` でアクセス
- **VSCode** → どちらのファイルもシームレスに編集可能

### 実行環境の違い

| 環境 | Python 実行 | Node.js 実行 | Docker |
|------|-------------|--------------|--------|
| **Windows 直接** | ❌ 環境構築必要 | ❌ 環境構築必要 | ❌ Hyper-V 設定必要 |
| **WSL Ubuntu** | ✅ apt install で即使用 | ✅ apt install で即使用 | ✅ apt install で即使用 |
| **VSCode + WSL** | ✅ Ubuntu 環境で実行 | ✅ Ubuntu 環境で実行 | ✅ Ubuntu 環境で実行 |

### 開発のメリット

#### 1. **本番環境と同じ**
- AWS、Azure、Google Cloud のサーバーは全て Linux
- WSL で開発すれば、本番環境との差異なし

#### 2. **高速な開発**
- Windows の遅いファイルシステムを使わず、Linux の高速ファイルシステムを使用
- コンパイル・実行が速い

#### 3. **完全な Linux ツールチェーン**
- grep、awk、sed、curl、wget など全て使用可能
- シェルスクリプトが本物の Linux で動作

#### 4. **コンテナ開発**
- Docker Desktop for Windows より高速
- Kubernetes 開発も可能

### 実際の開発例：Webアプリ作成

#### ステップ1：環境構築
```bash
# Ubuntu で Node.js インストール
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# プロジェクト作成
mkdir ~/web-app
cd ~/web-app
npm init -y
npm install express
```

#### ステップ2：コード作成
```javascript
// server.js
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Hello from WSL Ubuntu!');
});

app.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});
```

#### ステップ3：VSCode で実行
```bash
# VSCode のターミナルで実行
node server.js
# → http://localhost:3000 でアクセス可能
```

### 注意点

#### 1. **パフォーマンス**
- 大規模プロジェクトでは WSL の方が高速
- Windows ファイルシステムより Linux の方が優位

#### 2. **ポート共有**
- Ubuntu のポート 3000 は Windows の localhost:3000 でアクセス可能

#### 3. **ファイル権限**
- Ubuntu のファイル権限は Linux 標準
- Windows からアクセスする際は注意

#### 4. **バックアップ**
- Ubuntu のファイルは Windows のバックアップに含まれる

---

### エンジニアロードマップ：Windowsユーザーの最適な学習順序

**WSL上で Python を実行：**
```bash
python3 --version
python3 << 'EOF'
print("Hello, World!")
EOF
```

**WSL上で Node.js を実行：**
```bash
node --version
npm install -g typescript
```

**WSL上で Git を使用：**
```bash
git clone https://github.com/example/repo.git
cd repo
git log --oneline
```

### エンジニアが WSL を使うべき理由

| 場面 | 理由 |
|------|------|
| **Webバックエンド開発** | Node.js、Python、Go などのサーバー言語は Linux ベース |
| **DevOps・インフラ** | Docker、Kubernetes、クラウドツールは全て Linux で動作 |
| **DB操作** | MySQL、PostgreSQL、MongoDB など、サーバーは Linux で稼働 |
| **CI/CD パイプライン** | GitHub Actions、Jenkins などは Linux 上で実行される |
| **コンテナ開発** | Docker コンテナは Linux ベース、本番環境と完全一致 |

### WSL + Bash を使わない場合のデメリット

❌ **コマンドプロンプト/PowerShell のみの場合：**
- Linux の標準コマンドが使えない
- シェルスクリプト習得が複雑
- サーバー環境を再現できない
- 転職時に「Linux 未経験」という大きな弱点

---

### エンジニアロードマップ：Windowsユーザーの最適な学習順序

#### **フェーズ1：環境構築（1時間）**
1. WSL 2 をインストール
2. Ubuntu をセットアップ
3. Bash のターミナルで操作確認

#### **フェーズ2：Bash の基礎（1週間）**
```bash
# 基本コマンド
pwd, ls, cd, mkdir, cp, mv, rm, cat, echo

# パイプとリダイレクト
ls -la | grep ".txt"
echo "Hello" > file.txt

# ファイル権限
chmod +x script.sh
./script.sh
```

#### **フェーズ3：シェルスクリプト（2週間）**
```bash
# ループ
for file in *.txt; do
  echo $file
done

# 条件分岐
if [ -f "config.txt" ]; then
  echo "File exists"
fi
```

#### **フェーズ4：プログラミング言語学習（以降）**
- **Python** → スクリプト、データ分析、機械学習
- **JavaScript/Node.js** → Webバックエンド、フロントエンド
- **Go/Rust** → システムプログラミング、パフォーマンス重視
- **すべて Linux ベースで開発可能**

---

### Windows ユーザーの推奨セットアップ

```
Windows 11
    ↓
WSL 2 インストール
    ↓
Ubuntu 22.04 LTS セットアップ
    ↓
Bash でプログラミング開発
    ↓
VS Code（WSL拡張機能付き）で IDE 開発
```

**VS Code 設定：**
- 「WSL」拡張機能をインストール
- リモート WSL に接続
- WSL 上のファイルを VS Code で直接編集・実行

### PowerShell について

**PowerShell は学ぶべき？**
- エンジニアとしての **優先度は低い**
- 仕事で Windows サーバー管理が必要になったら学べばいい
- DevOps やクラウド開発では Bash で十分

---



#### パターン1：「今すぐシェルを使い始めたい」
→ **コマンドプロンプト** で基本操作から始める
- cd、dir、copy などでファイル操作に慣れる
- 理解しやすく、すぐに実践できる

#### パターン2：「しっかり学びたい・複雑な処理がしたい」
→ **PowerShell** を学ぶ
- スクリプト作成の基礎を習得
- 自動化・バッチ処理が可能に
- 将来的により応用的な処理ができる

#### パターン3：「迷っている」
→ **PowerShell を推奨**
- Windows 10/11 には標準搭載
- Microsoft の公式推奨
- Unix/Linux への移行も容易
- 長期的には PowerShell のスキルが有用

### Windows Subsystem for Linux（WSL）という選択肢

Windowsで本格的なLinux環境を使いたい場合：
- **WSL（Windows Subsystem for Linux）** のインストール
- 実際のbashやzshが使える
- Linux コマンドをそのまま利用可能
- 開発環境として最適

---

## 最初のコマンド

### Mac/Linuxの場合

**現在のディレクトリを表示：**
```bash
pwd  # print working directory
```

**ファイル一覧を表示：**
```bash
ls  # list
```

**詳細情報を表示：**
```bash
ls -l
```

### Windowsの場合

**現在のディレクトリを表示：**
```cmd
cd  # change directory（引数なしで実行）
```

**ファイル一覧を表示：**
```cmd
dir  # directory list
```

---

## コマンドの組み合わせ方

### パイプ（|）
複数のコマンドを組み合わせ、前のコマンド出力を次のコマンド入力として利用：

```bash
ls -l | grep "txt"
# → 詳細情報の中から「txt」という文字を含む行だけを表示
```

### リダイレクト（>、>>）

**出力をファイルに保存：**
```bash
ls -l > file_list.txt  # 上書き
ls -l >> file_list.txt  # 追記
```

**ファイルをコマンド入力として使用：**
```bash
cat < input.txt
```

---

## シェルが使える環境

- **Windows：** 「コマンドプロンプト」「PowerShell」「WSL（Windows Subsystem for Linux）」
- **Mac：** 「ターミナル」アプリで利用可能
- **Linux：** デフォルトで「ターミナル」「コンソール」で利用可能

---

## 他のプログラミング言語との比較

### シェルが向いている場面
- ファイル操作、システム管理などのタスク自動化
- サーバー管理・運用業務
- 定期的なバッチ処理

### Python、Javaなどが向いている場面
- Webアプリケーション開発
- 複雑なアルゴリズムの実装
- 大規模なデータ処理
- 複雑なデータ構造の扱い

### 大切なこと
**適材適所で使い分けることが重要です。** Shellの良い点を最大限に活かし、苦手な部分は他の言語やツールで補うという考え方が、効率的なIT作業への近道となります。

---

## まとめ

シェルは、コンピュータと直接対話するための強力なツールです。「システムの操作」や「既存のコマンドを組み合わせてタスクを自動化する」という用途において、非常に効率的に扱えます。サーバー管理、開発環境のセットアップ、定期的なバッチ処理など、日々のIT作業で活躍します。

初心者であっても、基本的なコマンドと仕組みを理解すれば、Shellの強力さを活用できます。まずは「pwd」「ls」「cd」といった基本的なコマンドから始めて、段階的に学習を進めることをお勧めします。
