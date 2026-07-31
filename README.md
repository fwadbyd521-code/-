
// ==UserScript==
// @name         PocketOption AI Manual Trader — Pro Edition v3.3 (شفافة + سعر ذكي)
// @namespace    https://tampermonkey.net/
// @version      3.3.1
// @description  لوحة شفافة فوق الشارت + سعر دقيق جداً + مؤشرات + مسح بصري + إدارة مخاطر
// @match        https://*.pocketoption.com/*
// @match        https://*.po.trade/*
// @match        https://*.pocket-option.com/*
// @grant        none
// @run-at       document-start
// ==/UserScript==

(function () {
    'use strict';

    const SCRIPT_KEY = 'aip_pro_v3_settings';
    const DEFAULTS = {
        TICK_MS: 500, TICKS_PER_CANDLE: 120, MAX_CANDLES: 300, MIN_CANDLES_TO_ANALYZE: 5,
        RSI_PERIOD: 14, EMA_FAST: 9, EMA_SLOW: 21, MACD_FAST: 12, MACD_SLOW: 26, MACD_SIGNAL: 9,
        BB_PERIOD: 20, BB_STD: 2, STOCH_K: 14, ATR_PERIOD: 14, ADX_PERIOD: 14,
        WILLIAMS_R_PERIOD: 14, SUPERTREND_PERIOD: 10, SUPERTREND_MULT: 3,
        SIGNAL_SECONDS: 60, MIN_CONFLUENCE: 5, SHOW_NOTIFICATIONS: false, PLAY_SOUND: true,
        AUTO_RESET_ON_ASSET_CHANGE: true, RISK_PER_TRADE_PCT: 2, ACCOUNT_BALANCE: 1000,
        MIN_ATR_FILTER: true, ADX_FILTER: true, MIN_ADX_FOR_TREND: 20, PANEL_MINIMIZED: false,
        ENABLE_VISUAL_SCAN: true, VISUAL_SCAN_THRESHOLD: 0.7, VISUAL_SCAN_MODE: 'pattern',
        ENABLE_PATTERN_DETECTION: true, ENABLE_COLOR_ANALYSIS: true, ENABLE_VOLUME_INDICATORS: true,
        // New enhanced visual scanning features
        ENABLE_REAL_TIME_VISUAL: true,
        VISUAL_SCAN_SENSITIVITY: 0.8,
        ENABLE_PATTERN_COMBINATION: true,
        PATTERN_WEIGHTS: { "دوجي": 0.5, "مطرقة": 1.0, "نجمة ساقطة": 1.0, "ابتلاع صاعد": 1.5, "ابتلاع هابط": 1.5, "نجمة صباح": 2.0, "نجمة مساء": 2.0, "قوي صاعد": 1.2, "قوي هابط": 1.2, "صاعد": 0.8, "هابط": 0.8 },
        ENABLE_ADVANCED_ANALYSIS: true,
        ANALYSIS_DEPTH: 10,
        ENABLE_MOTION_DETECTION: true,
        MOTION_THRESHOLD: 0.02
    };

    let CFG = loadSettings();
    window._aipDebug = window._aipDebug || false;
    window._aipPrice = window._aipPrice || null;
    window._aipPricesBySymbol = window._aipPricesBySymbol || {};
    window._aipPriceTs = window._aipPriceTs || 0;
    window._aipPriceSource = window._aipPriceSource || '--';

    let candles = [], tickBuf = [], tickCount = 0;
    let scanTimer = null, domPollTimer = null, isRunning = false;
    let lastSignal = { dir: 'WAIT', score: 0, confidence: 0, reasons: [], ts: 0 };
    let tradeLog = [];
    const MAX_TRADELOG = 1000;
    let lastAssetName = '--', assetObserver = null;
    let signalCountdown = 0, countdownTimer = null, lastSignalDir = '';
    let priceHistory = [];
    const MAX_PRICE_HISTORY = 20;
    let assetChangeDebounce = null, isPanelMinimized = CFG.PANEL_MINIMIZED;
    let visualScanCanvas = null, visualScanCtx = null;
    let lastVisualAnalysis = null;
    let motionHistory = [];
    const MAX_MOTION_HISTORY = 50;

    // ===================================================================
    // 1. دوال مساعدة أساسية
    // ===================================================================
    function logd() { if (window._aipDebug) console.debug.apply(console, ['[AIP-Pro]'].concat(Array.prototype.slice.call(arguments))); }
    function logi() { console.info.apply(console, ['[AIP-Pro]'].concat(Array.prototype.slice.call(arguments))); }
    function isValidPrice(v) { return typeof v === 'number' && isFinite(v) && v > 0.00001 && v < 100000; }

    function normalizeDigits(s) {
        if (!s) return s;
        const map = {'\u06f0':'0','\u06f1':'1','\u06f2':'2','\u06f3':'3','\u06f4':'4','\u06f5':'5','\u06f6':'6','\u06f7':'7','\u06f8':'8','\u06f9':'9','\u0660':'0','\u0661':'1','\u0662':'2','\u0663':'3','\u0664':'4','\u0665':'5','\u0666':'6','\u0667':'7','\u0668':'8','\u0669':'9'};
        return String(s).replace(/[\u06F0-\u06F9\u0660-\u0669]/g, function(c) { return map[c] || c; }).replace(/\u00A0/g, ' ');
    }

    function parseNumFromText(txt) {
        if (!txt) return null;
        txt = normalizeDigits(txt).replace(/[\u200B-\u200D\uFEFF]/g, '').trim();
        var hasDot = txt.indexOf('.') >= 0, hasComma = txt.indexOf(',') >= 0;
        if (!hasDot && hasComma) {
            var cc = (txt.match(/,/g) || []).length;
            if (cc === 1 && /,\d{1,6}$/.test(txt)) txt = txt.replace(',', '.'); else txt = txt.replace(/,/g, '');
        } else txt = txt.replace(/,/g, '');
        var m = txt.match(/-?\d+(\.\d{1,6})?/);
        if (!m) return null;
        var v = parseFloat(m[0]);
        return isValidPrice(v) ? v : null;
    }

    function downloadCsv(filename, rows) {
        var csv = rows.map(function(r) {
            return r.map(function(cell) {
                if (cell == null) return '';
                var s = String(cell).replace(/"/g, '""');
                return '"' + s + '"';
            }).join(',');
        }).join('\n');
        var blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
        var url = URL.createObjectURL(blob);
        var a = document.createElement('a'); a.href = url; a.download = filename;
        document.body.appendChild(a); a.click(); a.remove(); URL.revokeObjectURL(url);
    }

    function notify(title, body) {
        if (!CFG.SHOW_NOTIFICATIONS) return;
        try {
            if (Notification.permission === 'granted') new Notification(title, { body: body });
            else if (Notification.permission !== 'denied') Notification.requestPermission().then(function(p) { if (p === 'granted') new Notification(title, { body: body }); });
        } catch (e) {}
    }

    function playSignalSound(type) {
        if (!CFG.PLAY_SOUND) return;
        try {
            var AudioCtx = window.AudioContext || window.webkitAudioContext;
            if (!AudioCtx) return;
            var ctx = new AudioCtx();
            var osc = ctx.createOscillator();
            var gain = ctx.createGain();
            osc.connect(gain); gain.connect(ctx.destination);
            if (type === 'CALL') { osc.frequency.setValueAtTime(523, ctx.currentTime); osc.frequency.setValueAtTime(659, ctx.currentTime + 0.1); }
            else if (type === 'PUT') { osc.frequency.setValueAtTime(659, ctx.currentTime); osc.frequency.setValueAtTime(523, ctx.currentTime + 0.1); }
            else { osc.frequency.setValueAtTime(440, ctx.currentTime); }
            gain.gain.setValueAtTime(0.15, ctx.currentTime);
            gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.3);
            osc.start(ctx.currentTime); osc.stop(ctx.currentTime + 0.3);
        } catch (e) {}
    }

    function loadSettings() {
        try {
            var raw = localStorage.getItem(SCRIPT_KEY);
            if (!raw) return Object.assign({}, DEFAULTS);
            var parsed = JSON.parse(raw);
            return Object.assign({}, DEFAULTS, parsed);
        } catch (e) { return Object.assign({}, DEFAULTS); }
    }

    function saveSettings(obj) {
        try { localStorage.setItem(SCRIPT_KEY, JSON.stringify(obj)); }
        catch (e) { console.error('[AIP-Pro] فشل حفظ الإعدادات', e); }
    }

    // ===================================================================
    // 2. WebSocket Hijack (لجلب السعر من الاتصال المباشر)
    // ===================================================================
    (function hijackWS() {
        try {
            var NativeWS = window.WebSocket;
            if (!NativeWS) return;
            window.WebSocket = function(url, protocols) {
                var ws = new NativeWS(url, protocols);
                ws.addEventListener('message', function(evt) { try { handleWsMessage(evt); } catch (e) {} });
                return ws;
            };
            ['CONNECTING', 'OPEN', 'CLOSING', 'CLOSED'].forEach(function(prop) { window.WebSocket[prop] = NativeWS[prop]; });
            window.WebSocket.prototype = NativeWS.prototype;
            logd('تم اختراق WebSocket');
        } catch (e) { logd('فشل اختراق WebSocket', e); }
    })();

    function handleWsMessage(evt) {
        try {
            if (evt.data instanceof ArrayBuffer) { parseBinary(evt.data); return; }
            if (evt.data instanceof Blob) { evt.data.arrayBuffer().then(parseBinary).catch(function(){}); return; }
            if (typeof evt.data !== 'string') return;
            var s = evt.data;
            var jStart = Math.min.apply(Math, ['{', '['].map(function(ch) { var i = s.indexOf(ch); return i < 0 ? 1e9 : i; }));
            if (jStart < 1e9) s = s.slice(jStart);
            var obj = null;
            try { obj = JSON.parse(s); } catch (e) { obj = null; }
            if (obj) {
                var price = findPriceInObject(obj);
                var sym = findSymbolInObject(obj);
                if (sym && price) {
                    var symStr = String(sym);
                    window._aipPricesBySymbol[symStr] = { price: +price, ts: Date.now() };
                    window._aipPrice = +price; window._aipPriceTs = Date.now(); window._aipPriceSource = 'WS:' + symStr;
                } else if (price) {
                    window._aipPrice = +price; window._aipPriceTs = Date.now(); window._aipPriceSource = 'WS';
                }
                return;
            }
            var maybe = parseNumFromText(evt.data);
            if (maybe) { window._aipPrice = maybe; window._aipPriceTs = Date.now(); window._aipPriceSource = 'WS-raw'; }
        } catch (e) { logd('خطأ في معالجة WebSocket', e); }
    }

    function parseBinary(buffer) {
        try {
            var dv = new DataView(buffer);
            var L = buffer.byteLength;
            var bestPrice = null, bestScore = 0;
            for (var i = 0; i <= L - 8; i++) {
                var v = dv.getFloat64(i, true);
                if (isValidPrice(v)) { var score = priceConfidenceScore(v); if (score > bestScore) { bestScore = score; bestPrice = v; } }
            }
            for (var i = 0; i <= L - 4; i++) {
                var v = dv.getFloat32(i, true);
                if (isValidPrice(v)) { var score = priceConfidenceScore(v); if (score > bestScore) { bestScore = score; bestPrice = v; } }
            }
            if (bestPrice) { window._aipPrice = bestPrice; window._aipPriceTs = Date.now(); window._aipPriceSource = 'WS-bin'; }
        } catch (e) { logd('خطأ في تحليل البيانات الثنائية', e); }
    }

    function priceConfidenceScore(v) {
        if (v > 0.1 && v < 10) return 3;
        if (v > 10 && v < 1000) return 2;
        if (v > 1000 && v < 10000) return 1;
        return 0.5;
    }

    function findPriceInObject(obj, depth) {
        depth = depth || 0;
        if (depth > 6 || obj == null) return null;
        if (typeof obj === 'number' && isValidPrice(obj)) return obj;
        if (typeof obj === 'string') return parseNumFromText(obj);
        if (Array.isArray(obj)) { for (var i = 0; i < obj.length; i++) { var r = findPriceInObject(obj[i], depth + 1); if (r) return r; } return null; }
        if (typeof obj === 'object') {
            var keys = ['price', 'close', 'bid', 'ask', 'rate', 'last', 'c', 'value', 'quote', 'current', 'p', 'open', 'high', 'low'];
            for (var k = 0; k < keys.length; k++) {
                if (obj[keys[k]] !== undefined) {
                    var n = Number(obj[keys[k]]);
                    if (isValidPrice(n)) return n;
                    var m = parseNumFromText(obj[keys[k]]);
                    if (m) return m;
                }
            }
            var vals = Object.values(obj);
            for (var i = 0; i < vals.length; i++) { var r = findPriceInObject(vals[i], depth + 1); if (r) return r; }
        }
        return null;
    }

    function findSymbolInObject(obj, depth) {
        depth = depth || 0;
        if (depth > 6 || obj == null) return null;
        if (typeof obj === 'string') {
            var t = obj.toUpperCase().trim();
            if (t.length >= 5 && (t.indexOf('/') >= 0 || /[A-Z]{6,}/.test(t) || /USD|EUR|RUB|GBP|JPY|AUD|CAD|CHF|NZD|CNY/.test(t))) return t;
            return null;
        }
        if (Array.isArray(obj)) { for (var i = 0; i < obj.length; i++) { var r = findSymbolInObject(obj[i], depth + 1); if (r) return r; } return null; }
        if (typeof obj === 'object') {
            var keys = ['symbol', 'asset', 'pair', 'instrument', 'name', 'from', 'to', 'currency', 'code', 's', 'asset_id', 'ticker'];
            for (var k = 0; k < keys.length; k++) {
                var v = obj[keys[k]];
                if (typeof v === 'string') { var r = findSymbolInObject(v, depth + 1); if (r) return r; }
            }
            var vals = Object.values(obj);
            for (var i = 0; i < vals.length; i++) { var r = findSymbolInObject(vals[i], depth + 1); if (r) return r; }
        }
        return null;
    }

    // ===================================================================
    // 3. استخراج اسم الزوج والنطاق السعري (المُحسَّن)
    // ===================================================================
    function findAssetNameFallback() {
        // 1. البحث المباشر في النص عن صيغة XXX/XXX
        var bodyText = document.body.innerText || '';
        var match = bodyText.match(/([A-Z]{3,6})\s*\/\s*([A-Z]{3,6})/);
        if (match) {
            return match[0].replace(/\s/g, '');
        }
        // 2. البحث في العناوين والعناصر المحددة
        var selectors = ['.current-symbol', '.asset-name', '.pair-name', '.instrument-name', '.symbol', 'h1', 'h2', '.title', '[class*="asset"]', '[class*="symbol"]'];
        for (var s = 0; s < selectors.length; s++) {
            try {
                var els = document.querySelectorAll(selectors[s]);
                for (var e = 0; e < els.length; e++) {
                    var txt = els[e].textContent.trim();
                    if (txt.length >= 5 && txt.indexOf('/') >= 0) {
                        var clean = txt.replace(/\s/g, '');
                        if (/^[A-Z]{3,6}\/[A-Z]{3,6}$/.test(clean)) {
                            return clean;
                        }
                    }
                }
            } catch (err) {}
        }
        // 3. من WebSocket
        var symKeys = Object.keys(window._aipPricesBySymbol || {});
        for (var k = 0; k < symKeys.length; k++) {
            var key = symKeys[k].toUpperCase();
            if (key.indexOf('/') >= 0 && key.length >= 5) {
                return key;
            }
        }
        return '--';
    }

    function detectExpectedPriceRange() {
        var asset = findAssetNameFallback();
        if (!asset || asset === '--') return null;
        var upperAsset = asset.toUpperCase().replace('/', '');
        var ranges = {
            'EURUSD': { min: 0.80, max: 1.60 },
            'GBPUSD': { min: 0.80, max: 1.70 },
            'USDJPY': { min: 80, max: 170 },
            'EURJPY': { min: 80, max: 180 },
            'AUDUSD': { min: 0.50, max: 1.10 },
            'USDCAD': { min: 0.80, max: 1.60 },
            'USDCHF': { min: 0.70, max: 1.30 },
            'CADCHF': { min: 0.40, max: 0.80 },
            'BTCUSD': { min: 1000, max: 150000 },
            'ETHUSD': { min: 100, max: 20000 },
            'XAUUSD': { min: 1000, max: 5000 },
            'OIL': { min: 20, max: 200 },
            'US30': { min: 10000, max: 50000 },
            'NAS100': { min: 5000, max: 30000 },
            'DE40': { min: 5000, max: 30000 }
        };
        for (var key in ranges) {
            if (upperAsset.indexOf(key) >= 0 || key.indexOf(upperAsset) >= 0) {
                return ranges[key];
            }
        }
        return { min: 0.0001, max: 10000 };
    }

    // ===================================================================
    // 4. جلب السعر الذكي (المُحسَّن) - يركز على الأرقام المرئية
    // ===================================================================
    function getBestPrice() {
        var MAX_REASONABLE_PRICE = 10000;
        var MIN_REASONABLE_PRICE = 0.000001;
        var expectedRange = detectExpectedPriceRange();

        // --- الخطوة 1: مسح النص الكامل للصفحة عن أرقام عشرية (0.XXXXX أو XX.XXXX) ---
        var allText = document.body.innerText || '';
        var priceMatches = allText.match(/\b(0\.[0-9]{5,6}|[1-9][0-9]*\.[0-9]{4,6})\b/g);
        if (priceMatches) {
            var bestCandidate = null;
            var bestConfidence = 0;
            for (var i = 0; i < priceMatches.length; i++) {
                var num = parseFloat(priceMatches[i]);
                if (!isValidPrice(num)) continue;
                if (expectedRange && (num < expectedRange.min || num > expectedRange.max)) continue;
                if (window._aipPrice && isValidPrice(window._aipPrice)) {
                    var change = Math.abs(num - window._aipPrice) / window._aipPrice;
                    if (change > 0.30) continue;
                }
                var confidence = 10;
                if (window._aipPrice && isValidPrice(window._aipPrice)) {
                    var diff = Math.abs(num - window._aipPrice);
                    if (diff < 0.0001) confidence = 20;
                }
                if (confidence > bestConfidence) {
                    bestConfidence = confidence;
                    bestCandidate = num;
                }
            }
            if (bestCandidate !== null) {
                window._aipPriceSource = 'TEXT-SCAN';
                return bestCandidate;
            }
        }

        // --- الخطوة 2: البحث في عناصر DOM عالية الأولوية ---
        var highPrioritySelectors = [
            '[data-testid="current-price"]', '[data-testid="price"]',
            '.price-value', '.current-price', '.rate-value', '.last-price',
            '[class*="price-value"]', '[class*="current-rate"]',
            '[class*="currentPrice"]', '[class*="quote"]',
            '.chart__price', '.instrument-price', '.market-price',
            '.bid-price', '.ask-price', '.last-price-value',
            '.price', '.value', '.current',
            '[class*="RateValue"]', '[class*="PriceValue"]'
        ];
        for (var s = 0; s < highPrioritySelectors.length; s++) {
            try {
                var els = document.querySelectorAll(highPrioritySelectors[s]);
                for (var e = 0; e < els.length; e++) {
                    var el = els[e];
                    if (!el || !el.textContent) continue;
                    if (el.closest && el.closest('#aip-panel')) continue;
                    var txt = el.textContent.replace(/,/g, '').trim();
                    var num = parseFloat(txt);
                    if (!isNaN(num) && num > MIN_REASONABLE_PRICE && num < MAX_REASONABLE_PRICE) {
                        if (expectedRange && (num < expectedRange.min || num > expectedRange.max)) continue;
                        if (window._aipPrice && isValidPrice(window._aipPrice)) {
                            var change = Math.abs(num - window._aipPrice) / window._aipPrice;
                            if (change > 0.20) continue;
                        }
                        if (num > 0.1 && num < 1000) {
                            window._aipPriceSource = 'DOM-HP';
                            return num;
                        }
                    }
                }
            } catch (err) {}
        }

        // --- الخطوة 3: Shadow DOM ---
        var shadowPrices = findPriceInShadowDOM();
        if (shadowPrices.length > 0) {
            shadowPrices.sort(function(a, b) { return b.confidence - a.confidence; });
            var best = shadowPrices[0];
            if (best && best.price > MIN_REASONABLE_PRICE && best.price < MAX_REASONABLE_PRICE) {
                if (expectedRange && (best.price < expectedRange.min || best.price > expectedRange.max)) return null;
                window._aipPriceSource = 'ShadowDOM'; return best.price;
            }
        }

        // --- الخطوة 4: WebSocket كحل أخير ---
        var keys = Object.keys(window._aipPricesBySymbol || {});
        if (keys.length > 0) {
            var currentAsset = findAssetNameFallback();
            var matchingKey = null;
            for (var k = 0; k < keys.length; k++) {
                if (currentAsset !== '--' && (keys[k].indexOf(currentAsset) >= 0 || currentAsset.indexOf(keys[k].split('/')[0]) >= 0)) {
                    matchingKey = keys[k];
                    break;
                }
            }
            var key = matchingKey || keys[0];
            var d = window._aipPricesBySymbol[key];
            if (d && isValidPrice(d.price) && d.price < MAX_REASONABLE_PRICE && (Date.now() - d.ts) < 5000) {
                if (expectedRange && (d.price < expectedRange.min || d.price > expectedRange.max)) return null;
                window._aipPriceSource = 'WS:' + key;
                return d.price;
            }
        }
        if (window._aipPrice && isValidPrice(window._aipPrice) && window._aipPrice < MAX_REASONABLE_PRICE && (Date.now() - window._aipPriceTs) < 5000) {
            if (expectedRange && (window._aipPrice < expectedRange.min || window._aipPrice > expectedRange.max)) return null;
            window._aipPriceSource = 'WS-cache';
            return window._aipPrice;
        }
        return null;
    }

    function findPriceInShadowDOM() {
        var prices = [];
        try {
            var allElements = document.querySelectorAll('*');
            for (var i = 0; i < allElements.length; i++) {
                var el = allElements[i];
                if (el.shadowRoot) {
                    var shadow = el.shadowRoot;
                    var selectors = ['.price', '.current-price', '.rate', '[class*="price"]', '[class*="rate"]', '.value', '.current'];
                    for (var s = 0; s < selectors.length; s++) {
                        var found = shadow.querySelectorAll(selectors[s]);
                        for (var f = 0; f < found.length; f++) {
                            if (found[f].textContent) {
                                var txt = found[f].textContent.replace(/,/g, '').trim();
                                var num = parseFloat(txt);
                                if (!isNaN(num) && num > 0.000001 && num < 10000) prices.push({ price: num, confidence: 2.5 });
                            }
                        }
                    }
                }
            }
        } catch (e) {}
        return prices;
    }

    // ===================================================================
    // 5. المؤشرات الفنية
    // ===================================================================
    function closes() { return candles.map(function(c) { return c.c; }); }
    function highs() { return candles.map(function(c) { return c.h; }); }
    function lows() { return candles.map(function(c) { return c.l; }); }

    function runEma(arr, p) {
        if (!arr || arr.length < p) return null;
        var k = 2 / (p + 1);
        var v = arr.slice(0, p).reduce(function(a, b) { return a + b; }, 0) / p;
        for (var i = p; i < arr.length; i++) v = arr[i] * k + v * (1 - k);
        return v;
    }

    function runEmaSeries(arr, p) {
        if (!arr || arr.length < p) return null;
        var k = 2 / (p + 1);
        var out = new Array(arr.length).fill(null);
        var sma = arr.slice(0, p).reduce(function(a, b) { return a + b; }, 0) / p;
        out[p - 1] = sma; var prev = sma;
        for (var i = p; i < arr.length; i++) { var v = arr[i] * k + prev * (1 - k); out[i] = v; prev = v; }
        return out;
    }

    function wilderRsi(arr, p) {
        if (!arr || arr.length < p + 1) return null;
        var gains = [], losses = [];
        for (var i = 1; i < arr.length; i++) { var d = arr[i] - arr[i - 1]; gains.push(Math.max(0, d)); losses.push(Math.max(0, -d)); }
        var avgG = 0, avgL = 0;
        for (var i = 0; i < p; i++) { avgG += gains[i]; avgL += losses[i]; }
        avgG /= p; avgL /= p;
        for (var i = p; i < gains.length; i++) { avgG = (avgG * (p - 1) + gains[i]) / p; avgL = (avgL * (p - 1) + losses[i]) / p; }
        if (avgL === 0) return 100;
        var rs = avgG / avgL; return 100 - (100 / (1 + rs));
    }

    function macdWithSignal(arr, fastP, slowP, sigP) {
        if (!arr || arr.length < slowP + sigP) return null;
        var fastS = runEmaSeries(arr, fastP); var slowS = runEmaSeries(arr, slowP);
        if (!fastS || !slowS) return null;
        var macd = [];
        for (var i = 0; i < arr.length; i++) { var f = fastS[i], s = slowS[i]; macd.push((f != null && s != null) ? f - s : null); }
        var clean = macd.filter(function(v) { return v !== null; });
        if (clean.length < sigP) return null;
        var sigSeries = runEmaSeries(clean, sigP);
        if (!sigSeries) return null;
        var macdLast = clean[clean.length - 1]; var sigLast = sigSeries[sigSeries.length - 1];
        var hist = macdLast - sigLast; var prevHist = sigSeries.length >= 2 ? (clean[clean.length - 2] - sigSeries[sigSeries.length - 2]) : null;
        return { macd: macdLast, signal: sigLast, hist: hist, prevHist: prevHist };
    }

    function bb(arr) {
        var p = CFG.BB_PERIOD; if (!arr || arr.length < p) return null;
        var sl = arr.slice(-p); var mean = sl.reduce(function(a, b) { return a + b; }, 0) / p;
        var std = Math.sqrt(sl.reduce(function(a, b) { return a + Math.pow(b - mean, 2); }, 0) / p);
        var upper = mean + CFG.BB_STD * std, lower = mean - CFG.BB_STD * std; var last = arr[arr.length - 1];
        var pos = std === 0 ? 0.5 : Math.max(0, Math.min(1, (last - lower) / (upper - lower)));
        return { upper: upper, lower: lower, middle: mean, pos: pos };
    }

    function stoch(candlesArr) {
        var p = CFG.STOCH_K; if (!candlesArr || candlesArr.length < p) return null;
        var sl = candlesArr.slice(-p); var hh = Math.max.apply(Math, sl.map(function(c) { return c.h; })); var ll = Math.min.apply(Math, sl.map(function(c) { return c.l; }));
        if (hh === ll) return null; return ((sl[sl.length - 1].c - ll) / (hh - ll)) * 100;
    }

    function atr(candlesArr, p) {
        if (!candlesArr || candlesArr.length < p + 1) return null;
        var trs = [];
        for (var i = 1; i < candlesArr.length; i++) {
            var c = candlesArr[i], prev = candlesArr[i - 1];
            var tr1 = c.h - c.l; var tr2 = Math.abs(c.h - prev.c); var tr3 = Math.abs(c.l - prev.c);
            trs.push(Math.max(tr1, tr2, tr3));
        }
        var avg = trs.slice(0, p).reduce(function(a, b) { return a + b; }, 0) / p;
        for (var i = p; i < trs.length; i++) { avg = (avg * (p - 1) + trs[i]) / p; }
        return avg;
    }

    function adx(candlesArr, p) {
        if (!candlesArr || candlesArr.length < p * 2 + 1) return null;
        var trs = [], plusDM = [], minusDM = [];
        for (var i = 1; i < candlesArr.length; i++) {
            var c = candlesArr[i], prev = candlesArr[i - 1];
            var tr = Math.max(c.h - c.l, Math.abs(c.h - prev.c), Math.abs(c.l - prev.c));
            var upMove = c.h - prev.h; var downMove = prev.l - c.l;
            var pdm = 0, mdm = 0;
            if (upMove > downMove && upMove > 0) pdm = upMove;
            if (downMove > upMove && downMove > 0) mdm = downMove;
            trs.push(tr); plusDM.push(pdm); minusDM.push(mdm);
        }
        var atrVal = trs.slice(0, p).reduce(function(a, b) { return a + b; }, 0) / p;
        var plusDI = plusDM.slice(0, p).reduce(function(a, b) { return a + b; }, 0) / p;
        var minusDI = minusDM.slice(0, p).reduce(function(a, b) { return a + b; }, 0) / p;
        var dxSum = 0;
        for (var i = p; i < trs.length; i++) {
            atrVal = (atrVal * (p - 1) + trs[i]) / p;
            plusDI = (plusDI * (p - 1) + plusDM[i]) / p;
            minusDI = (minusDI * (p - 1) + minusDM[i]) / p;
            var pDI = (plusDI / atrVal) * 100; var mDI = (minusDI / atrVal) * 100;
            var dx = Math.abs(pDI - mDI) / (pDI + mDI) * 100;
            dxSum += dx;
        }
        return dxSum / (trs.length - p);
    }

    function williamsR(candlesArr, p) {
        if (!candlesArr || candlesArr.length < p) return null;
        var sl = candlesArr.slice(-p);
        var hh = Math.max.apply(Math, sl.map(function(c) { return c.h; }));
        var ll = Math.min.apply(Math, sl.map(function(c) { return c.l; }));
        if (hh === ll) return -50;
        return ((hh - sl[sl.length - 1].c) / (hh - ll)) * -100;
    }

    function supertrend(candlesArr, p, mult) {
        if (!candlesArr || candlesArr.length < p + 1) return null;
        var atrVal = atr(candlesArr, p);
        if (!atrVal) return null;
        var last = candlesArr[candlesArr.length - 1];
        var upperBand = ((last.h + last.l) / 2) + (mult * atrVal);
        var lowerBand = ((last.h + last.l) / 2) - (mult * atrVal);
        var trend = last.c > upperBand ? 'UP' : last.c < lowerBand ? 'DOWN' : 'NEUTRAL';
        return { upper: upperBand, lower: lowerBand, trend: trend };
    }

    function detectPattern() {
        if (candles.length < 3) return { name: '--', bias: 0 };
        var c = candles[candles.length - 1], p = candles[candles.length - 2], pp = candles[candles.length - 3];
        var body = Math.abs(c.c - c.o), range = (c.h - c.l) || 1e-6, isBull = c.c > c.o;
        var upper = c.h - Math.max(c.c, c.o), lower = Math.min(c.c, c.o) - c.l;
        if (body / range < 0.1) return { name: 'دوجي', bias: 0 };
        if (lower > body * 2 && upper < body * 0.5) return { name: 'مطرقة', bias: 1.5 };
        if (upper > body * 2 && lower < body * 0.5) return { name: 'نجمة ساقطة', bias: -1.5 };
        if (p.c < p.o && isBull && c.o < p.c && c.c > p.o) return { name: 'ابتلاع صاعد', bias: 2 };
        if (p.c > p.o && !isBull && c.o > p.c && c.c < p.o) return { name: 'ابتلاع هابط', bias: -2 };
        if (pp.c < pp.o && p.c < p.o && body / range < 0.3 && c.c > p.o && c.c > c.o) return { name: 'نجمة صباح', bias: 2.5 };
        if (pp.c > pp.o && p.c > p.o && body / range < 0.3 && c.c < p.o && c.c < c.o) return { name: 'نجمة مساء', bias: -2.5 };
        if (body / range > 0.85 && isBull) return { name: 'قوي صاعد', bias: 1 };
        if (body / range > 0.85 && !isBull) return { name: 'قوي هابط', bias: -1 };
        return { name: isBull ? 'صاعد' : 'هابط', bias: isBull ? 0.5 : -0.5 };
    }

    // ===================================================================
    // 6. ميزات المسح البصري المحسن
    // ===================================================================
    function initializeVisualScanCanvas() {
        if (!CFG.ENABLE_VISUAL_SCAN) return;
        var canvas = document.createElement('canvas');
        canvas.id = 'aip-visual-scan';
        canvas.width = 300;
        canvas.height = 200;
        canvas.style.cssText = 'width:100%;height:200px;background:rgba(15,23,42,0.4);border-radius:4px;margin-top:6px;cursor:pointer;';
        canvas.title = 'انقر للتبديل بين وضعيات المسح البصري';
        var panel = document.getElementById('aip-panel');
        if (panel) {
            var body = panel.querySelector('#aip-body');
            if (body) {
                body.appendChild(canvas);
            }
        }
        visualScanCanvas = canvas;
        visualScanCtx = canvas.getContext('2d');
        canvas.addEventListener('click', function() {
            if (CFG.VISUAL_SCAN_MODE === 'pattern') {
                CFG.VISUAL_SCAN_MODE = 'color';
            } else if (CFG.VISUAL_SCAN_MODE === 'color') {
                CFG.VISUAL_SCAN_MODE = 'volume';
            } else {
                CFG.VISUAL_SCAN_MODE = 'pattern';
            }
            saveSettings(CFG);
            drawVisualScan();
        });
        drawVisualScan();
    }

    function drawVisualScan() {
        if (!visualScanCanvas || !visualScanCtx || !CFG.ENABLE_VISUAL_SCAN) return;
        var ctx = visualScanCtx;
        var width = visualScanCanvas.width;
        var height = visualScanCanvas.height;
        ctx.clearRect(0, 0, width, height);
        ctx.fillStyle = 'rgba(15,23,42,0.6)';
        ctx.fillRect(0, 0, width, height);
        ctx.strokeStyle = '#334155';
        ctx.lineWidth = 1;
        for (var i = 1; i < 5; i++) {
            ctx.beginPath();
            ctx.moveTo(width * i / 5, 0);
            ctx.lineTo(width * i / 5, height);
            ctx.stroke();
        }
        ctx.fillStyle = '#94a3b8';
        ctx.font = '10px sans-serif';
        ctx.textAlign = 'center';
        if (CFG.VISUAL_SCAN_MODE === 'pattern') {
            ctx.fillText('تحليل الأنماط', width/2, 15);
            drawPatternAnalysis(ctx, width, height);
        } else if (CFG.VISUAL_SCAN_MODE === 'color') {
            ctx.fillText('تحليل الألوان', width/2, 15);
            drawColorAnalysis(ctx, width, height);
        } else {
            ctx.fillText('مؤشرات الحجم', width/2, 15);
            drawVolumeAnalysis(ctx, width, height);
        }
    }

    function drawPatternAnalysis(ctx, width, height) {
        if (candles.length < 1) return;
        var candle = candles[candles.length - 1];
        var pattern = detectPattern();
        var candleWidth = width * 0.2;
        var candleX = width/2 - candleWidth/2;
        var candleHeight = height * 0.6;
        var candleTop = height * 0.2;
        ctx.fillStyle = 'rgba(51,65,85,0.5)';
        ctx.fillRect(candleX + 2, candleTop + 2, candleWidth, candleHeight);
        var isBull = candle.c > candle.o;
        ctx.fillStyle = isBull ? '#10b981' : '#ef4444';
        var bodyHeight = Math.max(2, candleHeight * Math.abs(candle.c - candle.o) / (candle.h - candle.l));
        var bodyTop = candleTop + candleHeight - (candle.c > candle.o ? bodyHeight : 0);
        ctx.fillRect(candleX, bodyTop, candleWidth, bodyHeight);
        ctx.strokeStyle = isBull ? '#10b981' : '#ef4444';
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.moveTo(candleX + candleWidth/2, candleTop);
        ctx.lineTo(candleX + candleWidth/2, candleTop + (candle.h - Math.max(candle.c, candle.o)) / (candle.h - candle.l) * candleHeight);
        ctx.stroke();
        ctx.beginPath();
        ctx.moveTo(candleX + candleWidth/2, candleTop + candleHeight);
        ctx.lineTo(candleX + candleWidth/2, candleTop + (candle.l - Math.min(candle.c, candle.o)) / (candle.h - candle.l) * candleHeight);
        ctx.stroke();
        ctx.fillStyle = '#fff';
        ctx.font = 'bold 12px sans-serif';
        ctx.fillText(pattern.name, width/2, height - 10);
        ctx.font = '10px sans-serif';
        ctx.fillText('النمط: ' + pattern.name, width/2, height - 25);
    }

    function drawColorAnalysis(ctx, width, height) {
        var colors = ['#10b981', '#ef4444', '#f59e0b', '#8b5cf6', '#ec4899'];
        var labels = ['الصعود', 'الهبوط', 'التنبيه', 'التردد', 'الاستقرار'];
        for (var i = 0; i < 5; i++) {
            var x = width * (i+0.5) / 5;
            var y = height/2;
            var radius = 30;
            ctx.beginPath();
            ctx.arc(x, y, radius, 0, Math.PI * 2);
            ctx.fillStyle = colors[i];
            ctx.fill();
            ctx.strokeStyle = '#334155';
            ctx.lineWidth = 2;
            ctx.stroke();
            ctx.fillStyle = '#fff';
            ctx.font = '10px sans-serif';
            ctx.textAlign = 'center';
            ctx.fillText(labels[i], x, y + 20);
        }
    }

    function drawVolumeAnalysis(ctx, width, height) {
        if (candles.length < 5) return;
        var volumes = [];
        for (var i = 0; i < 5; i++) {
            var candle = candles[candles.length - 1 - i];
            volumes.push(candle.h - candle.l);
        }
        var maxVol = Math.max.apply(Math, volumes);
        var barWidth = width / 6;
        for (var i = 0; i < 5; i++) {
            var x = (i + 1) * barWidth;
            var barHeight = (volumes[i] / maxVol) * (height - 40);
            var y = height - barHeight - 20;
            ctx.fillStyle = i === 0 ? '#10b981' : '#ef4444';
            ctx.fillRect(x - barWidth/2, y, barWidth, barHeight);
            ctx.strokeStyle = '#334155';
            ctx.lineWidth = 1;
            ctx.strokeRect(x - barWidth/2, y, barWidth, barHeight);
            ctx.fillStyle = '#fff';
            ctx.font = '10px sans-serif';
            ctx.textAlign = 'center';
            ctx.fillText(volumes[i].toFixed(3), x, y - 5);
        }
    }

    function performVisualAnalysis() {
        if (!CFG.ENABLE_VISUAL_SCAN || !CFG.ENABLE_PATTERN_DETECTION) return null;
        if (candles.length < 3) return null;
        
        // Enhanced visual analysis with real-time detection
        var analysis = {
            pattern: detectPattern(),
            trend: null,
            momentum: null,
            volatility: null,
            supportResistance: null,
            motion: null,
            patternCombination: null
        };
        
        // Enhanced pattern combination analysis
        if (CFG.ENABLE_PATTERN_COMBINATION && candles.length >= 5) {
            var patterns = [];
            for (var i = 0; i < 5; i++) {
                if (candles.length - 1 - i >= 0) {
                    var pat = detectPatternForIndex(candles.length - 1 - i);
                    if (pat.name !== '--') patterns.push(pat);
                }
            }
            if (patterns.length > 1) {
                analysis.patternCombination = analyzePatternCombination(patterns);
            }
        }
        
        var recentCloses = closes().slice(-5);
        if (recentCloses.length >= 2) {
            var trend = recentCloses[recentCloses.length - 1] > recentCloses[0] ? 'UP' : 
                       recentCloses[recentCloses.length - 1] < recentCloses[0] ? 'DOWN' : 'NEUTRAL';
            analysis.trend = trend;
        }
        
        var rsi = wilderRsi(recentCloses, 14);
        if (rsi !== null) {
            analysis.momentum = rsi < 30 ? 'OVERSELL' : rsi > 70 ? 'OVERBOUGHT' : 'NEUTRAL';
        }
        
        var atrVal = atr(candles, 14);
        if (atrVal !== null) {
            analysis.volatility = atrVal > 0.01 ? 'HIGH' : atrVal > 0.005 ? 'MEDIUM' : 'LOW';
        }
        
        var highsArr = highs().slice(-10);
        var lowsArr = lows().slice(-10);
        if (highsArr.length > 0 && lowsArr.length > 0) {
            var maxHigh = Math.max.apply(Math, highsArr);
            var minLow = Math.min.apply(Math, lowsArr);
            analysis.supportResistance = {
                support: minLow,
                resistance: maxHigh
            };
        }
        
        // Motion detection for real-time visual scanning
        if (CFG.ENABLE_MOTION_DETECTION && candles.length >= 2) {
            var currentCandle = candles[candles.length - 1];
            var previousCandle = candles[candles.length - 2];
            
            // Calculate price movement percentage
            var priceChange = Math.abs(currentCandle.c - previousCandle.c) / previousCandle.c;
            
            // Calculate volume change
            var volChange = Math.abs(currentCandle.v - previousCandle.v) / previousCandle.v;
            
            // Motion score
            var motionScore = (priceChange + volChange) / 2;
            analysis.motion = {
                score: motionScore,
                significant: motionScore > CFG.MOTION_THRESHOLD,
                direction: currentCandle.c > previousCandle.c ? 'UP' : 'DOWN'
            };
        }
        
        lastVisualAnalysis = analysis;
        return analysis;
    }

    // Enhanced pattern detection for specific index
    function detectPatternForIndex(index) {
        if (candles.length < 3 || index < 2) return { name: '--', bias: 0 };
        var c = candles[index], p = candles[index - 1], pp = candles[index - 2];
        var body = Math.abs(c.c - c.o), range = (c.h - c.l) || 1e-6, isBull = c.c > c.o;
        var upper = c.h - Math.max(c.c, c.o), lower = Math.min(c.c, c.o) - c.l;
        if (body / range < 0.1) return { name: 'دوجي', bias: 0 };
        if (lower > body * 2 && upper < body * 0.5) return { name: 'مطرقة', bias: 1.5 };
        if (upper > body * 2 && lower < body * 0.5) return { name: 'نجمة ساقطة', bias: -1.5 };
        if (p.c < p.o && isBull && c.o < p.c && c.c > p.o) return { name: 'ابتلاع صاعد', bias: 2 };
        if (p.c > p.o && !isBull && c.o > p.c && c.c < p.o) return { name: 'ابتلاع هابط', bias: -2 };
        if (pp.c < pp.o && p.c < p.o && body / range < 0.3 && c.c > p.o && c.c > c.o) return { name: 'نجمة صباح', bias: 2.5 };
        if (pp.c > pp.o && p.c > p.o && body / range < 0.3 && c.c < p.o && c.c < c.o) return { name: 'نجمة مساء', bias: -2.5 };
        if (body / range > 0.85 && isBull) return { name: 'قوي صاعد', bias: 1 };
        if (body / range > 0.85 && !isBull) return { name: 'قوي هابط', bias: -1 };
        return { name: isBull ? 'صاعد' : 'هابط', bias: isBull ? 0.5 : -0.5 };
    }

    // Analyze pattern combinations
    function analyzePatternCombination(patterns) {
        var combinedBias = 0;
        var patternNames = [];
        var weights = CFG.PATTERN_WEIGHTS || {};
        
        patterns.forEach(function(pattern) {
            patternNames.push(pattern.name);
            var weight = weights[pattern.name] || 1.0;
            combinedBias += pattern.bias * weight;
        });
        
        return {
            patterns: patternNames,
            totalBias: combinedBias,
            strength: Math.abs(combinedBias),
            direction: combinedBias > 0 ? 'BULLISH' : combinedBias < 0 ? 'BEARISH' : 'NEUTRAL'
        };
    }

    // ===================================================================
    // 7. computeAndRender (المُحدَّث)
    // ===================================================================
    function computeAndRender() {
        var cls = closes();
        var R = wilderRsi(cls, CFG.RSI_PERIOD);
        var EF = runEma(cls, CFG.EMA_FAST);
        var ES = runEma(cls, CFG.EMA_SLOW);
        var MACD = macdWithSignal(cls, CFG.MACD_FAST, CFG.MACD_SLOW, CFG.MACD_SIGNAL);
        var B = bb(cls);
        var ST = stoch(candles);
        var PAT = detectPattern();
        var ATR = atr(candles, CFG.ATR_PERIOD);
        var ADX_VAL = adx(candles, CFG.ADX_PERIOD);
        var WR = williamsR(candles, CFG.WILLIAMS_R_PERIOD);
        var STREND = supertrend(candles, CFG.SUPERTREND_PERIOD, CFG.SUPERTREND_MULT);
        var visualAnalysis = performVisualAnalysis();
        renderInds(R, EF, ES, MACD, B, ST, PAT, ATR, ADX_VAL, WR, STREND, visualAnalysis);

        var score = 0, maxPossible = 0;
        var reasons = [];
        var weights = { 
            rsi: 2, ema: 2, macd: 1.5, bb: 1.5, stoch: 1.5, pattern: 1.5, trend: 0.5, 
            adx: 1, williams: 1.5, supertrend: 2, visual: 1.5, volume: 1 
        };

        if (R !== null) {
            maxPossible += weights.rsi * 2;
            if (R < 25) { score += weights.rsi * 2; reasons.push('RSI تشبع بيعي قوي'); }
            else if (R < 35) { score += weights.rsi * 1.5; reasons.push('RSI تشبع بيعي'); }
            else if (R < 45) { score += weights.rsi * 0.5; reasons.push('RSI منطقة شراء'); }
            else if (R > 75) { score -= weights.rsi * 2; reasons.push('RSI تشبع شرائي قوي'); }
            else if (R > 65) { score -= weights.rsi * 1.5; reasons.push('RSI تشبع شرائي'); }
            else if (R > 55) { score -= weights.rsi * 0.5; reasons.push('RSI منطقة بيع'); }
        }

        if (EF !== null && ES !== null) {
            maxPossible += weights.ema * 2;
            var d = EF - ES;
            var pct = Math.abs(d) / ES;
            if (pct > 0.001) { score += d > 0 ? weights.ema * 2 : -weights.ema * 2; reasons.push(d > 0 ? 'EMA UP UP' : 'EMA DOWN DOWN'); }
            else if (pct > 0.0003) { score += d > 0 ? weights.ema : -weights.ema; reasons.push(d > 0 ? 'EMA UP' : 'EMA DOWN'); }
        }

        if (MACD && MACD.macd != null) {
            maxPossible += weights.macd * 2;
            if (MACD.hist > 0 && MACD.prevHist !== null && MACD.hist > MACD.prevHist) { score += weights.macd * 1.5; reasons.push('MACD صعودي متسارع'); }
            else if (MACD.hist > 0) { score += weights.macd; reasons.push('MACD UP'); }
            else if (MACD.hist < 0 && MACD.prevHist !== null && MACD.hist < MACD.prevHist) { score -= weights.macd * 1.5; reasons.push('MACD هبوطي متسارع'); }
            else if (MACD.hist < 0) { score -= weights.macd; reasons.push('MACD DOWN'); }
        }

        if (B) {
            maxPossible += weights.bb * 2;
            if (B.pos < 0.1) { score += weights.bb * 2; reasons.push('BB قرب الدعم'); }
            else if (B.pos < 0.25) { score += weights.bb; reasons.push('BB داخل الدعم'); }
            else if (B.pos > 0.9) { score -= weights.bb * 2; reasons.push('BB قرب المقاومة'); }
            else if (B.pos > 0.75) { score -= weights.bb; reasons.push('BB داخل المقاومة'); }
        }

        if (ST !== null) {
            maxPossible += weights.stoch * 2;
            if (ST < 15) { score += weights.stoch * 2; reasons.push('Stoch تشبع بيعي قوي'); }
            else if (ST < 30) { score += weights.stoch; reasons.push('Stoch تشبع بيعي'); }
            else if (ST > 85) { score -= weights.stoch * 2; reasons.push('Stoch تشبع شرائي قوي'); }
            else if (ST > 70) { score -= weights.stoch; reasons.push('Stoch تشبع شرائي'); }
        }

        if (WR !== null) {
            maxPossible += weights.williams * 2;
            if (WR < -85) { score += weights.williams * 1.5; reasons.push('Williams R بيعي'); }
            else if (WR < -70) { score += weights.williams; reasons.push('Williams R ضعيف'); }
            else if (WR > -15) { score -= weights.williams * 1.5; reasons.push('Williams R شرائي'); }
            else if (WR > -30) { score -= weights.williams; reasons.push('Williams R ضعيف'); }
        }

        if (STREND) {
            maxPossible += weights.supertrend * 2;
            if (STREND.trend === 'UP') { score += weights.supertrend; reasons.push('SuperTrend صاعد'); }
            else if (STREND.trend === 'DOWN') { score -= weights.supertrend; reasons.push('SuperTrend هابط'); }
        }

        if (PAT) {
            maxPossible += Math.abs(PAT.bias) * weights.pattern;
            score += PAT.bias * weights.pattern;
            if (PAT.bias !== 0) reasons.push('نمط: ' + PAT.name);
        }

        if (cls.length >= 5) {
            maxPossible += weights.trend;
            var trendUp = cls[cls.length - 1] > cls[cls.length - 5];
            score += trendUp ? weights.trend * 0.5 : -weights.trend * 0.5;
        }

        if (visualAnalysis) {
            maxPossible += weights.visual;
            if (visualAnalysis.pattern && visualAnalysis.pattern.bias !== 0) {
                score += visualAnalysis.pattern.bias * weights.visual;
                reasons.push('تحليل بصري: ' + visualAnalysis.pattern.name);
            }
            if (visualAnalysis.trend) {
                if (visualAnalysis.trend === 'UP') { score += weights.visual * 0.5; reasons.push('اتجاه بصري: صاعد'); }
                else if (visualAnalysis.trend === 'DOWN') { score -= weights.visual * 0.5; reasons.push('اتجاه بصري: هابط'); }
            }
            if (visualAnalysis.momentum) {
                if (visualAnalysis.momentum === 'OVERSELL') { score += weights.visual; reasons.push('زخم بصري: بيعي'); }
                else if (visualAnalysis.momentum === 'OVERBOUGHT') { score -= weights.visual; reasons.push('زخم بصري: شرائي'); }
            }
            
            // Advanced visual analysis
            if (CFG.ENABLE_ADVANCED_ANALYSIS && visualAnalysis.patternCombination) {
                var combo = visualAnalysis.patternCombination;
                if (combo.strength > 1.5) {
                    score += combo.strength * weights.visual * 0.5;
                    reasons.push('تجميع أنماط: ' + combo.direction + ' (' + combo.totalBias.toFixed(1) + ')');
                }
            }
            
            // Motion detection
            if (CFG.ENABLE_MOTION_DETECTION && visualAnalysis.motion && visualAnalysis.motion.significant) {
                var motion = visualAnalysis.motion;
                if (motion.direction === 'UP') {
                    score += weights.visual * 0.3;
                    reasons.push('حركة سعرية قوية');
                } else {
                    score -= weights.visual * 0.3;
                    reasons.push('حركة سعرية هابطة');
                }
            }
        }

        var filterBlock = false;
        var filterReason = '';
        if (CFG.ADX_FILTER && ADX_VAL !== null) {
            if (ADX_VAL < CFG.MIN_ADX_FOR_TREND) { filterBlock = true; filterReason = 'ADX ضعيف (' + ADX_VAL.toFixed(1) + ')'; }
        }
        if (CFG.MIN_ATR_FILTER && ATR !== null && candles.length > 0) {
            var lastClose = candles[candles.length - 1].c;
            var atrPct = (ATR / lastClose) * 100;
            if (atrPct < 0.01) { filterBlock = true; filterReason = 'تقلب منخفض جدا (' + atrPct.toFixed(3) + '%)'; }
        }

        var confidence = maxPossible > 0 ? Math.min(Math.abs(score) / maxPossible, 1) : 0;
        var rawDir = score >= CFG.MIN_CONFLUENCE ? 'CALL' : score <= -CFG.MIN_CONFLUENCE ? 'PUT' : 'WAIT';
        var dir = (filterBlock && rawDir !== 'WAIT') ? 'WAIT' : rawDir;

        if (filterBlock && rawDir !== 'WAIT') reasons.push('⚠️ ' + filterReason);

        renderSignal(dir, confidence, reasons.slice(0, 5), score, ATR, ADX_VAL);
        drawMiniChart();
        drawVisualScan();
    }

    // ===================================================================
    // 8. دوال العرض والواجهة
    // ===================================================================
    function renderInds(R, EF, ES, MACD, B, ST, PAT, ATR, ADX_VAL, WR, STREND, visualAnalysis) {
        setPanelText('i-rsi', R !== null ? R.toFixed(1) : '--');
        setPanelText('i-ema', (EF && ES) ? EF.toFixed(5) + '/' + ES.toFixed(5) : '--');
        setPanelText('i-macd', MACD && MACD.macd != null ? MACD.macd.toFixed(5) : '--');
        setPanelText('i-bb', B ? Math.round(B.pos * 100) + '%' : '--');
        setPanelText('i-stoch', ST !== null ? ST.toFixed(1) + '%' : '--');
        setPanelText('i-pat', PAT ? PAT.name : '--');
        setPanelText('i-atr', ATR !== null ? ATR.toFixed(6) : '--');
        setPanelText('i-adx', ADX_VAL !== null ? ADX_VAL.toFixed(1) : '--');
        setPanelText('i-wr', WR !== null ? WR.toFixed(1) : '--');
        setPanelText('i-supertrend', STREND ? STREND.trend : '--');
        if (visualAnalysis) {
            setPanelText('i-pattern-analysis', visualAnalysis.pattern ? visualAnalysis.pattern.name : '--');
            setPanelText('i-trend-analysis', visualAnalysis.trend || '--');
        }
        updateSourceBadge();
    }

    function renderSignal(dir, confidence, reasons, score, atr, adx) {
        var prevDir = lastSignal.dir;
        lastSignal = { dir: dir, score: score, confidence: confidence, reasons: reasons, ts: Date.now(), atr: atr, adx: adx };
        var icon = document.getElementById('aip-sigicon');
        var text = document.getElementById('aip-sigtext');
        var sub = document.getElementById('aip-sigsub');
        var bar = document.getElementById('aip-bar');
        var pct = document.getElementById('aip-pct');
        var pctv = Math.round(confidence * 100);
        if (bar) {
            bar.style.width = pctv + '%';
            bar.style.background = dir === 'CALL' ? 'linear-gradient(90deg,#10b981,#34d399)' : dir === 'PUT' ? 'linear-gradient(90deg,#ef4444,#f87171)' : 'linear-gradient(90deg,#64748b,#94a3b8)';
        }
        if (pct) pct.textContent = pctv + '%';
        if (dir === 'CALL') {
            if (icon) icon.textContent = '🟢';
            if (text) { text.textContent = '▲ إشارة شراء (CALL)'; text.style.color = '#4ade80'; }
            if (prevDir !== 'CALL') { notify('AIP Pro Signal', 'إشارة CALL - ثقة ' + pctv + '%'); playSignalSound('CALL'); }
        } else if (dir === 'PUT') {
            if (icon) icon.textContent = '🔴';
            if (text) { text.textContent = '▼ إشارة بيع (PUT)'; text.style.color = '#f87171'; }
            if (prevDir !== 'PUT') { notify('AIP Pro Signal', 'إشارة PUT - ثقة ' + pctv + '%'); playSignalSound('PUT'); }
        } else {
            if (icon) icon.textContent = '⏳';
            if (text) { text.textContent = reasons.find(function(r) { return r.indexOf('⚠️') >= 0; }) ? 'WAIT — فلتر نشط' : 'WAIT — لا توجد إشارة'; text.style.color = '#94a3b8'; }
        }
        if (sub) sub.textContent = reasons.join(' · ') + ' (Score: ' + score.toFixed(1) + ')';
        if (dir !== 'WAIT' && prevDir !== dir) { addSignalHistory(dir, confidence); startCountdown(); }
    }

    function addSignalHistory(dir, conf) {
        var el = document.getElementById('aip-hist');
        if (!el) return;
        var s = document.createElement('span');
        s.style.marginLeft = '6px';
        s.style.color = dir === 'CALL' ? '#4ade80' : dir === 'PUT' ? '#f87171' : '#94a3b8';
        s.textContent = new Date().toLocaleTimeString() + ' ' + dir + ' ' + Math.round(conf * 100) + '%';
        el.prepend(s);
        while (el.childNodes.length > 10) el.removeChild(el.lastChild);
    }

    function startCountdown() {
        signalCountdown = CFG.SIGNAL_SECONDS;
        renderCountdown();
        if (countdownTimer) clearInterval(countdownTimer);
        countdownTimer = setInterval(function() {
            signalCountdown--;
            renderCountdown();
            if (signalCountdown <= 0) clearInterval(countdownTimer);
        }, 1000);
    }

    function resetSignal() {
        var icon = document.getElementById('aip-sigicon');
        var text = document.getElementById('aip-sigtext');
        var sub = document.getElementById('aip-sigsub');
        var bar = document.getElementById('aip-bar');
        var pct = document.getElementById('aip-pct');
        if (icon) icon.textContent = '⏳';
        if (text) { text.textContent = 'تم إلغاء الإشارة'; text.style.color = '#94a3b8'; }
        if (sub) sub.textContent = '--';
        if (bar) { bar.style.width = '0%'; bar.style.background = 'linear-gradient(90deg,#64748b,#94a3b8)'; }
        if (pct) pct.textContent = '0%';
        lastSignal = { dir: 'WAIT', score: 0, confidence: 0, reasons: [], ts: Date.now() };
        lastSignalDir = '';
        signalCountdown = 0;
        renderCountdown();
        var btn = document.getElementById('aip-reset-signal');
        if (btn) { var txt = btn.textContent; btn.textContent = '✅ تم!'; setTimeout(function() { btn.textContent = txt; }, 800); }
    }

    function renderCountdown() {
        var el = document.getElementById('aip-cd');
        if (el) {
            el.textContent = signalCountdown > 0 ? signalCountdown + ' ث' : '-- ث';
            el.style.color = signalCountdown > 0 ? '#ffb347' : '#64748b';
        }
    }

    function drawMiniChart() {
        var canvas = document.getElementById('aip-minichart');
        if (!canvas || candles.length < 3) return;
        var ctx = canvas.getContext('2d');
        var w = canvas.width, h = canvas.height;
        ctx.clearRect(0, 0, w, h);
        var visible = candles.slice(-30);
        var allHighs = visible.map(function(c) { return c.h; });
        var allLows = visible.map(function(c) { return c.l; });
        var maxP = Math.max.apply(Math, allHighs);
        var minP = Math.min.apply(Math, allLows);
        var range = maxP - minP || 1;
        var candleW = Math.max(2, (w / visible.length) * 0.7);
        var gap = (w / visible.length) * 0.3;
        visible.forEach(function(c, i) {
            var x = i * (candleW + gap) + gap / 2;
            var yO = h - ((c.o - minP) / range) * (h - 10) - 5;
            var yC = h - ((c.c - minP) / range) * (h - 10) - 5;
            var yH = h - ((c.h - minP) / range) * (h - 10) - 5;
            var yL = h - ((c.l - minP) / range) * (h - 10) - 5;
            var isBull = c.c >= c.o;
            ctx.fillStyle = isBull ? '#10b981' : '#ef4444';
            ctx.strokeStyle = isBull ? '#10b981' : '#ef4444';
            ctx.beginPath();
            ctx.moveTo(x + candleW / 2, yH);
            ctx.lineTo(x + candleW / 2, yL);
            ctx.stroke();
            var bodyH = Math.max(1, Math.abs(yC - yO));
            ctx.fillRect(x, Math.min(yO, yC), candleW, bodyH);
        });
    }

    function calculateLotSize() {
        var balance = CFG.ACCOUNT_BALANCE;
        var riskPct = CFG.RISK_PER_TRADE_PCT;
        var riskAmount = balance * (riskPct / 100);
        var payout = 0.80;
        var lotSize = riskAmount / (1 - payout);
        return { balance: balance, riskAmount: riskAmount, lotSize: Math.min(lotSize, balance * 0.05), maxConsecutiveLosses: Math.floor(balance / riskAmount) };
    }

    function updateRiskPanel() {
        var risk = calculateLotSize();
        setPanelText('aip-balance', '$' + risk.balance.toFixed(2));
        setPanelText('aip-risk', '$' + risk.riskAmount.toFixed(2) + ' (' + CFG.RISK_PER_TRADE_PCT + '%)');
        setPanelText('aip-lotsize', '$' + risk.lotSize.toFixed(2));
    }

    // ===================================================================
    // 9. إدارة الجلسة والتوقيت
    // ===================================================================
    function startScan() {
        stopScan();
        tickCount = 0; tickBuf = []; candles = [];
        CFG.TICK_MS = Number(CFG.TICK_MS) || DEFAULTS.TICK_MS;
        CFG.TICKS_PER_CANDLE = Number(CFG.TICKS_PER_CANDLE) || DEFAULTS.TICKS_PER_CANDLE;
        scanTimer = setInterval(tick, CFG.TICK_MS);
        domPollTimer = setInterval(function() {
            if (!window._aipPrice || (Date.now() - window._aipPriceTs) > 1500) {
                var price = getBestPrice();
                if (price) { window._aipPrice = price; window._aipPriceTs = Date.now(); }
            }
            updatePanelPrice();
            updateRiskPanel();
        }, 1000);
        isRunning = true; updateToggleButton();
        observeAssetChanges();
        logi('تم بدء المسح');
    }

    function stopScan() {
        if (scanTimer) { clearInterval(scanTimer); scanTimer = null; }
        if (domPollTimer) { clearInterval(domPollTimer); domPollTimer = null; }
        if (countdownTimer) { clearInterval(countdownTimer); countdownTimer = null; }
        isRunning = false; updateToggleButton();
        logi('تم إيقاف المسح');
    }

    function tick() {
        updateAssetFromFallback();
        var price = getBestPrice();
        if (!price) { setPanelText('aip-price', 'بحث عن سعر...', '#ffb347'); return; }
        priceHistory.push(price);
        if (priceHistory.length > MAX_PRICE_HISTORY) priceHistory.shift();
        tickBuf.push(price);
        tickCount++;
        window._aipPrice = price; window._aipPriceTs = Date.now();
        updatePanelPrice();
        if (tickCount >= CFG.TICKS_PER_CANDLE) closeCandle();
        var cEl = document.getElementById('aip-ccount');
        if (cEl) cEl.textContent = candles.length + (isRunning ? ' ●' : '');
        if (candles.length >= CFG.MIN_CANDLES_TO_ANALYZE) computeAndRender();
        else setPanelText('aip-sigtext', 'تجميع شموع (' + candles.length + '/' + CFG.MIN_CANDLES_TO_ANALYZE + ')', '#94a3b8');
    }

    function closeCandle() {
        if (tickBuf.length === 0) return;
        var arr = tickBuf.slice();
        var o = arr[0], c = arr[arr.length - 1], h = Math.max.apply(Math, arr), l = Math.min.apply(Math, arr);
        var cand = { o: o, h: h, l: l, c: c, t: Date.now() };
        candles.push(cand);
        if (candles.length > CFG.MAX_CANDLES) candles.shift();
        tickBuf = []; tickCount = 0;
        logd('تم إغلاق الشمعة', cand);
    }

    // ===================================================================
    // 10. استخراج اسم الأصل وتحديثه
    // ===================================================================
    function findAssetNameFallback() {
        var bodyText = document.body.innerText || '';
        var match = bodyText.match(/([A-Z]{3,6})\s*\/\s*([A-Z]{3,6})/);
        if (match) {
            return match[0].replace(/\s/g, '');
        }
        var selectors = ['.current-symbol', '.asset-name', '.pair-name', '.instrument-name', '.symbol', 'h1', 'h2', '.title', '[class*="asset"]', '[class*="symbol"]'];
        for (var s = 0; s < selectors.length; s++) {
            try {
                var els = document.querySelectorAll(selectors[s]);
                for (var e = 0; e < els.length; e++) {
                    var txt = els[e].textContent.trim();
                    if (txt.length >= 5 && txt.indexOf('/') >= 0) {
                        var clean = txt.replace(/\s/g, '');
                        if (/^[A-Z]{3,6}\/[A-Z]{3,6}$/.test(clean)) {
                            return clean;
                        }
                    }
                }
            } catch (err) {}
        }
        var symKeys = Object.keys(window._aipPricesBySymbol || {});
        for (var k = 0; k < symKeys.length; k++) {
            var key = symKeys[k].toUpperCase();
            if (key.indexOf('/') >= 0 && key.length >= 5) {
                return key;
            }
        }
        return '--';
    }

    function updateAssetFromFallback() {
        try {
            var asset = findAssetNameFallback();
            if (asset && asset !== lastAssetName) {
                if (CFG.AUTO_RESET_ON_ASSET_CHANGE && lastAssetName !== '--') {
                    logi('تغيير الأصل: ' + lastAssetName + ' → ' + asset);
                    if (assetChangeDebounce) clearTimeout(assetChangeDebounce);
                    assetChangeDebounce = setTimeout(function() {
                        candles = []; tickBuf = []; tickCount = 0; priceHistory = [];
                        logi('تم إعادة ضبط الشموع بسبب تغيير الأصل');
                        notify('AIP Pro', 'تم تغيير الأصل إلى ' + asset);
                    }, 2000);
                }
                lastAssetName = asset;
                var el = document.getElementById('aip-asset');
                if (el) el.textContent = asset;
            }
        } catch (e) { logd('خطأ في تحديث الأصل', e); }
    }

    function observeAssetChanges() {
        if (assetObserver) return;
        assetObserver = new MutationObserver(function() { try { updateAssetFromFallback(); } catch (e) {} });
        setTimeout(function() {
            assetObserver.observe(document.documentElement || document.body, { childList: true, subtree: true, characterData: true });
        }, 2000);
    }

    function updateToggleButton() {
        var btn = document.getElementById('aip-toggle');
        if (!btn) return;
        btn.textContent = isRunning ? 'إيقاف' : 'تشغيل';
        btn.style.background = isRunning ? '#ef4444' : '#00e5ff';
    }

    function setPanelText(id, txt, color) {
        var el = document.getElementById(id);
        if (!el) return;
        el.textContent = txt;
        if (color) el.style.color = color;
    }

    function updatePanelPrice() {
        setPanelText('aip-price', window._aipPrice ? window._aipPrice.toFixed(6) : '--', '#00e5ff');
        setPanelText('aip-src', window._aipPriceSource || '--');
    }

    function updateSourceBadge() { updatePanelPrice(); }

    function makeDraggable(root, handle) {
        if (!root || !handle) return;
        var dragging = false, ox = 0, oy = 0;
        handle.addEventListener('mousedown', function(e) {
            dragging = true;
            var r = root.getBoundingClientRect();
            ox = e.clientX - r.left; oy = e.clientY - r.top;
        });
        document.addEventListener('mousemove', function(e) {
            if (!dragging) return;
            root.style.left = (e.clientX - ox) + 'px';
            root.style.top = (e.clientY - oy) + 'px';
            root.style.bottom = 'unset'; root.style.transform = 'none';
        });
        document.addEventListener('mouseup', function() { dragging = false; });
        handle.addEventListener('touchstart', function(e) {
            var t = e.touches[0]; dragging = true;
            var r = root.getBoundingClientRect();
            ox = t.clientX - r.left; oy = t.clientY - r.top;
        });
        document.addEventListener('touchmove', function(e) {
            if (!dragging) return;
            var t = e.touches[0];
            root.style.left = (t.clientX - ox) + 'px';
            root.style.top = (t.clientY - oy) + 'px';
            root.style.bottom = 'unset'; root.style.transform = 'none';
        });
        document.addEventListener('touchend', function() { dragging = false; });
    }

    function markManual(dir) {
        var now = Date.now();
        var price = window._aipPrice || null;
        var rec = { ts: now, time: new Date(now).toLocaleString(), dir: dir, price: price != null ? price : '', signal: lastSignal.dir, score: lastSignal.score, reasons: lastSignal.reasons.join(' | ') };
        tradeLog.unshift(rec);
        if (tradeLog.length > MAX_TRADELOG) tradeLog.pop();
        var hist = document.getElementById('aip-hist');
        if (hist) {
            var s = document.createElement('span');
            s.style.marginLeft = '6px';
            s.textContent = new Date(now).toLocaleTimeString() + ' ' + dir + ' @ ' + (rec.price ? Number(rec.price).toFixed(6) : '--');
            hist.prepend(s);
            while (hist.childNodes.length > 8) hist.removeChild(hist.lastChild);
        }
        var btnId = dir === 'CALL' ? 'aip-mark-call' : 'aip-mark-put';
        var btn = document.getElementById(btnId);
        if (btn) { var txt = btn.textContent; btn.textContent = 'مسجل!'; setTimeout(function() { btn.textContent = txt; }, 800); }
    }

    function exportCsv() {
        if (!tradeLog.length) { alert('لا يوجد سجلات للتصدير'); return; }
        var rows = [['timestamp', 'human_time', 'direction', 'price', 'signal', 'score', 'reasons']];
        for (var i = 0; i < tradeLog.length; i++) {
            var r = tradeLog[i]; rows.push([r.ts, r.time, r.dir, r.price, r.signal, r.score, r.reasons]);
        }
        downloadCsv('aip_trade_log.csv', rows);
    }

    function exportCandlesCsv() {
        if (!candles.length) { alert('لا توجد شموع للتصدير'); return; }
        var rows = [['time', 'o', 'h', 'l', 'c']];
        for (var i = 0; i < candles.length; i++) {
            var c = candles[i]; rows.push([new Date(c.t).toISOString(), c.o, c.h, c.l, c.c]);
        }
        downloadCsv('aip_candles.csv', rows);
    }

    // ===================================================================
    // 11. حقن الواجهة (اللوحة الشفافة القابلة للسحب)
    // ===================================================================
    function injectPanel() {
        if (document.getElementById('aip-panel')) return;
        var panel = document.createElement('div');
        panel.id = 'aip-panel';
        panel.innerHTML = `<div id='aip-header' style='cursor:move;padding:8px 12px;background:rgba(30,41,59,0.7);border-radius:8px 8px 0 0;display:flex;justify-content:space-between;align-items:center;color:#fff;font-weight:bold;backdrop-filter:blur(4px);'>
            <span>📊 AIP Pro v3.3 (شفافة)</span>
            <span style='display:flex;gap:6px;'>
                <button id='aip-toggle' style='background:#00e5ff;border:none;border-radius:4px;padding:2px 10px;color:#0f172a;font-weight:bold;cursor:pointer;'>تشغيل</button>
                <button id='aip-settings-btn' style='background:rgba(51,65,85,0.8);border:none;border-radius:4px;padding:2px 10px;color:#fff;cursor:pointer;'>⚙️</button>
                <button id='aip-minimize' style='background:rgba(51,65,85,0.8);border:none;border-radius:4px;padding:2px 10px;color:#fff;cursor:pointer;'>−</button>
            </span>
        </div>
        <div id='aip-body' style='padding:10px;background:rgba(15,23,42,0.75);border-radius:0 0 8px 8px;color:#cbd5e1;font-size:12px;backdrop-filter:blur(12px);border:1px solid rgba(51,65,85,0.3);'>
            <div style='display:grid;grid-template-columns:1fr 1fr 1fr;gap:6px;'>
                <span>💰 <span id='aip-price'>--</span></span>
                <span>📌 <span id='aip-asset'>--</span></span>
                <span>📡 <span id='aip-src'>--</span></span>
            </div>
            <div style='display:grid;grid-template-columns:1fr 1fr 1fr;gap:6px;margin-top:4px;'>
                <span>📊 <span id='aip-ccount'>0</span></span>
                <span>⏱ <span id='aip-cd'>-- ث</span></span>
                <span>📈 <span id='aip-pct'>0%</span></span>
            </div>
            <div style='margin-top:6px;background:rgba(30,41,59,0.6);border-radius:4px;height:4px;overflow:hidden;'>
                <div id='aip-bar' style='height:100%;width:0%;background:linear-gradient(90deg,#64748b,#94a3b8);transition:width 0.3s;'></div>
            </div>
            <div style='display:flex;align-items:center;gap:8px;margin-top:6px;'>
                <span id='aip-sigicon'>⏳</span>
                <span id='aip-sigtext' style='font-weight:bold;color:#94a3b8;'>في انتظار الإشارة...</span>
            </div>
            <div id='aip-sigsub' style='font-size:10px;color:#94a3b8;margin-top:2px;'>--</div>
            <div style='margin-top:6px;display:grid;grid-template-columns:1fr 1fr 1fr;gap:4px;'>
                <span>RSI <span id='i-rsi'>--</span></span>
                <span>EMA <span id='i-ema'>--</span></span>
                <span>MACD <span id='i-macd'>--</span></span>
                <span>BB <span id='i-bb'>--</span></span>
                <span>Stoch <span id='i-stoch'>--</span></span>
                <span>Pattern <span id='i-pat'>--</span></span>
                <span>ATR <span id='i-atr'>--</span></span>
                <span>ADX <span id='i-adx'>--</span></span>
                <span>WR <span id='i-wr'>--</span></span>
                <span>SuperT <span id='i-supertrend'>--</span></span>
                <span>💲 <span id='aip-balance'>--</span></span>
                <span>⚠️ <span id='aip-risk'>--</span></span>
                <span>📦 <span id='aip-lotsize'>--</span></span>
            </div>
            <canvas id='aip-minichart' width='280' height='60' style='width:100%;height:60px;margin-top:6px;background:rgba(15,23,42,0.4);border-radius:4px;'></canvas>
            <canvas id='aip-visual-scan' width='300' height='200' style='width:100%;height:200px;background:rgba(15,23,42,0.4);border-radius:4px;margin-top:6px;cursor:pointer;' title='انقر للتبديل بين وضعيات المسح البصري'></canvas>
            <div id='aip-hist' style='margin-top:4px;display:flex;flex-wrap:wrap;gap:4px;font-size:10px;color:#94a3b8;'></div>
            <div style='display:flex;gap:6px;margin-top:6px;flex-wrap:wrap;'>
                <button id='aip-mark-call' style='background:#10b981;border:none;border-radius:4px;padding:3px 12px;color:#fff;cursor:pointer;'>✅ CALL</button>
                <button id='aip-mark-put' style='background:#ef4444;border:none;border-radius:4px;padding:3px 12px;color:#fff;cursor:pointer;'>❌ PUT</button>
                <button id='aip-reset-signal' style='background:#64748b;border:none;border-radius:4px;padding:3px 12px;color:#fff;cursor:pointer;'>🔄 إلغاء</button>
                <button id='aip-export-log' style='background:rgba(51,65,85,0.8);border:none;border-radius:4px;padding:3px 12px;color:#fff;cursor:pointer;'>📥 سجل</button>
                <button id='aip-export-candles' style='background:rgba(51,65,85,0.8);border:none;border-radius:4px;padding:3px 12px;color:#fff;cursor:pointer;'>📥 شموع</button>
            </div>
        </div>`;
        
        // إعدادات اللوحة الشفافة: تظهر في منتصف الشاشة تقريباً (يسار 20%، أعلى 15%)
        panel.style.cssText = 'position:fixed;top:15%;left:20%;width:320px;max-height:80vh;overflow-y:auto;z-index:9999;background:rgba(15,23,42,0.0);border-radius:12px;border:1px solid rgba(51,65,85,0.2);box-shadow:0 8px 32px rgba(0,0,0,0.5);direction:rtl;font-family:sans-serif;';
        
        document.body.appendChild(panel);
        makeDraggable(panel, document.getElementById('aip-header'));
        
        // ربط الأحداث
        document.getElementById('aip-toggle').addEventListener('click', function() { isRunning ? stopScan() : startScan(); });
        document.getElementById('aip-settings-btn').addEventListener('click', openSettingsDialog);
        document.getElementById('aip-minimize').addEventListener('click', function() {
            var body = document.getElementById('aip-body');
            isPanelMinimized = !isPanelMinimized;
            body.style.display = isPanelMinimized ? 'none' : 'block';
            this.textContent = isPanelMinimized ? '+' : '−';
            CFG.PANEL_MINIMIZED = isPanelMinimized; saveSettings(CFG);
        });
        document.getElementById('aip-mark-call').addEventListener('click', function() { markManual('CALL'); });
        document.getElementById('aip-mark-put').addEventListener('click', function() { markManual('PUT'); });
        document.getElementById('aip-reset-signal').addEventListener('click', resetSignal);
        document.getElementById('aip-export-log').addEventListener('click', exportCsv);
        document.getElementById('aip-export-candles').addEventListener('click', exportCandlesCsv);
        
        if (isPanelMinimized) { document.getElementById('aip-body').style.display = 'none'; document.getElementById('aip-minimize').textContent = '+'; }
        updateToggleButton();
        updateRiskPanel();
        initializeVisualScanCanvas();
        logi('تم حقن اللوحة الشفافة');
    }

    // ===================================================================
    // 12. نافذة الإعدادات
    // ===================================================================
    function openSettingsDialog() {
        var dlg = document.createElement('div');
        dlg.id = 'aip-settings-dialog';
        dlg.style.cssText = 'position:fixed;top:50%;left:50%;transform:translate(-50%,-50%);z-index:10000;background:#1e293b;border-radius:12px;padding:20px;color:#cbd5e1;min-width:400px;max-width:90vw;max-height:80vh;overflow-y:auto;border:1px solid #334155;box-shadow:0 16px 64px rgba(0,0,0,0.9);direction:rtl;';
        var fields = [];
        for (var key in DEFAULTS) {
            var val = CFG[key] !== undefined ? CFG[key] : DEFAULTS[key];
            var type = typeof DEFAULTS[key];
            var input = type === 'boolean' ? `<input type='checkbox' id='cfg-${key}' ${val ? 'checked' : ''} style='transform:scale(1.2);'>` : `<input type='${type === 'number' ? 'number' : 'text'}' id='cfg-${key}' value='${val}' style='background:#0f172a;border:1px solid #334155;border-radius:4px;padding:4px 8px;color:#fff;width:100%;'>`;
            fields.push(`<div style='display:flex;justify-content:space-between;align-items:center;padding:4px 0;gap:10px;'><span style='font-size:12px;'>${key}</span>${input}</div>`);
        }
        dlg.innerHTML = `<h3 style='margin:0 0 12px 0;color:#fff;'>⚙️ الإعدادات</h3>${fields.join('')}<div style='display:flex;gap:8px;margin-top:16px;'><button id='aip-save-settings' style='background:#00e5ff;border:none;border-radius:4px;padding:6px 20px;color:#0f172a;font-weight:bold;cursor:pointer;'>💾 حفظ</button><button id='aip-close-settings' style='background:#334155;border:none;border-radius:4px;padding:6px 20px;color:#fff;cursor:pointer;'>إغلاق</button><button id='aip-reset-settings' style='background:#ef4444;border:none;border-radius:4px;padding:6px 20px;color:#fff;cursor:pointer;'>🔄 افتراضي</button></div>`;
        document.body.appendChild(dlg);
        document.getElementById('aip-close-settings').addEventListener('click', closeSettingsDialog);
        document.getElementById('aip-save-settings').addEventListener('click', function() {
            for (var key in DEFAULTS) {
                var el = document.getElementById('cfg-' + key);
                if (!el) continue;
                if (typeof DEFAULTS[key] === 'boolean') { CFG[key] = el.checked; }
                else if (typeof DEFAULTS[key] === 'number') { CFG[key] = parseFloat(el.value) || DEFAULTS[key]; }
                else { CFG[key] = el.value; }
            }
            saveSettings(CFG);
            closeSettingsDialog();
            logi('تم حفظ الإعدادات');
            if (isRunning) { stopScan(); startScan(); }
        });
        document.getElementById('aip-reset-settings').addEventListener('click', function() {
            if (confirm('هل تريد استعادة الإعدادات الافتراضية؟')) {
                for (var key in DEFAULTS) { CFG[key] = DEFAULTS[key]; }
                saveSettings(CFG);
                closeSettingsDialog();
                openSettingsDialog();
                if (isRunning) { stopScan(); startScan(); }
            }
        });
    }

    function closeSettingsDialog() {
        var dlg = document.getElementById('aip-settings-dialog');
        if (dlg) dlg.remove();
    }

    // ===================================================================
    // 13. بدء التشغيل
    // ===================================================================
    function init() {
        logi('بدء تشغيل AIP Pro v3.3 (شفافة + سعر ذكي)');
        injectPanel();
        if (CFG.SHOW_NOTIFICATIONS && Notification.permission === 'default') Notification.requestPermission();
        setTimeout(function() { startScan(); }, 3000);
    }

    window.addEventListener('load', init);

})();
