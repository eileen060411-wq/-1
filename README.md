<header class="bg-white border-b border-slate-200 sticky top-0 z-50">
    <div class="max-w-4xl mx-auto px-4 py-3 flex flex-col sm:flex-row justify-between items-center gap-3">
        <div class="flex items-center gap-2">
            <span class="text-2xl">📑</span>
            <h1 class="text-xl font-bold text-slate-900">AI 體檢報告智慧分析助手</h1>
        </div>
        <div class="w-full sm:w-auto flex items-center gap-2 bg-slate-100 px-3 py-1.5 rounded-lg border border-slate-300">
            <i class="fa-solid fa-key text-slate-400 text-sm"></i>
            <input type="password" id="apiKey" placeholder="請輸入 Gemini API Key" 
                   class="bg-transparent text-sm focus:outline-none w-full sm:w-48 text-slate-700" />
            <span class="text-xs text-slate-400 border-l border-slate-300 pl-2 hidden md:inline" title="您的 Key 僅在本地瀏覽器使用，絕不上傳伺服器">本地安全</span>
        </div>
    </div>
</header>

<main class="max-w-4xl mx-auto px-4 py-8">
    
    <section id="welcomeSection" class="text-center my-8 md:my-12">
        <h2 class="text-3xl md:text-4xl font-extrabold text-slate-900 mb-3 tracking-tight">
            拍照上傳，一鍵獲取您的專屬健康調理計畫
        </h2>
        <p class="text-slate-500 max-w-xl mx-auto mb-8">
            免去繁瑣的醫學名詞查詢。只需拍下您的體檢報告，AI 就會自動幫您抓出紅字異常，並給予最貼心的白話解說與日常改善方針。
        </p>

        <div class="medical-card p-8 max-w-md mx-auto border-2 border-dashed border-blue-200 hover:border-blue-400 transition-all shadow-md">
            <label class="cursor-pointer flex flex-col items-center justify-center gap-4 group">
                <div class="w-20 h-20 bg-blue-50 rounded-full flex items-center justify-center text-blue-500 group-hover:scale-105 transition-transform">
                    <i class="fa-solid fa-camera text-3xl"></i>
                </div>
                <div class="text-center">
                    <span class="block text-lg font-semibold text-slate-700">📸 拍攝 / 上傳體檢報告</span>
                    <span class="text-sm text-slate-400 mt-1 block">支援手機相機直拍、PNG 或 JPG 格式</span>
                </div>
                <input type="file" id="imageInput" accept="image/*" capture="environment" class="hidden" onchange="handleFileSelect(event)">
            </label>
        </div>
    </section>

    <section id="loadingSection" class="hidden text-center my-12">
        <div class="medical-card p-6 max-w-sm mx-auto flex flex-col items-center gap-4">
            <div class="animate-spin rounded-full h-12 w-12 border-4 border-blue-500 border-t-transparent"></div>
            <p class="text-lg font-medium text-slate-700">👨⚕️ AI 醫師正在仔細閱讀您的報告...</p>
            <p class="text-sm text-slate-400">這大約需要 15-30 秒，請勿關閉視窗</p>
            <img id="previewImage" class="w-full max-h-48 object-contain rounded-lg border mt-2 shadow-sm" alt="報告預覽">
        </div>
    </section>

    <section id="resultSection" class="hidden space-y-6">
        
        <div class="flex justify-between items-center bg-white p-4 rounded-xl shadow-sm">
            <button onclick="resetApp()" class="text-sm font-medium text-blue-600 hover:text-blue-800 flex items-center gap-1">
                <i class="fa-solid fa-arrow-left"></i> 重新上傳
            </button>
            <div class="flex gap-2">
                <button onclick="copyResult()" class="px-3 py-1.5 bg-slate-100 hover:bg-slate-200 rounded-lg text-sm font-medium flex items-center gap-1 transition-colors">
                    <i class="fa-solid fa-copy"></i> 複製文字
                </button>
                <button onclick="window.print()" class="px-3 py-1.5 bg-blue-600 hover:bg-blue-700 text-white rounded-lg text-sm font-medium flex items-center gap-1 transition-colors">
                    <i class="fa-solid fa-download"></i> 列印 / 儲存 PDF
                </button>
            </div>
        </div>

        <div class="bg-amber-50 border-l-4 border-amber-500 p-4 rounded-r-xl shadow-sm">
            <div class="flex gap-2">
                <span class="text-amber-600 font-bold">⚠️</span>
                <p class="text-amber-800 text-sm font-medium">
                    本分析僅供健康管理參考，無法取代專業醫師診斷。若身體嚴重不適，請立即就醫。
                </p>
            </div>
        </div>

        <div class="medical-card p-6 md:p-8">
            <div class="flex items-center gap-2 mb-6 border-b pb-4">
                <span class="text-emerald-500 text-xl"><i class="fa-solid fa-circle-check"></i></span>
                <h3 class="text-xl font-bold text-slate-900">AI 智慧健檢評估報告</h3>
            </div>
            <div id="aiOutput" class="prose prose-slate max-w-none text-slate-700 leading-relaxed"></div>
        </div>

    </section>
</main>

<script>
    let rawAiText = "";

    function handleFileSelect(event) {
        const file = event.target.files[0];
        if (!file) return;

        const apiKey = document.getElementById('apiKey').value.trim();
        if (!apiKey) {
            alert('請先在網頁右上方輸入您的 Gemini API Key 喔！');
            return;
        }

        const reader = new FileReader();
        reader.onload = function(e) {
            document.getElementById('previewImage').src = e.target.result;
            document.getElementById('welcomeSection').classList.add('hidden');
            document.getElementById('loadingSection').classList.remove('hidden');
            
            const base64Data = e.target.result.split(',')[1];
            const mimeType = file.type;
            
            callGeminiVisionAPI(apiKey, base64Data, mimeType);
        };
        reader.readAsDataURL(file);
    }

    async function callGeminiVisionAPI(apiKey, base64Data, mimeType) {
        // 使用 Gemini 2.5 Flash 穩定版端點
        const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${apiKey}`;
        
        const promptText = `
