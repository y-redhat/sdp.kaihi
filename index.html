<!DOCTYPE html>
<html lang="ja" data-theme="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🔍 SafeSurf 動的クローラー</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --bg-primary: #0f172a;
            --bg-secondary: #1e293b;
            --bg-card: #334155;
            --text-primary: #f8fafc;
            --text-secondary: #cbd5e1;
            --accent: #3b82f6;
            --accent-hover: #2563eb;
            --border: #475569;
            --success: #10b981;
            --warning: #f59e0b;
            --danger: #ef4444;
        }
        [data-theme="light"] {
            --bg-primary: #ffffff;
            --bg-secondary: #f1f5f9;
            --bg-card: #e2e8f0;
            --text-primary: #1e293b;
            --text-secondary: #64748b;
            --border: #cbd5e1;
        }
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', system-ui, sans-serif;
        }
        body {
            background: var(--bg-primary);
            color: var(--text-primary);
            min-height: 100vh;
            transition: background 0.3s ease;
            line-height: 1.6;
            padding: 20px;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        header {
            text-align: center;
            margin-bottom: 40px;
            padding-bottom: 20px;
            border-bottom: 2px solid var(--accent);
        }
        h1 {
            font-size: 2.8rem;
            margin-bottom: 10px;
            background: linear-gradient(90deg, var(--accent), var(--success));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
        }
        .tagline {
            color: var(--text-secondary);
            font-size: 1.1rem;
            margin-top: 10px;
        }
        .control-panel {
            background: var(--bg-secondary);
            border-radius: 16px;
            padding: 30px;
            margin-bottom: 30px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.3);
            border: 1px solid var(--border);
        }
        .input-group {
            display: flex;
            gap: 15px;
            margin-bottom: 25px;
        }
        #urlInput {
            flex: 1;
            padding: 18px 25px;
            background: var(--bg-card);
            border: 2px solid var(--border);
            border-radius: 12px;
            color: var(--text-primary);
            font-size: 1.1rem;
            transition: all 0.3s;
        }
        #urlInput:focus {
            outline: none;
            border-color: var(--accent);
            box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.2);
        }
        #crawlBtn {
            background: linear-gradient(135deg, var(--accent), var(--success));
            color: white;
            border: none;
            border-radius: 12px;
            padding: 0 40px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            gap: 12px;
        }
        #crawlBtn:hover:not(:disabled) {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(59, 130, 246, 0.4);
        }
        #crawlBtn:disabled {
            opacity: 0.6;
            cursor: not-allowed;
        }
        .status-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px;
            background: var(--bg-card);
            border-radius: 12px;
            margin-top: 20px;
        }
        #statusText {
            font-weight: 500;
        }
        .stats {
            display: flex;
            gap: 25px;
            color: var(--text-secondary);
        }
        .results-container {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 30px;
            margin-top: 30px;
        }
        .main-content, .sidebar {
            background: var(--bg-secondary);
            border-radius: 16px;
            padding: 30px;
            border: 1px solid var(--border);
        }
        .section-title {
            font-size: 1.5rem;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 2px solid var(--accent);
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .html-preview {
            background: var(--bg-card);
            border-radius: 12px;
            padding: 20px;
            max-height: 400px;
            overflow-y: auto;
            white-space: pre-wrap;
            font-family: 'Monaco', 'Courier New', monospace;
            font-size: 0.9rem;
            line-height: 1.5;
        }
        .images-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }
        .image-card {
            background: var(--bg-card);
            border-radius: 12px;
            overflow: hidden;
            border: 1px solid var(--border);
            transition: transform 0.3s;
        }
        .image-card:hover {
            transform: translateY(-5px);
        }
        .image-card img {
            width: 100%;
            height: 150px;
            object-fit: cover;
            display: block;
        }
        .image-meta {
            padding: 12px;
            font-size: 0.85rem;
            color: var(--text-secondary);
        }
        .meta-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
            margin-top: 20px;
        }
        .meta-card {
            background: var(--bg-card);
            padding: 20px;
            border-radius: 12px;
            text-align: center;
        }
        .meta-value {
            font-size: 2rem;
            font-weight: 700;
            color: var(--accent);
            margin: 10px 0;
        }
        .theme-toggle {
            position: fixed;
            top: 25px;
            right: 25px;
            background: var(--bg-secondary);
            border: 1px solid var(--border);
            border-radius: 50%;
            width: 55px;
            height: 55px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            font-size: 1.5rem;
            z-index: 100;
            transition: all 0.3s;
        }
        .theme-toggle:hover {
            transform: rotate(30deg);
            background: var(--accent);
            color: white;
        }
        .loading {
            display: none;
            text-align: center;
            padding: 40px;
        }
        .spinner {
            width: 60px;
            height: 60px;
            border: 5px solid var(--border);
            border-top: 5px solid var(--accent);
            border-radius: 50%;
            animation: spin 1s linear infinite;
            margin: 0 auto 20px;
        }
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        .error-box {
            background: linear-gradient(135deg, #fef2f2, #fee);
            color: var(--danger);
            padding: 20px;
            border-radius: 12px;
            border-left: 5px solid var(--danger);
            margin: 20px 0;
            display: none;
        }
        @media (max-width: 900px) {
            .results-container {
                grid-template-columns: 1fr;
            }
            .input-group {
                flex-direction: column;
            }
            #crawlBtn {
                justify-content: center;
                padding: 18px;
            }
        }
    </style>
</head>
<body>
    <div class="theme-toggle" onclick="toggleTheme()">
        <i class="fas fa-moon"></i>
    </div>

    <div class="container">
        <header>
            <h1><i class="fas fa-robot"></i> SafeSurf 動的クローラー</h1>
            <p class="tagline">任意のURLを入力 → JavaScript実行 → HTML/CSS/画像を安全に取得・表示</p>
        </header>

        <div class="control-panel">
            <div class="input-group">
                <input type="url" id="urlInput" placeholder="https://example.com (HTTP/HTTPS必須)">
                <button id="crawlBtn" onclick="startCrawl()">
                    <i class="fas fa-play"></i> クロール実行
                </button>
            </div>
            <div class="status-bar">
                <div id="statusText">準備完了。URLを入力してください。</div>
                <div class="stats">
                    <span id="timeStat"><i class="fas fa-clock"></i> -</span>
                    <span id="sizeStat"><i class="fas fa-database"></i> -</span>
                </div>
            </div>
        </div>

        <div class="loading" id="loading">
            <div class="spinner"></div>
            <h3>ターゲットサイトを動的にクロール中...</h3>
            <p>JavaScriptの実行、画像取得、完全レンダリングを行っています。</p>
            <p id="waitMessage">(無料サーバーのため、初回起動時は最大60秒かかる場合があります)</p>
        </div>

        <div class="error-box" id="errorBox"></div>

        <div class="results-container" id="resultsContainer" style="display: none;">
            <div class="main-content">
                <h3 class="section-title"><i class="fas fa-code"></i> 取得したHTML (プレビュー)</h3>
                <div class="html-preview" id="htmlPreview"></div>

                <h3 class="section-title" style="margin-top: 30px;">
                    <i class="fas fa-images"></i> 取得した画像 <span id="imageCount"></span>
                </h3>
                <div class="images-grid" id="imagesGrid"></div>
            </div>

            <div class="sidebar">
                <h3 class="section-title"><i class="fas fa-info-circle"></i> サイト情報</h3>
                <div id="siteMetadata">情報を取得中...</div>

                <h3 class="section-title" style="margin-top: 30px;">
                    <i class="fas fa-chart-bar"></i> クロール統計
                </h3>
                <div class="meta-grid">
                    <div class="meta-card">
                        <div><i class="fas fa-file-alt"></i> HTMLサイズ</div>
                        <div class="meta-value" id="statHtml">-</div>
                        <div>文字</div>
                    </div>
                    <div class="meta-card">
                        <div><i class="fas fa-image"></i> 画像数</div>
                        <div class="meta-value" id="statImages">-</div>
                        <div>枚</div>
                    </div>
                    <div class="meta-card">
                        <div><i class="fas fa-paint-brush"></i> CSSファイル</div>
                        <div class="meta-value" id="statCSS">-</div>
                        <div>個</div>
                    </div>
                    <div class="meta-card">
                        <div><i class="fas fa-cogs"></i> JSファイル</div>
                        <div class="meta-value" id="statJS">-</div>
                        <div>個</div>
                    </div>
                </div>

                <h3 class="section-title" style="margin-top: 30px;">
                    <i class="fas fa-stopwatch"></i> パフォーマンス
                </h3>
                <div id="performanceInfo"></div>
            </div>
        </div>
    </div>

    <script>
        // ★★★ ここをあなたのRenderサーバーのURLに必ず書き換えてください ★★★
        const RENDER_API_BASE = 'https://nn-tool-arasi.onrender.com';
        // ★★★ 例えば： const RENDER_API_BASE = 'https://your-api-name.onrender.com'; ★★★

        let currentTheme = 'dark';

        // テーマ切り替え
        function toggleTheme() {
            const root = document.documentElement;
            const icon = document.querySelector('.theme-toggle i');
            if (currentTheme === 'dark') {
                root.setAttribute('data-theme', 'light');
                icon.className = 'fas fa-sun';
                currentTheme = 'light';
            } else {
                root.setAttribute('data-theme', 'dark');
                icon.className = 'fas fa-moon';
                currentTheme = 'dark';
            }
        }

        // クロール実行
        async function startCrawl() {
            const urlInput = document.getElementById('urlInput').value.trim();
            if (!urlInput) {
                showError('URLを入力してください。');
                return;
            }
            if (!urlInput.startsWith('http')) {
                showError('URLは「http://」または「https://」で始めてください。');
                return;
            }

            // UI状態を更新
            const btn = document.getElementById('crawlBtn');
            btn.disabled = true;
            btn.innerHTML = '<i class="fas fa-spinner fa-spin"></i> クロール中...';
            document.getElementById('loading').style.display = 'block';
            document.getElementById('resultsContainer').style.display = 'none';
            document.getElementById('errorBox').style.display = 'none';
            updateStatus('Renderサーバーにリクエストを送信しています...');

            try {
                const startTime = Date.now();
                const response = await fetch(`${RENDER_API_BASE}/api/crawl`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ url: urlInput })
                });

                const data = await response.json();
                const totalTime = (Date.now() - startTime) / 1000;

                if (!response.ok || !data.success) {
                    throw new Error(data.error || `HTTP ${response.status}: サーバーエラー`);
                }

                // 成功時の処理
                updateStatus(`クロール成功 (${totalTime.toFixed(1)}秒)`);
                document.getElementById('timeStat').innerHTML = `<i class="fas fa-clock"></i> ${data.processing_time || totalTime.toFixed(1)}秒`;
                document.getElementById('sizeStat').innerHTML = `<i class="fas fa-database"></i> ${formatBytes(data.data.html_full?.length || 0)}`;
                displayResults(data);

            } catch (error) {
                showError(`クロール失敗: ${error.message}`);
                console.error('Crawl error:', error);
            } finally {
                // UI状態をリセット
                btn.disabled = false;
                btn.innerHTML = '<i class="fas fa-play"></i> クロール実行';
                document.getElementById('loading').style.display = 'none';
            }
        }

        // 結果を画面に表示
        function displayResults(data) {
            const d = data.data;

            // 1. メタデータ
            document.getElementById('siteMetadata').innerHTML = `
                <p><strong>タイトル:</strong> ${d.metadata?.title || 'なし'}</p>
                <p><strong>取得元URL:</strong> <a href="${d.url}" target="_blank">${d.url}</a></p>
                <p><strong>説明:</strong> ${d.metadata?.description || 'なし'}</p>
                <p><strong>ビューポート:</strong> ${d.metadata?.viewport || 'デフォルト'}</p>
            `;

            // 2. HTMLプレビュー
            document.getElementById('htmlPreview').textContent = d.html_preview;

            // 3. 画像グリッド
            const imagesGrid = document.getElementById('imagesGrid');
            const imageCount = d.resources?.images?.length || 0;
            document.getElementById('imageCount').textContent = `(${imageCount}枚)`;
            document.getElementById('statImages').textContent = imageCount;

            imagesGrid.innerHTML = '';
            if (imageCount > 0) {
                d.resources.images.forEach(img => {
                    if (img.data) {
                        const imgEl = document.createElement('div');
                        imgEl.className = 'image-card';
                        imgEl.innerHTML = `
                            <img src="${img.data}" alt="取得画像" onerror="this.style.display='none'">
                            <div class="image-meta">${formatBytes(img.size)} • Base64</div>
                        `;
                        imagesGrid.appendChild(imgEl);
                    }
                });
            } else {
                imagesGrid.innerHTML = '<p style="color: var(--text-secondary);">画像はBase64データとして取得されませんでした。</p>';
            }

            // 4. 統計情報
            document.getElementById('statHtml').textContent = d.html_full?.length.toLocaleString() || '0';
            document.getElementById('statCSS').textContent = d.resources_summary?.stylesheets || 0;
            document.getElementById('statJS').textContent = d.resources_summary?.scripts || 0;

            // 5. パフォーマンス情報
            document.getElementById('performanceInfo').innerHTML = `
                <p><strong>総処理時間:</strong> ${data.processing_time || '不明'}秒</p>
                <p><strong>取得リソース:</strong> ${Object.values(d.resources_summary || {}).reduce((a, b) => a + b, 0)}個</p>
                <p><strong>スクリーンショット:</strong> ${d.screenshot_available ? '✅ 取得済み' : '❌ なし'}</p>
            `;

            // 結果コンテナを表示
            document.getElementById('resultsContainer').style.display = 'grid';
        }

        // ステータスバー更新
        function updateStatus(text) {
            document.getElementById('statusText').textContent = text;
        }

        // エラー表示
        function showError(message) {
            const errorBox = document.getElementById('errorBox');
            errorBox.innerHTML = `<strong><i class="fas fa-exclamation-triangle"></i> エラー</strong><br>${message}`;
            errorBox.style.display = 'block';
            updateStatus('エラーが発生しました。');
        }

        // バイト数をフォーマット
        function formatBytes(bytes) {
            if (bytes === 0) return '0 B';
            const k = 1024;
            const sizes = ['B', 'KB', 'MB', 'GB'];
            const i = Math.floor(Math.log(bytes) / Math.log(k));
            return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + ' ' + sizes[i];
        }

        // Enterキーでクロール開始
        document.getElementById('urlInput').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') startCrawl();
        });

        // 初回起動時のサーバーウォームアップ（オプション）
        window.onload = function() {
            // 必要に応じて、起動時にサーバーを叩いてウォームアップすることも可能
            // fetch(`${RENDER_API_BASE}/health`).catch(() => {});
        };
    </script>
</body>
</html>
