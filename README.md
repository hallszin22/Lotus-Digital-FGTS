// ==UserScript==
// @name         Proserv - Lotus All-in-One
// @namespace    http://tampermonkey.net/
// @version      2.0
// @description  Automação completa: Simulação de CPFs e Exportação de saldos para planilha.
// @author       @antonio & Manus
// @match        https://app.lotusmais.com.br/fgts/new
// @grant        none
// ==/UserScript==

(function() {
    'use strict';

    // --- VARIÁVEIS GLOBAIS ---
    let cpfsParaConsultar = [];
    let indexConsulta = 0;
    let isPaused = false;
    let isRunning = false;
    let isExtracting = false;
    let speedLevel = 0;
    let isMinimized = false;

    const BASE_WAIT_INPUT = 500;
    const BASE_WAIT_LOOP = 800;

    // --- FUNÇÕES DE UTILIDADE ---
    function formatTime(seconds) {
        if (seconds < 60) return `${Math.ceil(seconds)}s`;
        const mins = Math.floor(seconds / 60);
        const secs = Math.ceil(seconds % 60);
        return `${mins}m ${secs}s`;
    }

    function getMultiplier() {
        return 1 + (speedLevel * 0.1);
    }

    async function wait(ms) {
        const multiplier = getMultiplier();
        return new Promise(resolve => setTimeout(resolve, ms / (isExtracting ? 1 : multiplier)));
    }

    // --- INTERFACE (UI) ---
    function createUI() {
        const menu = document.createElement('div');
        menu.id = 'lotus-main-menu';
        menu.style.cssText = `
            position: fixed; top: 20px; right: 20px; z-index: 9999;
            background-color: #fff; border: 2px solid #eb102a; border-radius: 12px;
            padding: 0; width: 300px; boxShadow: 0 10px 30px rgba(0,0,0,0.2);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden; transition: height 0.3s ease;
        `;

        menu.innerHTML = `
            <div id="lotus-menu-header" style="background-color:#191475; color:white; padding:10px; cursor:move; text-align:center; font-weight:bold; font-size:14px; user-select:none; display:flex; justify-content:space-between; align-items:center;">
                <span style="margin-left:10px;">⠿ Proserv - Lotus 2.0</span>
                <button id="lotus-minimize-btn" style="background:none; border:none; color:white; cursor:pointer; font-size:18px; padding:0 10px; line-height:1;">−</button>
            </div>
            <div id="lotus-menu-content" style="padding:15px;">
                <!-- ABA DE SIMULAÇÃO -->
                <div id="tab-simulation">
                    <h3 style="margin:0 0 10px 0; font-size:15px; color:#6f42c1; text-align:center;">Simulação em Massa</h3>
                    <div style="margin-bottom:15px; padding:10px; background:#f3f0ff; border-radius:8px; border:1px solid #dcd3ff;">
                        <label style="font-size:11px; font-weight:bold; display:block; margin-bottom:8px; color:#553c9a; text-align:center;">Velocidade</label>
                        <div style="display:flex; align-items:center; justify-content:center; gap:12px; margin-bottom:10px;">
                            <button id="speed-down" style="width:25px; height:25px; border-radius:50%; border:none; background:#6f42c1; color:white; cursor:pointer;">-</button>
                            <div style="text-align:center;">
                                <span id="speed-display" style="font-size:14px; font-weight:bold; color:#6f42c1;">Nível 0</span>
                            </div>
                            <button id="speed-up" style="width:25px; height:25px; border-radius:50%; border:none; background:#6f42c1; color:white; cursor:pointer;">+</button>
                        </div>
                        <div style="display:flex; justify-content:space-around; text-align:center; border-top:1px solid #dcd3ff; padding-top:8px;">
                            <div><div id="stats-sec" style="font-size:12px; font-weight:bold; color:#6f42c1;">0.77</div><div style="font-size:8px; color:#666;">CPFs/S</div></div>
                            <div id="eta-container" style="display:none;">
                                <div id="stats-eta" style="font-size:12px; font-weight:bold; color:#6f42c1;">--</div><div style="font-size:8px; color:#666;">RESTANTE</div>
                            </div>
                        </div>
                    </div>
                    <textarea id="lotus-cpf-input" style="width:100%; height:80px; padding:8px; border:1px solid #ddd; border-radius:4px; font-family:monospace; font-size:11px; margin-bottom:10px; resize:none;" placeholder="Cole os CPFs aqui..."></textarea>
                    <div style="display:flex; flex-direction:column; gap:8px;">
                        <button id="lotus-start-btn" style="padding:10px; background-color:#6f42c1; color:white; border:none; border-radius:6px; font-weight:bold; cursor:pointer;">▶ Iniciar Simulação</button>
                        <button id="lotus-pause-btn" style="padding:10px; background-color:#ffc107; color:black; border:none; border-radius:6px; font-weight:bold; cursor:pointer; display:none;">Pausar</button>
                    </div>
                </div>

                <hr style="margin:15px 0; border:0; border-top:1px solid #eee;">

                <!-- ABA DE EXPORTAÇÃO -->
                <div id="tab-export">
                    <h3 style="margin:0 0 10px 0; font-size:15px; color:#28a745; text-align:center;">Exportação de Resultados</h3>
                    <button id="lotus-export-btn" style="width:100%; padding:10px; background-color:#28a745; color:white; border:none; border-radius:6px; font-weight:bold; cursor:pointer;">📊 Exportar CPFs "Com Saldo"</button>
                </div>

                <div id="automation-status-full" style="margin-top:10px; padding:8px; background-color:#f8f9fa; border-radius:4px; font-size:11px; display:none; border-left:4px solid #6f42c1; word-break:break-all;"></div>
            </div>
        `;

        document.body.appendChild(menu);

        // --- LÓGICA DA UI ---
        const minimizeBtn = document.getElementById('lotus-minimize-btn');
        const menuContent = document.getElementById('lotus-menu-content');
        minimizeBtn.onclick = () => {
            isMinimized = !isMinimized;
            menuContent.style.display = isMinimized ? 'none' : 'block';
            minimizeBtn.innerText = isMinimized ? '+' : '−';
            menu.style.width = isMinimized ? '180px' : '300px';
        };

        // Arrastar Menu
        const header = document.getElementById('lotus-menu-header');
        let isDragging = false, offsetX, offsetY;
        header.onmousedown = (e) => {
            if (e.target === minimizeBtn) return;
            isDragging = true;
            offsetX = e.clientX - menu.offsetLeft;
            offsetY = e.clientY - menu.offsetTop;
        };
        document.onmousemove = (e) => {
            if (isDragging) {
                menu.style.left = (e.clientX - offsetX) + 'px';
                menu.style.top = (e.clientY - offsetY) + 'px';
                menu.style.right = 'auto';
            }
        };
        document.onmouseup = () => isDragging = false;

        // Velocidade
        const speedDisplay = document.getElementById('speed-display');
        const statsSec = document.getElementById('stats-sec');
        document.getElementById('speed-up').onclick = () => { if(speedLevel < 100) { speedLevel++; updateSpeedUI(); } };
        document.getElementById('speed-down').onclick = () => { if(speedLevel > -9) { speedLevel--; updateSpeedUI(); } };

        function updateSpeedUI() {
            speedDisplay.innerText = `Nível ${speedLevel}`;
            const totalTimePerCpfMs = (BASE_WAIT_INPUT + BASE_WAIT_LOOP) / getMultiplier();
            statsSec.innerText = (1000 / totalTimePerCpfMs).toFixed(2);
        }

        // Botões de Ação
        document.getElementById('lotus-start-btn').onclick = startSimulation;
        document.getElementById('lotus-pause-btn').onclick = togglePause;
        document.getElementById('lotus-export-btn').onclick = startExtraction;
    }

    function updateStatus(message) {
        const statusDiv = document.getElementById('automation-status-full');
        if (statusDiv) {
            statusDiv.innerHTML = message;
            statusDiv.style.display = 'block';
        }
    }

    // --- LÓGICA DE SIMULAÇÃO ---
    async function startSimulation() {
        if (isRunning) return;
        const input = document.getElementById('lotus-cpf-input');
        const text = input.value.trim();
        if (!text) { alert('Cole os CPFs primeiro.'); return; }

        cpfsParaConsultar = text.split('\n').map(c => c.trim()).filter(c => c !== "");
        indexConsulta = 0;
        isRunning = true;
        isPaused = false;

        input.disabled = true;
        document.getElementById('lotus-start-btn').style.display = 'none';
        document.getElementById('lotus-pause-btn').style.display = 'block';
        document.getElementById('eta-container').style.display = 'block';

        updateStatus('Iniciando simulação...');
        processNextCpf();
    }

    function togglePause() {
        const btn = document.getElementById('lotus-pause-btn');
        if (isPaused) {
            isPaused = false;
            btn.innerText = 'Pausar';
            btn.style.backgroundColor = '#ffc107';
            updateStatus('▶️ Retomando...');
            processNextCpf();
        } else {
            isPaused = true;
            btn.innerText = 'Continuar';
            btn.style.backgroundColor = '#28a745';
            btn.style.color = 'white';
            updateStatus('⏸️ Pausado.');
        }
    }

    async function processNextCpf() {
        if (isPaused || !isRunning) return;

        if (indexConsulta >= cpfsParaConsultar.length) {
            updateStatus('✅ Simulação concluída!');
            resetSimulationUI();
            return;
        }

        const inputField = document.querySelector('input[placeholder="000.000.000-00"]');
        if (!inputField) {
            alert('Campo de CPF não encontrado!');
            resetSimulationUI();
            return;
        }

        const cpf = cpfsParaConsultar[indexConsulta];
        updateStatus(`Simulando: <b>${cpf}</b> (${indexConsulta + 1}/${cpfsParaConsultar.length})`);

        inputField.value = '';
        inputField.dispatchEvent(new Event('input', { bubbles: true }));
        inputField.value = cpf;
        inputField.dispatchEvent(new Event('input', { bubbles: true }));
        inputField.dispatchEvent(new Event('change', { bubbles: true }));

        await wait(BASE_WAIT_INPUT);
        inputField.dispatchEvent(new KeyboardEvent('keydown', { key: 'Enter', code: 'Enter', keyCode: 13, which: 13, bubbles: true }));

        indexConsulta++;

        // Atualiza ETA
        const totalTimePerCpfMs = (BASE_WAIT_INPUT + BASE_WAIT_LOOP) / getMultiplier();
        const restantes = cpfsParaConsultar.length - indexConsulta;
        document.getElementById('stats-eta').innerText = formatTime((restantes * totalTimePerCpfMs) / 1000);

        setTimeout(() => processNextCpf(), BASE_WAIT_LOOP / getMultiplier());
    }

    function resetSimulationUI() {
        isRunning = false;
        document.getElementById('lotus-start-btn').style.display = 'block';
        document.getElementById('lotus-pause-btn').style.display = 'none';
        document.getElementById('lotus-cpf-input').disabled = false;
        document.getElementById('eta-container').style.display = 'none';
    }

    // --- LÓGICA DE EXPORTAÇÃO ---
    async function startExtraction() {
        if (isExtracting) return;
        isExtracting = true;
        const cpfsColetados = new Set();
        const btn = document.getElementById('lotus-export-btn');
        const originalText = btn.innerText;
        btn.style.backgroundColor = '#6c757d';

        // 1. Filtro "Com saldo"
        const filters = Array.from(document.querySelectorAll('div, span, button')).filter(el => el.innerText.trim() === 'Com saldo');
        if (filters.length > 0) {
            filters[0].click();
            updateStatus('⏳ Aplicando filtro "Com saldo"...');
            await wait(2500);
        } else {
            alert('Botão "Com saldo" não encontrado!');
            isExtracting = false;
            btn.style.backgroundColor = '#28a745';
            return;
        }

        // 2. Coleta
        let hasNext = true, currentPage = 1;
        while (hasNext) {
            btn.innerText = `🔍 Pág. ${currentPage}...`;
            const rows = document.querySelectorAll('table tbody tr');
            rows.forEach(row => {
                const cpfSpan = row.querySelector('td:first-child span');
                if (cpfSpan) {
                    const cpf = cpfSpan.innerText.trim();
                    if (cpf) cpfsColetados.add(cpf);
                }
            });

            const nextBtn = document.querySelector('[data-testid="next-page-button"]');
            if (nextBtn && !nextBtn.disabled && !nextBtn.classList.contains('tw:opacity-50')) {
                const oldFirst = document.querySelector('table tbody tr td:first-child span')?.innerText;
                nextBtn.click();
                currentPage++;

                let retries = 0, changed = false;
                while (retries < 15) {
                    await wait(1200);
                    if (document.querySelector('table tbody tr td:first-child span')?.innerText !== oldFirst) {
                        changed = true; break;
                    }
                    retries++;
                }
                if (!changed) hasNext = false;
            } else { hasNext = false; }
        }

        // 3. Download
        if (cpfsColetados.size > 0) {
            const csv = "data:text/csv;charset=utf-8,CPF\n" + Array.from(cpfsColetados).join("\n");
            const link = document.createElement("a");
            link.setAttribute("href", encodeURI(csv));
            link.setAttribute("download", `lotus_saldo_${new Date().toISOString().slice(0,10)}.csv`);
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
            updateStatus(`✅ Sucesso! ${cpfsColetados.size} CPFs exportados.`);
        } else {
            alert('Nenhum CPF com saldo encontrado.');
        }

        isExtracting = false;
        btn.innerText = originalText;
        btn.style.backgroundColor = '#28a745';
    }

    // Início
    window.addEventListener('load', createUI);
})();
