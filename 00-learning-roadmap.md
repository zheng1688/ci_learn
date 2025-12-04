# GitHub Actions 學習路線圖

## 🎯 學習目標

從零開始建立 GitHub Actions Workflow，逐步掌握自動化建置、測試與部署。

---

## 📍 學習路線總覽

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      GitHub Actions 學習路線圖                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Phase 1: 基礎入門 (1-2 週)                                                 │
│  ════════════════════════                                                   │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐                  │
│  │ Step 1  │───▶│ Step 2  │───▶│ Step 3  │───▶│ Step 4  │                  │
│  │環境準備  │    │第一個    │    │基本語法  │    │變數與    │                  │
│  │         │    │Workflow │    │學習     │    │條件     │                  │
│  └─────────┘    └─────────┘    └─────────┘    └─────────┘                  │
│       │                                              │                      │
│       ▼                                              ▼                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ ✅ 檢查點: 能建立基本 Workflow，理解 jobs、steps、env                │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                      │                                      │
│                                      ▼                                      │
│  Phase 2: 實戰應用 (2-3 週)                                                 │
│  ════════════════════════                                                   │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐                  │
│  │ Step 5  │───▶│ Step 6  │───▶│ Step 7  │───▶│ Step 8  │                  │
│  │建置專案  │    │自動測試  │    │Artifacts│    │環境部署  │                  │
│  │         │    │         │    │與 Cache │    │         │                  │
│  └─────────┘    └─────────┘    └─────────┘    └─────────┘                  │
│       │                                              │                      │
│       ▼                                              ▼                      │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ ✅ 檢查點: 完整的 Build → Test → Deploy Workflow                    │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                      │                                      │
│                                      ▼                                      │
│  Phase 3: 進階技能 (選修)                                                   │
│  ════════════════════════                                                   │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐                  │
│  │ Step 9  │    │ Step 10 │    │ Step 11 │    │ Step 12 │                  │
│  │Docker   │    │安全掃描  │    │可重用    │    │Matrix   │                  │
│  │建置     │    │         │    │Workflow │    │策略     │                  │
│  └─────────┘    └─────────┘    └─────────┘    └─────────┘                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🚀 Phase 1: 基礎入門

### Step 1: 環境準備 (Day 1)

**目標**: 確保有可用的 GitHub 環境和測試專案

```
需要準備：
┌────────────────────────────────────────┐
│  □ GitHub 帳號 (github.com)            │
│  □ 建立一個測試專案 (Repository)        │
│  □ 了解 GitHub Actions 是什麼          │
│  □ 知道 Workflow 檔案放在哪裡           │
└────────────────────────────────────────┘
```

**實作任務**:
1. 登入 GitHub，建立新 Repository `actions-practice`
2. 建立 `.github/workflows/` 目錄
3. 了解 GitHub Actions 免費額度 (Public repo 無限制)

**GitHub Actions vs GitLab CI 對照**:
```
┌──────────────────────┬────────────────────────────────┐
│ GitLab CI            │ GitHub Actions                 │
├──────────────────────┼────────────────────────────────┤
│ .gitlab-ci.yml       │ .github/workflows/*.yml        │
│ Pipeline             │ Workflow                       │
│ Stage                │ Job (jobs 間可設定依賴)         │
│ Job                  │ Step                           │
│ Runner               │ Runner (GitHub-hosted/Self)    │
│ variables            │ env / secrets                  │
│ artifacts            │ actions/upload-artifact        │
│ cache                │ actions/cache                  │
└──────────────────────┴────────────────────────────────┘
```

---

### Step 2: 第一個 Workflow (Day 2-3)

**目標**: 建立並執行第一個 Workflow

**建立 `.github/workflows/hello.yml`**:
```yaml
# 最簡單的 Workflow
name: Hello World

on:
  push:
    branches: [main]
  workflow_dispatch:  # 允許手動觸發

jobs:
  say-hello:
    runs-on: ubuntu-latest
    steps:
      - name: Say Hello
        run: echo "Hello, GitHub Actions!"
      
      - name: Show Info
        run: |
          echo "這是我的第一個 Workflow"
          date
          echo "Branch: ${{ github.ref_name }}"
```

**驗證步驟**:
```
┌─────────────────────────────────────────────────────────────────┐
│  1. 建立 .github/workflows/hello.yml                            │
│  2. Commit & Push                                               │
│  3. 到 GitHub → Actions 頁籤查看                                 │
│  4. 點進去看 Job 的執行日誌                                      │
│                                                                 │
│  ✓ 成功標準: 看到綠色的 ✓ 狀態                                   │
└─────────────────────────────────────────────────────────────────┘
```

---

### Step 3: 基本語法學習 (Day 4-5)

**目標**: 理解 jobs、steps、needs 的關係

**練習: 多 Job Workflow**:
```yaml
# 三個 Job 的 Workflow
name: Build and Test

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  # 建置階段
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      
      - name: Build
        run: |
          echo "=== 建置階段 ==="
          echo "編譯程式碼..."
          mkdir -p build
          echo "build output" > build/app.txt
      
      - name: Upload Artifact
        uses: actions/upload-artifact@v4
        with:
          name: build-output
          path: build/

  # 測試階段
  test:
    runs-on: ubuntu-latest
    needs: build  # 等待 build 完成
    steps:
      - name: Download Artifact
        uses: actions/download-artifact@v4
        with:
          name: build-output
          path: build/
      
      - name: Test
        run: |
          echo "=== 測試階段 ==="
          echo "執行測試..."
          cat build/app.txt
          echo "測試通過!"

  # 部署階段
  deploy:
    runs-on: ubuntu-latest
    needs: test  # 等待 test 完成
    if: github.ref == 'refs/heads/main'  # 只在 main 分支
    steps:
      - name: Deploy
        run: |
          echo "=== 部署階段 ==="
          echo "部署應用程式..."
```

**觀察重點**:
```
┌───────────────────────────────────────────────────────────┐
│  □ jobs 下定義多個工作                                    │
│  □ needs 定義依賴關係（執行順序）                          │
│  □ 沒有 needs 的 jobs 會並行執行                          │
│  □ uses 使用現成的 Action                                 │
│  □ with 傳遞參數給 Action                                 │
│  □ if 條件判斷是否執行                                    │
└───────────────────────────────────────────────────────────┘
```

---

### Step 4: 變數與 Secrets (Day 6-7)

**目標**: 學會使用變數、Secrets 和條件執行

**練習: 變數使用**:
```yaml
name: Variables Demo

on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      environment:
        description: '部署環境'
        required: true
        default: 'staging'
        type: choice
        options:
          - staging
          - production

env:
  APP_NAME: my-app
  BUILD_ENV: development

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Show Variables
        run: |
          echo "App Name: ${{ env.APP_NAME }}"
          echo "Build Env: ${{ env.BUILD_ENV }}"
          echo "Branch: ${{ github.ref_name }}"
          echo "Commit SHA: ${{ github.sha }}"
          echo "Short SHA: ${GITHUB_SHA::7}"
          echo "Actor: ${{ github.actor }}"
          echo "Repository: ${{ github.repository }}"

  deploy:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to Environment
        env:
          DEPLOY_TARGET: ${{ github.event.inputs.environment || 'staging' }}
        run: |
          echo "Deploying to: $DEPLOY_TARGET"
      
      # 使用 Secrets (需先在 Settings > Secrets 設定)
      - name: Use Secret
        env:
          API_KEY: ${{ secrets.API_KEY }}
        run: |
          if [ -n "$API_KEY" ]; then
            echo "API Key is set (hidden)"
          else
            echo "API Key not set"
          fi
```

**常用 GitHub Context 變數**:
```
┌──────────────────────────┬────────────────────────────────┐
│ 變數                      │ 說明                           │
├──────────────────────────┼────────────────────────────────┤
│ github.ref_name          │ 分支或 Tag 名稱                 │
│ github.sha               │ 完整 Commit SHA                │
│ github.actor             │ 觸發者 GitHub 帳號              │
│ github.repository        │ Repository 名稱 (owner/repo)   │
│ github.event_name        │ 觸發事件 (push, pull_request)  │
│ github.run_id            │ Workflow Run ID                │
│ github.run_number        │ Workflow 執行次數               │
│ runner.os                │ Runner 作業系統                 │
└──────────────────────────┴────────────────────────────────┘
```

**設定 Secrets**:
```
┌─────────────────────────────────────────────────────────────────┐
│  Repository → Settings → Secrets and variables → Actions       │
│                                                                 │
│  → New repository secret                                        │
│    Name: API_KEY                                                │
│    Value: your-secret-value                                     │
│                                                                 │
│  使用方式: ${{ secrets.API_KEY }}                               │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🔧 Phase 2: 實戰應用

### Step 5: 建置真實專案 (Week 2)

選擇您熟悉的語言開始：

**Node.js 專案範例**:
```yaml
name: Node.js CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        node-version: [18, 20]  # 測試多個 Node 版本
    
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      
      - name: Setup Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'npm'
      
      - name: Install Dependencies
        run: npm ci
      
      - name: Build
        run: npm run build
      
      - name: Test
        run: npm test
      
      - name: Upload Build Artifact
        uses: actions/upload-artifact@v4
        with:
          name: dist-${{ matrix.node-version }}
          path: dist/
```

**Python 專案範例**:
```yaml
name: Python CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        python-version: ['3.10', '3.11', '3.12']
    
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      
      - name: Setup Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
          cache: 'pip'
      
      - name: Install Dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
      
      - name: Lint
        run: |
          pip install flake8
          flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
      
      - name: Test
        run: |
          pip install pytest
          pytest tests/ -v
```

---

### Step 6-7: Cache 與 Artifacts (Week 2-3)

**理解差異**:
```
┌─────────────────────────────────────────────────────────────────┐
│                   Cache vs Artifacts                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Cache (快取)                    Artifacts (產出物)             │
│  ┌─────────────────────┐        ┌─────────────────────┐        │
│  │ • 加速建置          │        │ • 傳遞建置結果       │        │
│  │ • 跨 Workflow 共用  │        │ • 同 Workflow 內傳遞 │        │
│  │ • 依賴套件快取      │        │ • 可下載            │        │
│  │ • 用 actions/cache  │        │ • 用 upload/download │        │
│  └─────────────────────┘        └─────────────────────┘        │
│                                                                 │
│  適用場景:                       適用場景:                      │
│  - node_modules                 - 編譯後的執行檔                │
│  - pip cache                    - 測試報告                      │
│  - maven repository             - 覆蓋率報告                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Cache 使用範例**:
```yaml
name: Build with Cache

on: push

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'  # 內建 npm 快取
      
      # 或使用 actions/cache 手動設定
      - name: Cache node_modules
        uses: actions/cache@v4
        with:
          path: node_modules
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-
      
      - run: npm ci
      - run: npm run build
```

**Artifacts 傳遞範例**:
```yaml
name: Build and Deploy

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      
      - run: npm ci
      - run: npm run build
      
      # 上傳產出物
      - name: Upload Build
        uses: actions/upload-artifact@v4
        with:
          name: production-build
          path: dist/
          retention-days: 7

  deploy:
    runs-on: ubuntu-latest
    needs: build
    steps:
      # 下載產出物
      - name: Download Build
        uses: actions/download-artifact@v4
        with:
          name: production-build
          path: dist/
      
      - name: Deploy
        run: |
          echo "Deploying files:"
          ls -la dist/
```

---

### Step 8: 環境部署 (Week 3)

**使用 Environments**:
```yaml
name: Deploy

on:
  push:
    branches: [main, develop]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "Building..."
      - uses: actions/upload-artifact@v4
        with:
          name: app
          path: .

  # 部署到 Staging
  deploy-staging:
    runs-on: ubuntu-latest
    needs: build
    if: github.ref == 'refs/heads/develop'
    environment:
      name: staging
      url: https://staging.example.com
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: app
      - name: Deploy to Staging
        run: echo "Deploying to staging..."

  # 部署到 Production
  deploy-production:
    runs-on: ubuntu-latest
    needs: build
    if: github.ref == 'refs/heads/main'
    environment:
      name: production
      url: https://www.example.com
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: app
      - name: Deploy to Production
        run: echo "Deploying to production..."
```

**設定 Environment 保護規則**:
```
┌─────────────────────────────────────────────────────────────────┐
│  Repository → Settings → Environments → production              │
│                                                                 │
│  ☑ Required reviewers: 選擇需要審核的人                         │
│  ☑ Wait timer: 部署前等待時間                                   │
│  ☑ Deployment branches: 限制哪些分支可以部署                    │
│                                                                 │
│  這樣 production 部署需要人工審核才會執行                        │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📋 快速參考卡

### Workflow 基本結構

```yaml
name: Workflow Name            # Workflow 名稱

on:                            # 觸發條件
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:           # 手動觸發

env:                           # 全域環境變數
  APP_NAME: my-app

jobs:
  job-name:                    # Job 名稱
    runs-on: ubuntu-latest     # 運行環境
    
    env:                       # Job 層級變數
      NODE_ENV: production
    
    steps:
      - name: Step Name        # 步驟名稱
        uses: actions/checkout@v4  # 使用 Action
      
      - name: Run Command
        run: echo "Hello"      # 執行指令
        
      - name: Multi-line
        run: |                 # 多行指令
          echo "Line 1"
          echo "Line 2"
      
      - name: With Condition
        if: github.ref == 'refs/heads/main'
        run: echo "Only on main"
```

### 常用 Actions

```yaml
# 檢出程式碼
- uses: actions/checkout@v4

# 設定 Node.js
- uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'npm'

# 設定 Python
- uses: actions/setup-python@v5
  with:
    python-version: '3.11'
    cache: 'pip'

# 快取
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}

# 上傳產出物
- uses: actions/upload-artifact@v4
  with:
    name: my-artifact
    path: dist/

# 下載產出物
- uses: actions/download-artifact@v4
  with:
    name: my-artifact
```

### 常用觸發條件

```yaml
on:
  # Push 事件
  push:
    branches: [main, develop]
    branches-ignore: [temp-*]
    paths: ['src/**', '*.js']
    tags: ['v*']
  
  # Pull Request 事件
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]
  
  # 定時執行 (Cron)
  schedule:
    - cron: '0 0 * * *'  # 每天午夜
  
  # 手動觸發
  workflow_dispatch:
    inputs:
      environment:
        description: 'Deploy environment'
        required: true
        default: 'staging'
```

### 除錯技巧

```
┌─────────────────────────────────────────────────────────────────┐
│  Workflow 失敗時的檢查步驟：                                     │
│                                                                 │
│  1. 點進失敗的 Job → 查看 Log 找錯誤訊息                         │
│  2. 檢查 YAML 語法 → 用 VS Code + YAML 擴充套件                  │
│  3. 確認 secrets 是否設定 → Settings → Secrets                  │
│  4. 檢查 Action 版本 → 使用 @v4 而非 @master                     │
│  5. 確認檔案路徑 → 相對於 repository 根目錄                      │
│                                                                 │
│  常用除錯方式：                                                  │
│  - run: echo "${{ toJson(github) }}"   # 印出 context           │
│  - run: ls -la                          # 列出檔案               │
│  - run: pwd                             # 顯示當前目錄           │
│  - run: env | sort                      # 列出環境變數           │
│                                                                 │
│  啟用 Debug Log：                                                │
│  → Settings → Secrets → ACTIONS_STEP_DEBUG = true               │
└─────────────────────────────────────────────────────────────────┘
```

---

## ✅ 學習檢核清單

### Phase 1 完成標準
- [ ] 能建立 `.github/workflows/*.yml` 檔案
- [ ] 理解 jobs 和 steps 的關係
- [ ] 會使用 run 執行指令
- [ ] 會使用 uses 呼叫 Action
- [ ] 會使用 env 和 secrets
- [ ] 理解 if 條件判斷
- [ ] 能查看 Workflow 執行結果和日誌

### Phase 2 完成標準
- [ ] 能為實際專案建立 CI Workflow
- [ ] 會使用 actions/cache 加速建置
- [ ] 會使用 upload/download-artifact 傳遞檔案
- [ ] 會使用 matrix 測試多版本
- [ ] 能設定 Environment 和保護規則
- [ ] 能除錯並修復 Workflow 問題

---

## 🎯 今天就開始！

**第一步行動**:

```
1. 開啟 GitHub
2. 建立新 Repository "actions-practice"
3. 建立檔案 .github/workflows/hello.yml，貼上以下內容：

   name: Hello World
   
   on:
     push:
       branches: [main]
     workflow_dispatch:
   
   jobs:
     hello:
       runs-on: ubuntu-latest
       steps:
         - name: Say Hello
           run: |
             echo "Hello, GitHub Actions!"
             echo "我開始學習 CI 了！"
             date

4. Commit & Push (或直接在 GitHub 網頁上建立)
5. 到 Actions 頁籤查看結果
```

**恭喜！你已經開始 GitHub Actions 之旅了！** 🎉

---

## 📚 推薦學習資源

| 資源 | 說明 |
|------|------|
| [GitHub Actions 官方文件](https://docs.github.com/en/actions) | 最完整的官方文件 |
| [Marketplace](https://github.com/marketplace?type=actions) | 找現成的 Action |
| [Awesome Actions](https://github.com/sdras/awesome-actions) | 精選 Action 清單 |
| [GitHub Learning Lab](https://lab.github.com) | 互動式教學 |

---

## 🔄 GitHub Actions vs GitLab CI 對照表

| 功能 | GitHub Actions | GitLab CI |
|------|---------------|-----------|
| 設定檔位置 | `.github/workflows/*.yml` | `.gitlab-ci.yml` |
| 執行單位 | Workflow → Job → Step | Pipeline → Stage → Job |
| 依賴管理 | `needs: [job1]` | `stage` 順序 / `needs` |
| 條件執行 | `if: condition` | `rules` / `only/except` |
| 環境變數 | `env:` / `${{ secrets.XX }}` | `variables:` |
| 快取 | `actions/cache@v4` | `cache:` |
| 產出物 | `actions/upload-artifact@v4` | `artifacts:` |
| 手動觸發 | `workflow_dispatch` | `when: manual` |
| 定時排程 | `schedule: cron` | `schedules:` |
| 可重用 | Reusable Workflows | `include:` |
| 矩陣建置 | `strategy.matrix` | `parallel:matrix` |

---

> 💡 **提示**: 學習 CI 最重要的是動手做！每學一個概念就實際執行看看，觀察結果，這樣學得最快。
