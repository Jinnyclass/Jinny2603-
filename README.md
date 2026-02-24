<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>지니영어교습소 2026년 3월 학사 일정</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/3.9.1/chart.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@300;400;500;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Noto Sans KR', sans-serif; }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            height: 250px;
            max-height: 300px;
        }
        .calendar-grid {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            gap: 0.5rem;
        }
        .day-cell {
            aspect-ratio: 1;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            border-radius: 0.5rem;
            font-size: 0.875rem;
            transition: all 0.3s ease;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800">

    <header class="bg-white shadow-sm sticky top-0 z-50">
        <div class="max-w-4xl mx-auto px-4 py-4 flex justify-between items-center">
            <div>
                <h1 class="text-xl md:text-2xl font-bold text-blue-900">지니영어교습소</h1>
                <p class="text-xs text-slate-500">2026년 3월 학사 일정 안내</p>
            </div>
            <div class="text-right hidden md:block">
                <p class="text-sm font-medium text-blue-600">"성실이 실력이 되는 배움터"</p>
            </div>
        </div>
    </header>

    <div class="bg-red-50 border-b border-red-100">
        <div class="max-w-4xl mx-auto px-4 py-3 flex items-start gap-3">
            <span class="text-2xl">📢</span>
            <div>
                <p class="font-bold text-red-700 text-sm md:text-base">공휴일 휴강 안내</p>
                <p class="text-xs md:text-sm text-red-600">3월 2일(월) 대체 공휴일은 휴강입니다. 일정 확인 부탁드립니다.</p>
            </div>
        </div>
    </div>

    <main class="max-w-4xl mx-auto px-4 py-8 space-y-12">

        <section class="text-center space-y-2">
            <h2 class="text-2xl md:text-3xl font-bold text-slate-800">3월 수업 스케줄 확인하기</h2>
            <p class="text-slate-600 max-w-2xl mx-auto">
                학생의 수업 요일을 선택하시면, <span class="text-blue-600 font-bold">3월 등원 일정</span>과 <span class="text-blue-600 font-bold">주차별 수업 횟수</span>를 한눈에 확인하실 수 있습니다.
            </p>
        </section>

        <section class="bg-white rounded-2xl shadow-lg border border-slate-100 overflow-hidden">
            <div class="p-4 bg-slate-50 border-b border-slate-200">
                <p class="text-sm font-semibold text-slate-500 mb-3 uppercase tracking-wider">클래스 선택 (Select Class)</p>
                <div class="flex flex-wrap gap-2" id="classSelector">
                </div>
            </div>

            <div class="p-6 grid grid-cols-1 md:grid-cols-2 gap-8">
                <div class="space-y-4">
                    <div class="flex justify-between items-end">
                        <h3 class="text-lg font-bold text-slate-800">📅 3월 캘린더</h3>
                        <span id="totalClassesBadge" class="px-2 py-1 bg-blue-100 text-blue-700 text-xs font-bold rounded-full">총 12회 수업</span>
                    </div>
                    
                    <div class="grid grid-cols-7 gap-1 text-center text-xs font-bold text-slate-400 mb-2">
                        <span class="text-red-400">일</span>
                        <span>월</span>
                        <span>화</span>
                        <span>수</span>
                        <span>목</span>
                        <span>금</span>
                        <span class="text-blue-400">토</span>
                    </div>
                    <div id="calendarGrid" class="calendar-grid">
                    </div>
                    <div class="flex gap-4 text-xs justify-center mt-2">
                        <div class="flex items-center gap-1"><div class="w-3 h-3 bg-blue-500 rounded-full"></div><span>수업일</span></div>
                        <div class="flex items-center gap-1"><div class="w-3 h-3 bg-red-200 rounded-full"></div><span>휴강(공휴일)</span></div>
                    </div>
                </div>

                <div class="flex flex-col justify-between">
                    <div class="space-y-2 mb-4">
                        <h3 class="text-lg font-bold text-slate-800">📊 주간 수업 분포</h3>
                        <p class="text-sm text-slate-500">대체 공휴일이 포함된 1주차 일정을 확인하세요.</p>
                    </div>
                    
                    <div class="chart-container bg-slate-50 rounded-xl p-2 border border-slate-100">
                        <canvas id="weeklyChart"></canvas>
                    </div>

                    <div id="scheduleSummary" class="mt-4 p-3 bg-blue-50 rounded-lg text-sm text-blue-800 border-l-4 border-blue-500">
                    </div>
                </div>
            </div>
        </section>

        <section class="space-y-6">
    <div class="border-l-4 border-orange-400 pl-4">
        <h2 class="text-xl md:text-2xl font-bold text-slate-800">🚀 3월 새 학기 안내</h2>
        <div class="text-slate-600 mt-2 space-y-1">
            <p>• 2월 단어 SOS 결과는 <span class="text-blue-600 font-bold">3월 초에 발표</span>합니다.</p>
            <p>• 개별 단어 test는 <span class="text-orange-600 font-bold">단어 SOS 프로그램을 끝낸 후 시작</span>합니다.</p>
            <p>• 3, 4월 숙제 성취율을 기준으로 <span class="text-purple-600 font-bold">5월 성실상을 시상</span>합니다.</p>
        </div>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        </div>
</section>

        <section class="space-y-4">
            <h2 class="text-xl font-bold text-slate-800 flex items-center gap-2">
                <span>📢</span> 학사 운영 안내
            </h2>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                <div class="bg-white p-5 rounded-lg border border-slate-100 shadow-sm">
                    <h4 class="font-bold text-blue-900 mb-2 flex items-center gap-2">
                        <span class="text-lg">📊</span> 월간 평가서
                    </h4>
                    <p class="text-sm text-slate-600">매달 <span class="font-bold text-blue-600">2번째 수업 시간</span>에 학습 성취도가 담긴 개별 평가서를 발송합니다.</p>
                </div>
                <div class="bg-white p-5 rounded-lg border border-slate-100 shadow-sm">
                    <h4 class="font-bold text-blue-900 mb-2 flex items-center gap-2">
                        <span class="text-lg">🏫</span> 새 학기 시간표
                    </h4>
                    <p class="text-sm text-slate-600">3월부터 학교 시간표에 맞춘 <span class="font-bold text-blue-600">정규 시간표</span>로 운영됩니다. 시간표 변동이 있을 경우 말씀 부탁드립니다.</p>
                </div>
                <div class="bg-white p-5 rounded-lg border border-slate-100 shadow-sm">
                    <h4 class="font-bold text-blue-900 mb-2 flex items-center gap-2">
                        <span class="text-lg">💳</span> 수강료 납부
                    </h4>
                    <p class="text-sm text-slate-600">
                        <strong>기간:</strong> 2월 24일 ~ 3월 3일<br>
                        <strong>방법:</strong> 입금 , 카카오톡 카드 결제
                    </p>
                </div>
            </div>
  <!-- Policy Accordion (Simplified as Box) -->
            <div class="bg-slate-100 rounded-lg p-5 text-sm text-slate-700">
                <h4 class="font-bold mb-2">⚖️ 보강 및 환불 규정</h4>
                <ul class="list-disc list-inside space-y-1 ml-1">
                    <li><span class="font-semibold text-green-700">보강 가능:</span> 입원, 전염성 질환, 학교 공식 행사 </li>
                    <li><span class="font-semibold text-red-700">보강 불가:</span> 개인 사유(여행, 단순 결석)는 보강 및 이월 불가</li>
                </ul>
            </div>
        </section>
        
        <footer class="border-t border-slate-200 pt-8 pb-12 text-center">
            <h2 class="text-xl font-bold text-blue-900 mb-2">지니영어교습소</h2>
            <p class="text-slate-500 text-sm mb-4">상담 문의: 010-6834-1023</p>
            <button class="bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-8 rounded-full shadow-md transition-colors transform hover:-translate-y-0.5">
                문의하기
            </button>
        </footer>

    </main>

    <script>
        const classTypes = [
            { id: 'mwf', name: '월·수·금', days: [1, 3, 5], total: 12, dates: [4,6, 9,11,13, 16,18,20, 23,25,27, 30] },
            { id: 'mtt', name: '월·화·목', days: [1, 2, 4], total: 12, dates: [3,5, 9,10,12, 16,17,19, 23,24,26, 30,31] },
            { id: 'twt', name: '화·수·목', days: [2, 3, 4], total: 13, dates: [3,4,5, 10,11,12, 17,18,19, 24,25,26, 31] },
            { id: 'ttf', name: '화·목·금', days: [2, 4, 5], total: 12, dates: [3,5,6, 10,12,13, 17,19,20, 24,26,27, 31] }
        ];

        const holidays = [1, 2];
        const firstDayOffset = 0; 
        const daysInMonth = 31;

        let selectedClassId = 'mwf';
        let chartInstance = null;

        const classSelector = document.getElementById('classSelector');
        const calendarGrid = document.getElementById('calendarGrid');
        const totalClassesBadge = document.getElementById('totalClassesBadge');
        const scheduleSummary = document.getElementById('scheduleSummary');
        const ctx = document.getElementById('weeklyChart').getContext('2d');

        function init() {
            renderClassSelector();
            updateDashboard();
        }

        function renderClassSelector() {
            classSelector.innerHTML = '';
            classTypes.forEach(type => {
                const btn = document.createElement('button');
                btn.className = `px-4 py-2 rounded-lg text-sm font-bold transition-all border ${
                    selectedClassId === type.id 
                    ? 'bg-blue-600 text-white border-blue-600 shadow-md transform -translate-y-0.5' 
                    : 'bg-white text-slate-600 border-slate-200 hover:bg-slate-50'
                }`;
                btn.innerText = type.name;
                btn.onclick = () => {
                    selectedClassId = type.id;
                    renderClassSelector();
                    updateDashboard();
                };
                classSelector.appendChild(btn);
            });
        }

        function updateDashboard() {
            const currentClass = classTypes.find(c => c.id === selectedClassId);
            totalClassesBadge.innerText = `총 ${currentClass.dates.length}회 수업`;
            scheduleSummary.innerHTML = `
                <p><strong>${currentClass.name} 반</strong>은 3월 한 달간 총 <strong>${currentClass.dates.length}회</strong> 수업합니다.</p>
                <p class="mt-1 text-xs text-blue-600 opacity-80">※ 3월 2일(월) 대체 공휴일은 모든 클래스 휴강입니다.</p>
            `;
            renderCalendar(currentClass);
            renderChart(currentClass);
        }

        function renderCalendar(currentClass) {
            calendarGrid.innerHTML = '';
            for(let i=0; i<firstDayOffset; i++) {
                const empty = document.createElement('div');
                calendarGrid.appendChild(empty);
            }
            for(let day=1; day<=daysInMonth; day++) {
                const cell = document.createElement('div');
                cell.className = 'day-cell border border-slate-100 bg-white relative';
                
                const dateNum = document.createElement('span');
                dateNum.innerText = day;
                dateNum.className = 'relative z-10 font-medium text-slate-700';
                
                const isHoliday = holidays.includes(day);
                const isClassDay = currentClass.dates.includes(day);
                
                if (isHoliday) {
                    cell.classList.add('bg-red-50', 'border-red-100');
                    dateNum.classList.add('text-red-400');
                    const label = document.createElement('span');
                    label.innerText = day === 1 ? "삼일절" : "휴강";
                    label.className = "text-[10px] text-red-500 font-bold mt-1 relative z-10";
                    cell.appendChild(label);
                } else if (isClassDay) {
                    cell.classList.add('bg-blue-500', 'border-blue-600', 'shadow-sm');
                    dateNum.classList.remove('text-slate-700');
                    dateNum.classList.add('text-black', 'font-bold');
                }
                cell.appendChild(dateNum);
                calendarGrid.appendChild(cell);
            }
        }

        function renderChart(currentClass) {
            let weekCounts = [0, 0, 0, 0, 0];
            currentClass.dates.forEach(date => {
                if (date <= 7) weekCounts[0]++;
                else if (date <= 14) weekCounts[1]++;
                else if (date <= 21) weekCounts[2]++;
                else if (date <= 28) weekCounts[3]++;
                else weekCounts[4]++;
            });

            const data = {
                labels: ['1주차', '2주차', '3주차', '4주차', '5주차'],
                datasets: [{
                    label: '수업 횟수',
                    data: weekCounts,
                    backgroundColor: [
                        'rgba(249, 115, 22, 0.8)',
                        'rgba(59, 130, 246, 0.7)',
                        'rgba(59, 130, 246, 0.7)',
                        'rgba(59, 130, 246, 0.7)',
                        'rgba(59, 130, 246, 0.7)'
                    ],
                    borderColor: 'rgb(59, 130, 246)',
                    borderWidth: 1,
                    borderRadius: 4
                }]
            };

            const config = {
                type: 'bar',
                data: data,
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: { legend: { display: false } },
                    scales: {
                        y: { beginAtZero: true, max: 4, ticks: { stepSize: 1 } },
                        x: { grid: { display: false } }
                    }
                }
            };

            if (chartInstance) chartInstance.destroy();
            chartInstance = new Chart(ctx, config);
        }

        init();
    </script>
</body>
</html>
