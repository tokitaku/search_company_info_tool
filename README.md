# search_company_info_tool

## ファイル構成

```
customer-contact/
├── README.md                     # プロジェクト説明ファイル
├── components.py                 # UIコンポーネント定義
├── constants.py                  # 定数定義
├── initialize.py                 # 初期化処理
├── main.py                       # メインアプリケーション
├── utils.py                      # ユーティリティ関数
├── requirements_mac.txt          # Mac用依存パッケージ
├── requirements_windows.txt      # Windows用依存パッケージ
├── data/                         # データディレクトリ
│   ├── rag/                      # RAG用データ
│   │   ├── company/              # 会社情報
│   │   │   ├── 会社概要.pdf
│   │   │   ├── 株主優待について.pdf
│   │   │   └── 環境・エシカルへの取り組み.pdf
│   │   ├── customer/             # 顧客情報
│   │   │   └── お客様情報.pdf
│   │   └── service/              # サービス情報
│   │       ├── EcoTeeの代行出荷サービスについて.docx
│   │       ├── Webサービス「EcoTee Creator」について.docx
│   │       ├── Webサービス「EcoTee Creator」の利用ガイド.docx
│   │       ├── サービス提供に関しての各種取り決め.pdf
│   │       ├── デザインに関すること.pdf
│   │       ├── 主要サービス・製品について.pdf
│   │       └── 商品情報.pdf
│   └── slack/                    # Slack関連データ
│       ├── 問い合わせ対応履歴.csv
│       └── 従業員情報.csv
├── images/                       # 画像ファイル
│   ├── ai_icon.jpg
│   └── user_icon.jpg
└── venv/                         # Python仮想環境
```

## 環境構築

### Python仮想環境のセットアップ

#### 仮想環境の作成
```bash
python -m venv venv
```

#### 仮想環境のアクティベート

**macOS/Linux:**
```bash
source venv/bin/activate
```

**Windows (Command Prompt):**
```cmd
venv\Scripts\activate
```

**Windows (PowerShell):**
```powershell
venv\Scripts\Activate.ps1
```

#### 依存パッケージのインストール

**macOS/Linux:**
```bash
pip install -r requirements_mac.txt
```

**Windows:**
```bash
pip install -r requirements_windows.txt
```

#### アプリケーションの実行
```bash
streamlit run main.py
```