<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>منصة التحدي الاستثماري 2026</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="fonts.googleapis.com" rel="stylesheet">
    <style>
        body { font-family: 'Tajawal', sans-serif; background: #0f172a; color: white; transition: background 0.3s; }
        .card { background: #1e293b; border: 1px solid rgba(255, 255, 255, 0.1); }
        .hidden { display: none !important; }
        @keyframes red-flash {
            0% { background-color: #0f172a; }
            50% { background-color: #450a0a; }
            100% { background-color: #0f172a; }
        }
        .screen-panic { animation: red-flash 0.5s infinite; }
        .timer-danger { color: #ff4444; transform: scale(1.2); transition: all 0.3s; font-weight: 800; }
    </style>
</head>
<body class="flex min-h-screen p-4" id="mainBody">

    <audio id="bgMusic" loop src="www.soundhelix.com"></audio>
    <audio id="tickSound" src="assets.mixkit.co"></audio>

    <!-- 1. واجهة الدخول -->
    <div id="loginSection" class="card w-full max-w-md p-8 rounded-2xl shadow-2xl m-auto text-center">
        <h1 class="text-2xl font-bold mb-6 text-blue-400">دخول المنصة الآمن</h1>
        <input type="text" id="entryName" placeholder="اسم المستخدم" class="w-full p-3 rounded-lg bg-slate-900 border border-slate-700 outline-none text-center mb-4 text-white">
        <button onclick="handleLogin()" class="w-full p-3 bg-blue-600 hover:bg-blue-500 rounded-lg font-bold transition">ابدأ التحدي</button>
    </div>

    <!-- 2. واجهة المستخدم -->
    <div id="userSection" class="hidden flex flex-grow gap-4 w-full max-w-6xl mx-auto">
        <div class="card w-full max-w-md p-8 rounded-2xl shadow-2xl mx-auto relative overflow-hidden text-center">
            <div class="flex justify-between items-center mb-6">
                <h2 id="welcomeUser" class="text-lg font-bold text-blue-400"></h2>
                <button onclick="logout()" class="text-xs bg-gray-700 px-2 py-1 rounded">خروج</button>
            </div>

            <div class="mb-4 p-3 bg-blue-900/50 rounded-lg flex justify-between items-center border border-blue-500/30 text-right">
                <span>رصيدك:</span>
                <span id="userBalanceDisplay" class="font-bold text-xl text-yellow-400">$0.00</span>
            </div>
            
            <div class="text-center mb-6 bg-slate-800 rounded-lg py-4 border border-slate-700">
                <span class="text-sm text-gray-400 block mb-1 text-center">الوقت المتبقي</span>
                <div id="userTimer" class="text-4xl font-bold text-yellow-500 text-center">01:00</div>
            </div>
            
            <div id="activeTradeArea">
                <input type="number" id="investAmount" placeholder="مبلغ الاستثمار ($)" class="w-full p-3 rounded-lg bg-slate-900 border border-slate-700 outline-none text-center mb-4 text-xl text-white">
                <div class="grid grid-cols-2 gap-4">
                    <button id="btnUP" onclick="submitTrade('UP')" class="p-5 bg-green-600 hover:bg-green-500 rounded-xl font-bold text-lg transition shadow-lg active:scale-95">↑ أعلى</button>
                    <button id="btnDOWN" onclick="submitTrade('DOWN')" class="p-5 bg-red-600 hover:bg-red-500 rounded-xl font-bold text-lg transition shadow-lg active:scale-95">↓ أسفل</button>
                </div>
                <p id="userStatus" class="text-center text-xs text-gray-400 mt-4 italic">بانتظار قرارك..</p>
            </div>

            <div id="waitingArea" class="hidden text-center p-6 bg-slate-900 rounded-lg border border-yellow-500/50">
                <div id="finalStatusMsg" class="mb-4 text-white font-bold">انتهت الجولة الحالية</div>
                <button onclick="startNewRound()" class="p-4 bg-indigo-600 hover:bg-indigo-500 rounded-xl font-bold w-full flex items-center justify-center gap-2">
                    🔄 جولة استثمارية جديدة
                </button>
            </div>
        </div>

        <!-- سجل الاستثمارات الدائم -->
        <div id="userLogSection" class="card w-full max-w-xs p-4 rounded-2xl flex flex-col">
            <div class="flex justify-between items-center mb-3 border-b border-blue-500/30 pb-2">
                <h3 class="font-bold text-blue-300 text-sm">سجل الأرباح والخسائر</h3>
                <button onclick="clearUserLog()" class="text-[10px] bg-red-900/50 px-2 py-1 rounded">مسح</button>
            </div>
            <div id="userInvestmentLog" class="overflow-y-auto flex-grow text-[10px] space-y-2"></div>
        </div>
    </div>

    <!-- 3. واجهة المدير -->
    <div id="adminSection" class="card w-full max-w-2xl p-8 rounded-2xl shadow-2xl hidden border-red-500/50 border-2 m-auto text-center">
        <h1 class="text-xl font-bold text-red-500 mb-6">لوحة تحكم المدير</h1>
        <div class="grid grid-cols-2 gap-4 mb-6">
            <div class="bg-slate-900 p-4 rounded border border-green-500/30"><p class="text-xs">سيولة أعلى</p><span id="upTotalMoney" class="text-green-400 font-bold text-2xl">$0</span></div>
            <div class="bg-slate-900 p-4 rounded border border-red-500/30"><p class="text-xs">سيولة أسفل</p><span id="downTotalMoney" class="text-red-400 font-bold text-2xl">$0</span></div>
        </div>
        <div class="overflow-y-auto max-h-48 border border-slate-700 rounded-lg">
            <table class="w-full text-xs text-right text-gray-300">
                <thead class="bg-slate-800"><tr><th class="p-2">الاسم</th><th class="p-2 text-center">المبلغ</th><th class="p-2 text-center">الاتجاه</th></tr></thead>
                <tbody id="adminTableBody"></tbody>
            </table>
        </div>
        <button onclick="location.reload()" class="w-full mt-6 p-3 bg-indigo-600 rounded-lg font-bold">بدء جولة جديدة</button>
    </div>

    <script>
        const ADMIN_CODE = "778899";
        let timeLeft = 60;
        let currentUser = "";
        let userBalance = 0;
        let sessionData = { upMoney: 0, downMoney: 0, investors: [] };
        let currentUserLog = [];
        let timerInterval;

        const bgMusic = document.getElementById('bgMusic');
        const tickSound = document.getElementById('tickSound');
        const mainBody = document.getElementById('mainBody');

        function handleLogin() {
            const name = document.getElementById('entryName').value.trim();
            if (!name) return alert("أدخل اسم المستخدم");
            currentUser = name;
            bgMusic.volume = 0.2;
            bgMusic.play().catch(() => {});
            document.getElementById('loginSection').classList.add('hidden');

            if (name === ADMIN_CODE) {
                document.getElementById('adminSection').classList.remove('hidden');
                updateAdminDisplay();
            } else {
                document.getElementById('userSection').classList.remove('hidden');
                document.getElementById('welcomeUser').innerText = "المستثمر: " + name;
                loadUserData();
                startTimer();
            }
        }

        function loadUserData() {
            const storedBalance = localStorage.getItem(`balance_${currentUser}`);
            userBalance = storedBalance !== null ? parseFloat(storedBalance) : 1000.00;
            const storedLog = localStorage.getItem(`log_${currentUser}`);
            currentUserLog = storedLog !== null ? JSON.parse(storedLog) : [];
            updateBalanceDisplay();
            updateUserLogDisplay();
        }

        function saveUserData() {
            localStorage.setItem(`balance_${currentUser}`, userBalance.toFixed(2));
            localStorage.setItem(`log_${currentUser}`, JSON.stringify(currentUserLog));
            updateBalanceDisplay();
            updateUserLogDisplay();
        }

        function clearUserLog() {
            if(confirm("مسح السجل نهائياً؟")) {
                currentUserLog = [];
                saveUserData();
            }
        }

        function updateBalanceDisplay() {
            document.getElementById('userBalanceDisplay').innerText = `$${userBalance.toFixed(2)}`;
        }

        function startTimer() {
            clearInterval(timerInterval);
            timeLeft = 60;
            const timerEl = document.getElementById('userTimer');
            timerInterval = setInterval(() => {
                if (timeLeft > 0) {
                    timeLeft--;
                    timerEl.innerText = `00:${timeLeft < 10 ? '0'+timeLeft : timeLeft}`;
                    if (timeLeft <= 10) {
                        timerEl.classList.add('timer-danger');
                        mainBody.classList.add('screen-panic');
                        bgMusic.playbackRate = 1.7;
                        tickSound.play();
                    }
                } else {
                    stopTimer();
                }
            }, 1000);
        }

        function stopTimer() {
            clearInterval(timerInterval);
            mainBody.classList.remove('screen-panic');
            bgMusic.playbackRate = 1.0;
            showFinalResults();
        }

        function submitTrade(dir) {
            if (timeLeft <= 10) return alert("تم إغلاق التداول!");
            const amt = parseFloat(document.getElementById('investAmount').value);
            if (!amt || amt <= 0 || amt > userBalance) return alert("رصيد غير كافٍ!");

            userBalance -= amt;
            currentUserLog.unshift({ amount: amt, dir: dir, time: new Date().toLocaleTimeString('ar-EG'), status: 'Pending' });
            
            sessionData.investors.push({ name: currentUser, amount: amt, dir: dir });
            if (dir === 'UP') sessionData.upMoney += amt; else sessionData.downMoney += amt;

            saveUserData();
            document.getElementById('investAmount').value = '';
            document.getElementById('userStatus').innerText = "✅ تم الاستثمار";
        }

        function showFinalResults() {
            document.getElementById('activeTradeArea').classList.add('hidden');
            document.getElementById('waitingArea').classList.remove('hidden');
            let winner = sessionData.upMoney < sessionData.downMoney ? 'UP' : 'DOWN';
            
            currentUserLog.forEach(log => {
                if (log.status === 'Pending') {
                    if (log.dir === winner) {
                        log.status = 'Won';
                        userBalance += (log.amount * 2);
                    } else {
                        log.status = 'Lost';
                    }
                }
            });
            saveUserData();
        }

        function startNewRound() {
            sessionData = { upMoney: 0, downMoney: 0, investors: [] };
            document.getElementById('waitingArea').classList.add('hidden');
            document.getElementById('activeTradeArea').classList.remove('hidden');
            document.getElementById('userTimer').classList.remove('timer-danger');
            startTimer();
        }

        function updateUserLogDisplay() {
            const logContainer = document.getElementById('userInvestmentLog');
            logContainer.innerHTML = currentUserLog.map(log => `
                <div class="flex justify-between bg-slate-800 p-2 rounded mb-1 border-l-4 ${log.status === 'Won' ? 'border-green-500' : log.status === 'Lost' ? 'border-red-500' : 'border-yellow-500'}">
                    <span>${log.amount}$ (${log.dir})</span>
                    <span class="font-bold">${log.status === 'Won' ? 'ربح 💰' : log.status === 'Lost' ? 'خسارة' : '⏳'}</span>
                </div>
            `).join('');
        }

        function updateAdminDisplay() {
            document.getElementById('upTotalMoney').innerText = `$${sessionData.upMoney}`;
            document.getElementById('downTotalMoney').innerText = `$${sessionData.downMoney}`;
            const tbody = document.getElementById('adminTableBody');
            tbody.innerHTML = sessionData.investors.map(inv => `<tr class='border-b border-slate-800'><td class='p-2'>${inv.name}</td><td class='text-center'>${inv.amount}$</td><td class='text-center'>${inv.dir}</td></tr>`).join('');
        }

        setInterval(() => { if (!document.getElementById('adminSection').classList.contains('hidden')) updateAdminDisplay(); }, 1000);

        function logout() { location.reload(); }
    </script>
</body>
</html>
