import React, { useState, useEffect, useMemo, useRef } from 'react';
import {
  ResponsiveContainer, LineChart, Line, XAxis, YAxis, CartesianGrid, Tooltip, Legend,
  PieChart, Pie, Cell,
} from 'recharts';
import {
  LayoutDashboard, TrendingUp, TrendingDown, Wallet, CreditCard, Receipt, Bot, Send,
  Upload, Plus, Trash2, Pencil, X, Loader2, Search, Download, Sparkles,
  AlertCircle, Landmark, PiggyBank, ArrowUpRight, ArrowDownRight, FileUp, RotateCcw,
  Banknote, Home,
} from 'lucide-react';
import Papa from 'papaparse';

/* ========================================================================
   CONSTANTS
   ======================================================================== */

const EXPENSE_SOURCES = ['PNC', 'Chase Sapphire Reserve', 'Chase Sapphire Preferred', 'American Express', 'Discover', 'Other'];

const CATEGORIES = [
  { key: 'Housing', color: '#5B7DB1' },
  { key: 'Groceries', color: '#7FA88A' },
  { key: 'Dining & Restaurants', color: '#C97B95' },
  { key: 'Transportation', color: '#8A9A5B' },
  { key: 'Travel', color: '#3E8E8E' },
  { key: 'Utilities & Bills', color: '#6E7A8A' },
  { key: 'Insurance', color: '#8E4B5A' },
  { key: 'Healthcare', color: '#A8553A' },
  { key: 'Shopping', color: '#D9A441' },
  { key: 'Subscriptions', color: '#8B7BB8' },
  { key: 'Entertainment', color: '#D4B96A' },
  { key: 'Personal Care', color: '#B8954F' },
  { key: 'Education', color: '#5B8AA6' },
  { key: 'Gifts & Donations', color: '#C2785C' },
  { key: 'Fees & Charges', color: '#7A4F4F' },
  { key: 'Uncategorized', color: '#5C6470' },
];
const CATEGORY_COLOR = Object.fromEntries(CATEGORIES.map(c => [c.key, c.color]));
const CATEGORY_KEYS = CATEGORIES.map(c => c.key);

const CATEGORY_KEYWORDS = {
  'Groceries': ['whole foods', 'trader joe', 'kroger', 'safeway', 'aldi', 'publix', 'wegmans', 'giant eagle', 'stop & shop', 'heinen', 'market district'],
  'Dining & Restaurants': ['starbucks', 'mcdonald', 'chipotle', 'restaurant', 'doordash', 'grubhub', 'uber eats', 'ubereats', 'cafe', 'pizza', "chick-fil-a", 'panera', 'wendy', 'dunkin', 'taco bell'],
  'Transportation': ['uber', 'lyft', 'shell oil', 'exxon', 'chevron', ' bp #', 'speedway', 'parking', 'metro transit', 'dmv', 'car wash'],
  'Travel': ['airlines', 'delta air', 'united air', 'american air', 'southwest', 'marriott', 'hilton', 'airbnb', 'expedia', 'hotel', 'jetblue'],
  'Utilities & Bills': ['electric', 'water dept', 'energy co', 'comcast', 'xfinity', 'verizon', 'at&t', 'spectrum', 'national grid', 'gas company'],
  'Subscriptions': ['netflix', 'spotify', 'hulu', 'disney+', 'apple.com/bill', 'amazon prime', 'youtube premium', 'icloud', 'adobe'],
  'Insurance': ['geico', 'progressive', 'state farm', 'allstate', 'liberty mutual', 'insurance'],
  'Healthcare': ['pharmacy', 'cvs', 'walgreens', 'medical', 'hospital', 'dental', 'urgent care', 'rite aid'],
  'Shopping': ['amazon', 'target', 'walmart', 'best buy', 'ebay', 'etsy', 'nike', 'macy'],
  'Entertainment': ['movie', 'cinema', 'theater', 'ticketmaster', 'steam', 'playstation', 'xbox', 'amc theatres'],
  'Personal Care': ['salon', 'barber', 'spa', 'sephora', 'ulta'],
  'Education': ['tuition', 'university', 'college', 'coursera', 'udemy'],
  'Gifts & Donations': ['donation', 'charity', 'gofundme', 'red cross'],
  'Fees & Charges': [' fee', 'interest charge', 'atm fee', 'overdraft', 'service charge'],
};
const PAYMENT_KEYWORDS = ['payment thank you', 'autopay', 'online payment', 'internet payment', 'mobile payment', 'bill pay', 'direct deposit', 'payroll', 'transfer to', 'transfer from'];

const DATE_HEADER_HINTS = ['date', 'transaction date', 'trans date', 'trans. date', 'posted date', 'post date'];
const DESC_HEADER_HINTS = ['description', 'payee', 'merchant', 'merchant name', 'memo', 'details'];
const AMOUNT_HEADER_HINTS = ['amount', 'transaction amount', 'debit', 'amount (usd)', 'amt'];

const DEFAULT_INVESTMENTS = [
  { id: 'fidelity', name: 'Fidelity Brokerage', type: 'Brokerage', balance: 27522.27, lastUpdated: '2026-06-30' },
  { id: 'coinbase', name: 'Coinbase', type: 'Crypto', balance: 11406.6, lastUpdated: '2026-06-30' },
  { id: 'trowe401k', name: 'T. Rowe Price 401(k)', type: '401(k)', balance: 86588.29, lastUpdated: '2026-06-30' },
  { id: 'principal401k', name: 'Principal 401(k) (SEI)', type: '401(k)', balance: 10533.17, lastUpdated: '2026-06-30' },
  { id: 'principalbdo401k', name: 'Principal 401(k) (BDO)', type: '401(k)', balance: 12857.89, lastUpdated: '2026-06-30' },
  { id: 'homevalue', name: 'Home (Purchase Price)', type: 'Real Estate', balance: 345000 },
  { id: 'voya401k', name: 'Voya 401(k)', type: '401(k)', balance: 10654.7, lastUpdated: '2026-06-30' },
  { id: 'taylorEyeCare401k', name: "Taylor's 401(k) (EyeCare)", type: '401(k)', balance: 43677.85, lastUpdated: '2026-06-30' },
  { id: 'pncbank', name: 'PNC Bank Accounts', type: 'Cash', balance: 19000, lastUpdated: '2026-06-30' },
];
const DEFAULT_LIABILITIES = [
  { id: 'vwloan', name: 'VW Car Loan (2022 Tiguan)', type: 'Auto Loan', balance: 13851.61, originalAmount: 25986, interestRate: '6.54', lastUpdated: '2026-06-30' },
  { id: 'taylorloan1', name: 'Taylor Loan 1', type: 'Student Loan', balance: 4097.21, originalAmount: 5532.17, interestRate: '4.45', lastUpdated: '2026-06-30' },
  { id: 'taylorloan3', name: 'Taylor Loan 3', type: 'Student Loan', balance: 45927.06, originalAmount: 47844.88, interestRate: '4.30', lastUpdated: '2026-06-30' },
  { id: 'connorloan1', name: 'Connor Loan 1', type: 'Student Loan', balance: 15346.18, originalAmount: 17980.69, interestRate: '4.05', lastUpdated: '2026-06-30' },
  { id: 'connorloan2', name: 'Connor Loan 2', type: 'Student Loan', balance: 15917.69, originalAmount: 18650.17, interestRate: '4.05', lastUpdated: '2026-06-30' },
  { id: 'connorloan3', name: 'Connor Loan 3', type: 'Student Loan', balance: 7277.4, originalAmount: 8458.01, interestRate: '5.03', lastUpdated: '2026-06-30' },
  { id: 'mortgage', name: 'Home Mortgage', type: 'Mortgage', balance: 321888.51, originalAmount: 345000, interestRate: '6.25', lastUpdated: '2026-06-30' },
];

// Quarterly balance history sourced from the user's uploaded net worth tracker (Net_Worth_Upload.xlsx)
const INVESTMENT_HISTORY_SEED = {
  voya401k: [{ date: "2022-12-31", value: 6428.51 }, { date: "2023-03-31", value: 6924.93 }, { date: "2023-06-30", value: 6790.17 }, { date: "2023-09-30", value: 6492.35 }, { date: "2023-12-31", value: 7257.2 }, { date: "2024-03-31", value: 7887.69 }, { date: "2024-06-30", value: 8068.45 }, { date: "2024-09-30", value: 8514.67 }, { date: "2024-12-31", value: 8708.69 }, { date: "2025-03-31", value: 8708.69 }, { date: "2025-06-30", value: 9021.23 }, { date: "2025-09-30", value: 9626.21 }, { date: "2025-12-31", value: 9967.19 }, { date: "2026-03-31", value: 9488.95 }, { date: "2026-06-30", value: 10654.7 }],
  principal401k: [{ date: "2022-12-31", value: 5948.77 }, { date: "2023-03-31", value: 6196.78 }, { date: "2023-06-30", value: 6504.22 }, { date: "2023-09-30", value: 6280.22 }, { date: "2023-12-31", value: 7000.8 }, { date: "2024-03-31", value: 7504.69 }, { date: "2024-06-30", value: 7473.15 }, { date: "2024-09-30", value: 8074.43 }, { date: "2024-12-31", value: 8127.32 }, { date: "2025-03-31", value: 7820.47 }, { date: "2025-06-30", value: 8604.19 }, { date: "2025-09-30", value: 9191.61 }, { date: "2025-12-31", value: 9494.1 }, { date: "2026-03-31", value: 9426.68 }, { date: "2026-06-30", value: 10533.17 }],
  principalbdo401k: [{ date: "2024-09-30", value: 0.0 }, { date: "2024-12-31", value: 2916.67 }, { date: "2025-03-31", value: 2916.67 }, { date: "2025-06-30", value: 2916.67 }, { date: "2025-09-30", value: 12857.89 }, { date: "2025-12-31", value: 12857.89 }, { date: "2026-03-31", value: 12857.89 }, { date: "2026-06-30", value: 12857.89 }],
  trowe401k: [{ date: "2021-09-30", value: 258.31 }, { date: "2021-12-31", value: 1931.38 }, { date: "2022-03-31", value: 3354.0 }, { date: "2022-06-30", value: 4692.91 }, { date: "2022-09-30", value: 6825.64 }, { date: "2022-12-31", value: 10358.8 }, { date: "2023-03-31", value: 13274.53 }, { date: "2023-06-30", value: 14080.61 }, { date: "2023-09-30", value: 15083.19 }, { date: "2023-12-31", value: 19033.07 }, { date: "2024-03-31", value: 22768.42 }, { date: "2024-06-30", value: 25710.11 }, { date: "2024-09-30", value: 30412.37 }, { date: "2024-12-31", value: 32627.4 }, { date: "2025-03-31", value: 38000.0 }, { date: "2025-06-30", value: 49222.65 }, { date: "2025-09-30", value: 58366.85 }, { date: "2025-12-31", value: 68202.81 }, { date: "2026-03-31", value: 73964.63 }, { date: "2026-06-30", value: 86588.29 }],
  taylorEyeCare401k: [{ date: "2024-12-31", value: 0.0 }, { date: "2025-03-31", value: 6000.0 }, { date: "2025-06-30", value: 12000.0 }, { date: "2025-09-30", value: 18000.0 }, { date: "2025-12-31", value: 32314.62 }, { date: "2026-03-31", value: 38314.62 }, { date: "2026-06-30", value: 43677.85 }],
  coinbase: [{ date: "2024-09-30", value: 9219.82 }, { date: "2024-12-31", value: 10137.63 }, { date: "2025-03-31", value: 11342.48 }, { date: "2025-06-30", value: 16484.22 }, { date: "2025-09-30", value: 18419.43 }, { date: "2025-12-31", value: 15201.12 }, { date: "2026-03-31", value: 11859.98 }, { date: "2026-06-30", value: 11406.6 }],
  fidelity: [{ date: "2024-09-30", value: 0.0 }, { date: "2024-12-31", value: 1742.13 }, { date: "2025-03-31", value: 1591.93 }, { date: "2025-06-30", value: 1832.02 }, { date: "2025-09-30", value: 20860.36 }, { date: "2025-12-31", value: 23220.28 }, { date: "2026-03-31", value: 23427.65 }, { date: "2026-06-30", value: 27522.27 }],
  pncbank: [{ date: "2024-09-30", value: 25270.5 }, { date: "2024-12-31", value: 25345.8 }, { date: "2025-03-31", value: 25345.8 }, { date: "2025-06-30", value: 25641.73 }, { date: "2025-09-30", value: 10000.0 }, { date: "2025-12-31", value: 9000.0 }, { date: "2026-03-31", value: 18328.84 }, { date: "2026-06-30", value: 19000.0 }],
  homevalue: [{ date: "2024-04-30", value: 345000 }],
};
const LIABILITY_HISTORY_SEED = {
  vwloan: [{ date: "2024-09-30", value: 25986.0 }, { date: "2024-12-31", value: 24147.05 }, { date: "2025-03-31", value: 19589.77 }, { date: "2025-06-30", value: 17980.69 }, { date: "2025-09-30", value: 17166.05 }, { date: "2025-12-31", value: 15920.99 }, { date: "2026-03-31", value: 14527.87 }, { date: "2026-06-30", value: 13851.61 }],
  taylorloan1: [{ date: "2024-09-30", value: 5532.17 }, { date: "2024-12-31", value: 5532.17 }, { date: "2025-03-31", value: 5532.17 }, { date: "2025-06-30", value: 5532.17 }, { date: "2025-09-30", value: 5571.7 }, { date: "2025-12-31", value: 5303.49 }, { date: "2026-03-31", value: 4330.49 }, { date: "2026-06-30", value: 4097.21 }],
  taylorloan3: [{ date: "2024-09-30", value: 47844.88 }, { date: "2024-12-31", value: 47844.88 }, { date: "2025-03-31", value: 47844.88 }, { date: "2025-06-30", value: 47844.88 }, { date: "2025-09-30", value: 48172.48 }, { date: "2025-12-31", value: 46850.74 }, { date: "2026-03-31", value: 45998.86 }, { date: "2026-06-30", value: 45927.06 }],
  connorloan1: [{ date: "2024-09-30", value: 17980.69 }, { date: "2024-12-31", value: 17464.5 }, { date: "2025-03-31", value: 17240.87 }, { date: "2025-06-30", value: 16671.46 }, { date: "2025-09-30", value: 16375.56 }, { date: "2025-12-31", value: 15891.39 }, { date: "2026-03-31", value: 15490.87 }, { date: "2026-06-30", value: 15346.18 }],
  connorloan2: [{ date: "2024-09-30", value: 18650.17 }, { date: "2024-12-31", value: 18116.78 }, { date: "2025-03-31", value: 17882.83 }, { date: "2025-06-30", value: 17292.26 }, { date: "2025-09-30", value: 16985.36 }, { date: "2025-12-31", value: 16483.17 }, { date: "2026-03-31", value: 16067.67 }, { date: "2026-06-30", value: 15917.69 }],
  connorloan3: [{ date: "2024-09-30", value: 8458.01 }, { date: "2024-12-31", value: 8232.65 }, { date: "2025-03-31", value: 8138.44 }, { date: "2025-06-30", value: 7881.27 }, { date: "2025-09-30", value: 7746.18 }, { date: "2025-12-31", value: 7519.93 }, { date: "2026-03-31", value: 7342.94 }, { date: "2026-06-30", value: 7277.4 }],
  mortgage: [{ date: "2024-04-30", value: 330000 }, { date: "2024-09-30", value: 328818.0 }, { date: "2024-12-31", value: 328120.3 }, { date: "2025-03-31", value: 327060.18 }, { date: "2025-06-30", value: 325256.18 }, { date: "2025-09-30", value: 324889.72 }, { date: "2025-12-31", value: 323778.86 }, { date: "2026-03-31", value: 322650.55 }, { date: "2026-06-30", value: 321888.51 }],
};
function seedHistoryFor(accounts, seedMap) {
  const out = [];
  accounts.forEach(a => {
    const points = seedMap[a.id];
    if (points && points.length) {
      points.forEach(p => out.push({ id: uid(), accountId: a.id, date: p.date, value: p.value }));
    } else {
      out.push({ id: uid(), accountId: a.id, date: isoToday(), value: a.balance });
    }
  });
  return out;
}
const INVESTMENT_TYPES = ['Brokerage', 'Crypto', '401(k)', 'IRA', 'ESOP', 'Cash', 'Real Estate', 'Other'];
const LIABILITY_TYPES = ['Student Loan', 'Auto Loan', 'Mortgage', 'Credit Card', 'Personal Loan', 'Other'];

const ACCOUNT_ICONS = {
  'Brokerage': PiggyBank, 'Crypto': Banknote, '401(k)': Landmark, 'IRA': Landmark,
  'ESOP': Landmark, 'Cash': Wallet, 'Real Estate': Home, 'Other': Wallet,
  'Student Loan': Receipt, 'Auto Loan': CreditCard, 'Mortgage': Landmark,
  'Credit Card': CreditCard, 'Personal Loan': Receipt,
};

const SUGGESTED_QUESTIONS = [
  "How are my expenses trending this month?",
  "What's my net worth and how has it changed?",
  "Which category am I overspending in?",
  "How should I prioritize paying down my loans?",
  "Am I diversified across my investment accounts?",
];

/* ========================================================================
   UTILITIES
   ======================================================================== */

const uid = () => Math.random().toString(36).slice(2, 10) + Date.now().toString(36);
const isoToday = () => new Date().toISOString().slice(0, 10);
const MONTHS = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'];

function fmtDateShort(iso) {
  if (!iso) return '';
  const [y, m, d] = iso.split('-').map(Number);
  if (!y || !m || !d) return iso;
  return `${MONTHS[m - 1]} ${d}, ${String(y).slice(2)}`;
}
function fmtMonthShort(iso) {
  const [y, m] = iso.split('-').map(Number);
  if (!y || !m) return iso;
  return `${MONTHS[m - 1]} '${String(y).slice(2)}`;
}
function fmtCurrency(n, cents) {
  if (n == null || isNaN(n)) n = 0;
  const sign = n < 0 ? '-' : '';
  return sign + '$' + Math.abs(n).toLocaleString('en-US', { minimumFractionDigits: cents ? 2 : 0, maximumFractionDigits: cents ? 2 : 0 });
}
function fmtPct(n) {
  if (n == null || isNaN(n) || !isFinite(n)) return '—';
  const sign = n > 0 ? '+' : '';
  return sign + n.toFixed(1) + '%';
}

async function loadData(key, fallback) {
  try {
    if (!window.storage) return fallback;
    const res = await window.storage.get(key, false);
    if (!res || res.value == null) return fallback;
    return JSON.parse(res.value);
  } catch (e) { return fallback; }
}
async function saveData(key, value) {
  try {
    if (!window.storage) return;
    await window.storage.set(key, JSON.stringify(value), false);
  } catch (e) { /* best-effort persistence */ }
}

function parseAmount(raw) {
  if (raw == null) return 0;
  let s = String(raw).trim();
  if (!s) return 0;
  let neg = false;
  if (s.startsWith('(') && s.endsWith(')')) { neg = true; s = s.slice(1, -1); }
  if (s.startsWith('-')) neg = true;
  s = s.replace(/[^0-9.]/g, '');
  let n = parseFloat(s);
  if (isNaN(n)) n = 0;
  if (neg) n = -n;
  return n;
}
function normalizeDate(raw) {
  if (!raw) return isoToday();
  const s = String(raw).trim();
  if (/^\d{4}-\d{2}-\d{2}/.test(s)) return s.slice(0, 10);
  const d = new Date(s);
  if (!isNaN(d.getTime())) {
    const y = d.getFullYear(), m = String(d.getMonth() + 1).padStart(2, '0'), day = String(d.getDate()).padStart(2, '0');
    return `${y}-${m}-${day}`;
  }
  return isoToday();
}
function guessCategory(description) {
  const d = (description || '').toLowerCase();
  for (const [cat, keywords] of Object.entries(CATEGORY_KEYWORDS)) {
    if (keywords.some(k => d.includes(k))) return cat;
  }
  return 'Uncategorized';
}
function isPaymentLike(description) {
  const d = (description || '').toLowerCase();
  return PAYMENT_KEYWORDS.some(k => d.includes(k));
}
function guessColumn(headers, hints) {
  const lower = headers.map(h => h.toLowerCase().trim());
  for (const hint of hints) {
    const idx = lower.indexOf(hint);
    if (idx !== -1) return headers[idx];
  }
  for (const hint of hints) {
    const idx = lower.findIndex(h => h.includes(hint));
    if (idx !== -1) return headers[idx];
  }
  return headers[0] || '';
}
function dedupeKey(exp) {
  return `${exp.date}|${(exp.description || '').trim().toLowerCase()}|${exp.amount.toFixed(2)}|${exp.source}`;
}
function buildSeries(accounts, history) {
  if (!accounts.length) return [];
  const byAccount = {};
  accounts.forEach(a => {
    byAccount[a.id] = history.filter(h => h.accountId === a.id).sort((x, y) => x.date.localeCompare(y.date));
  });
  const dateSet = new Set();
  Object.values(byAccount).forEach(arr => arr.forEach(p => dateSet.add(p.date)));
  const dates = Array.from(dateSet).sort();
  const ptr = {}; const last = {};
  accounts.forEach(a => { ptr[a.id] = -1; last[a.id] = undefined; });
  return dates.map(date => {
    const point = { date };
    let total = 0;
    accounts.forEach(a => {
      const arr = byAccount[a.id];
      while (ptr[a.id] + 1 < arr.length && arr[ptr[a.id] + 1].date <= date) {
        ptr[a.id]++; last[a.id] = arr[ptr[a.id]].value;
      }
      if (last[a.id] !== undefined) { point[a.id] = last[a.id]; total += last[a.id]; }
    });
    point.total = total;
    return point;
  });
}
function buildNetWorthSeries(investments, investmentHistory, liabilities, liabilityHistory) {
  const assetSeries = buildSeries(investments, investmentHistory);
  const liabSeries = buildSeries(liabilities, liabilityHistory);
  const dates = Array.from(new Set([...assetSeries.map(d => d.date), ...liabSeries.map(d => d.date)])).sort();
  let ai = -1, li = -1, aLast = 0, lLast = 0;
  return dates.map(date => {
    while (ai + 1 < assetSeries.length && assetSeries[ai + 1].date <= date) { ai++; aLast = assetSeries[ai].total; }
    while (li + 1 < liabSeries.length && liabSeries[li + 1].date <= date) { li++; lLast = liabSeries[li].total; }
    return { date, netWorth: aLast - lLast, assets: aLast, liabilities: lLast };
  });
}
function inRange(dateIso, range) {
  if (range === 'all') return true;
  const d = new Date(dateIso);
  const now = new Date();
  if (range === 'month') return d.getFullYear() === now.getFullYear() && d.getMonth() === now.getMonth();
  if (range === 'last30') { const c = new Date(now); c.setDate(c.getDate() - 30); return d >= c; }
  if (range === 'last90') { const c = new Date(now); c.setDate(c.getDate() - 90); return d >= c; }
  if (range === 'ytd') return d.getFullYear() === now.getFullYear();
  return true;
}
const PALETTE = ['#3FA67D', '#5B7DB1', '#C2785C', '#D9A441', '#8B7BB8', '#3E8E8E', '#C97B95'];

/* ========================================================================
   STYLES
   ======================================================================== */
const STYLES = `
.pf-app{
  --ink:#0F1419; --surface:#171F2A; --surface-2:#1D2733; --surface-3:#24303F;
  --hairline:rgba(201,162,39,0.28); --hairline-soft:rgba(201,162,39,0.14);
  --brass:#C9A227; --brass-soft:rgba(201,162,39,0.14);
  --jade:#3FA67D; --jade-soft:rgba(63,166,125,0.14);
  --clay:#C2785C; --clay-soft:rgba(194,120,92,0.14);
  --text:#ECE7DC; --text-muted:#9AA1AE; --text-dim:#5C6470;
  --danger:#C2604F;
  font-family:'Inter',-apple-system,BlinkMacSystemFont,sans-serif;
  background:var(--ink); color:var(--text); min-height:100vh; line-height:1.45;
  -webkit-font-smoothing:antialiased;
}
.pf-app *{box-sizing:border-box;}
.pf-serif{ font-family:'Fraunces','Source Serif Pro',serif; }
.pf-mono{ font-family:'IBM Plex Mono','SF Mono',monospace; font-feature-settings:"tnum"; }
.pf-app ::-webkit-scrollbar{ width:8px; height:8px; }
.pf-app ::-webkit-scrollbar-thumb{ background:var(--surface-3); border-radius:4px; }
.pf-app ::-webkit-scrollbar-track{ background:transparent; }

.pf-header{
  position:sticky; top:0; z-index:20; background:rgba(15,20,25,0.92); backdrop-filter:blur(8px);
  border-bottom:1px solid var(--hairline-soft); padding:18px 28px 0 28px;
}
.pf-brand-row{ display:flex; align-items:baseline; justify-content:space-between; flex-wrap:wrap; gap:8px; max-width:1280px; margin:0 auto; }
.pf-brand{ display:flex; align-items:baseline; gap:12px; }
.pf-brand-mark{ font-size:22px; letter-spacing:0.08em; font-weight:600; }
.pf-brand-sub{ color:var(--text-dim); font-size:12.5px; letter-spacing:0.02em; }
.pf-export-row{ display:flex; gap:8px; }
.pf-nav{ display:flex; gap:4px; max-width:1280px; margin:14px auto 0; overflow-x:auto; }
.pf-nav-btn{
  display:flex; align-items:center; gap:7px; padding:10px 16px; border:none; background:none; color:var(--text-muted);
  font-size:13.5px; font-weight:500; cursor:pointer; border-bottom:2px solid transparent; white-space:nowrap;
  transition:color .15s, border-color .15s;
}
.pf-nav-btn:hover{ color:var(--text); }
.pf-nav-btn.active{ color:var(--brass); border-bottom-color:var(--brass); }
.pf-nav-btn svg{ width:15px; height:15px; }

.pf-main{ max-width:1280px; margin:0 auto; padding:28px 28px 80px; }
.pf-section-head{ display:flex; align-items:baseline; justify-content:space-between; margin-bottom:18px; flex-wrap:wrap; gap:10px; }
.pf-h1{ font-size:24px; font-weight:600; margin:0; }
.pf-eyebrow{ text-transform:uppercase; letter-spacing:0.12em; font-size:11px; color:var(--brass); font-weight:600; margin:0 0 4px; }
.pf-hairline{ height:1px; background:var(--hairline); margin:22px 0; border:none; }
.pf-text-muted{ color:var(--text-muted); font-size:13px; }

.pf-stat-grid{ display:grid; grid-template-columns:repeat(4,1fr); gap:14px; margin-bottom:22px; }
.pf-stat-card{ background:var(--surface); border:1px solid var(--hairline-soft); border-radius:10px; padding:18px 18px 16px; position:relative; }
.pf-stat-card::before{ content:''; position:absolute; top:0; left:18px; right:18px; height:1px; background:var(--hairline); }
.pf-stat-label{ text-transform:uppercase; letter-spacing:0.08em; font-size:10.5px; color:var(--text-dim); font-weight:600; margin-bottom:10px; }
.pf-stat-value{ font-size:26px; font-weight:600; }
.pf-stat-value.pf-mono{ font-weight:500; }
.pf-stat-delta{ display:flex; align-items:center; gap:4px; font-size:12px; margin-top:8px; }
.pf-stat-delta.up{ color:var(--jade); }
.pf-stat-delta.down{ color:var(--clay); }
.pf-stat-delta svg{ width:13px; height:13px; }

.pf-panel{ background:var(--surface); border:1px solid var(--hairline-soft); border-radius:10px; padding:20px 22px; margin-bottom:18px; }
.pf-panel-head{ display:flex; align-items:center; justify-content:space-between; margin-bottom:14px; flex-wrap:wrap; gap:10px; }
.pf-panel-title{ font-size:14px; font-weight:600; letter-spacing:0.01em; }

.pf-toggle-group{ display:inline-flex; background:var(--surface-2); border-radius:7px; padding:3px; gap:2px; }
.pf-toggle-btn{ border:none; background:none; color:var(--text-muted); font-size:12px; padding:6px 12px; border-radius:5px; cursor:pointer; font-weight:500; }
.pf-toggle-btn.active{ background:var(--surface-3); color:var(--text); }

.pf-btn{
  display:inline-flex; align-items:center; gap:6px; border-radius:7px; border:1px solid var(--hairline);
  background:var(--surface-2); color:var(--text); font-size:13px; font-weight:500; padding:9px 14px; cursor:pointer;
  transition:background .15s, border-color .15s;
}
.pf-btn svg{ width:14px; height:14px; }
.pf-btn:hover{ background:var(--surface-3); }
.pf-btn.primary{ background:var(--brass); color:#1A1408; border-color:var(--brass); font-weight:600; }
.pf-btn.primary:hover{ background:#DBB439; }
.pf-btn.danger{ background:transparent; color:var(--danger); border-color:rgba(194,96,79,0.4); }
.pf-btn.danger:hover{ background:rgba(194,96,79,0.1); }
.pf-btn.ghost{ background:transparent; border-color:transparent; }
.pf-btn.ghost:hover{ background:var(--surface-2); }
.pf-btn.small{ padding:6px 10px; font-size:12px; }
.pf-btn:disabled{ opacity:0.5; cursor:not-allowed; }
.pf-icon-btn{ display:inline-flex; align-items:center; justify-content:center; width:30px; height:30px; border-radius:6px; border:1px solid transparent; background:transparent; color:var(--text-muted); cursor:pointer; }
.pf-icon-btn:hover{ background:var(--surface-2); color:var(--text); }
.pf-icon-btn svg{ width:15px; height:15px; }

.pf-account-grid{ display:grid; grid-template-columns:repeat(auto-fill,minmax(230px,1fr)); gap:12px; }
.pf-account-card{ background:var(--surface-2); border:1px solid var(--hairline-soft); border-radius:9px; padding:15px 16px; display:flex; flex-direction:column; gap:6px; }
.pf-account-top{ display:flex; align-items:flex-start; justify-content:space-between; gap:6px; }
.pf-account-icon{ width:30px; height:30px; border-radius:7px; display:flex; align-items:center; justify-content:center; background:var(--brass-soft); color:var(--brass); flex-shrink:0; }
.pf-account-icon svg{ width:15px; height:15px; }
.pf-account-name{ font-size:13.5px; font-weight:600; }
.pf-account-type{ font-size:11px; color:var(--text-dim); text-transform:uppercase; letter-spacing:0.04em; }
.pf-account-balance{ font-size:20px; font-weight:600; margin-top:4px; }
.pf-account-updated{ font-size:11px; color:var(--text-dim); }
.pf-progress-bar{ height:5px; background:var(--surface-3); border-radius:3px; overflow:hidden; margin-top:6px; }
.pf-progress-fill{ height:100%; border-radius:3px; }
.pf-account-actions{ display:flex; gap:6px; margin-top:8px; }

.pf-table-wrap{ overflow-x:auto; }
.pf-table{ width:100%; border-collapse:collapse; font-size:13px; }
.pf-table thead th{ text-align:left; font-size:11px; text-transform:uppercase; letter-spacing:0.06em; color:var(--text-dim); font-weight:600; padding:0 10px 10px; border-bottom:1px solid var(--hairline); white-space:nowrap; }
.pf-table tbody td{ padding:11px 10px; border-bottom:1px solid rgba(255,255,255,0.045); vertical-align:middle; }
.pf-table tbody tr:hover{ background:rgba(255,255,255,0.02); }
.pf-table td.num{ text-align:right; font-family:'IBM Plex Mono',monospace; }

.pf-badge{ display:inline-flex; align-items:center; font-size:11.5px; font-weight:500; padding:3px 9px; border-radius:20px; border:1px solid; white-space:nowrap; }
.pf-source-tag{ font-size:10.5px; color:var(--text-dim); border:1px solid var(--hairline-soft); padding:2px 7px; border-radius:4px; white-space:nowrap; }
.pf-excluded-tag{ font-size:10px; color:var(--text-dim); font-style:italic; }

.pf-filter-bar{ display:flex; gap:8px; flex-wrap:wrap; align-items:center; margin-bottom:16px; }
.pf-filter-chip{ border:1px solid var(--hairline-soft); background:var(--surface-2); color:var(--text-muted); font-size:12px; padding:6px 12px; border-radius:20px; cursor:pointer; font-weight:500; }
.pf-filter-chip.active{ background:var(--brass-soft); color:var(--brass); border-color:var(--brass); }
.pf-search-wrap{ position:relative; flex:1; min-width:180px; max-width:280px; }
.pf-search-wrap svg{ position:absolute; left:10px; top:50%; transform:translateY(-50%); width:14px; height:14px; color:var(--text-dim); }
.pf-search-wrap input{ padding-left:32px; width:100%; }

.pf-input, .pf-select, textarea.pf-input{
  background:var(--surface-2); border:1px solid var(--hairline-soft); color:var(--text); border-radius:6px; padding:9px 11px; font-size:13px; font-family:inherit; width:100%;
}
.pf-input:focus, .pf-select:focus, textarea.pf-input:focus{ outline:none; border-color:var(--brass); }
.pf-field{ display:flex; flex-direction:column; gap:5px; }
.pf-field label{ font-size:11.5px; color:var(--text-muted); font-weight:500; }
.pf-form-grid{ display:grid; grid-template-columns:1fr 1fr; gap:12px; }
.pf-form-grid.cols-3{ grid-template-columns:1fr 1fr 1fr; }

.pf-empty{ text-align:center; padding:48px 20px; color:var(--text-dim); }
.pf-empty svg{ width:30px; height:30px; margin-bottom:10px; opacity:0.5; }

.pf-modal-overlay{ position:fixed; inset:0; background:rgba(8,10,13,0.7); display:flex; align-items:center; justify-content:center; z-index:100; padding:20px; }
.pf-modal{ background:var(--surface); border:1px solid var(--hairline); border-radius:12px; max-width:520px; width:100%; max-height:88vh; overflow-y:auto; }
.pf-modal-head{ display:flex; align-items:center; justify-content:space-between; padding:18px 22px; border-bottom:1px solid var(--hairline-soft); }
.pf-modal-title{ font-size:15px; font-weight:600; }
.pf-modal-body{ padding:20px 22px; display:flex; flex-direction:column; gap:14px; }
.pf-modal-foot{ display:flex; justify-content:flex-end; gap:8px; padding:16px 22px; border-top:1px solid var(--hairline-soft); }
.pf-stepper{ display:flex; gap:6px; font-size:11px; color:var(--text-dim); margin-bottom:4px; }
.pf-stepper .on{ color:var(--brass); font-weight:600; }

.pf-preview-table{ max-height:160px; overflow:auto; border:1px solid var(--hairline-soft); border-radius:6px; }
.pf-preview-table table{ width:100%; font-size:11.5px; border-collapse:collapse; }
.pf-preview-table th, .pf-preview-table td{ padding:6px 8px; border-bottom:1px solid rgba(255,255,255,0.04); white-space:nowrap; text-align:left; }
.pf-preview-table th{ position:sticky; top:0; background:var(--surface-2); color:var(--text-dim); }
.pf-dropzone{ border:1.5px dashed var(--hairline); border-radius:8px; padding:26px; text-align:center; cursor:pointer; color:var(--text-muted); transition:border-color .15s, background .15s; }
.pf-dropzone:hover{ border-color:var(--brass); background:var(--brass-soft); }
.pf-dropzone svg{ width:22px; height:22px; margin-bottom:8px; color:var(--brass); }

.pf-radio-row{ display:flex; gap:14px; }
.pf-radio-row label{ display:flex; align-items:center; gap:6px; font-size:12.5px; color:var(--text-muted); cursor:pointer; }

.pf-chat-shell{ display:flex; flex-direction:column; height:600px; background:var(--surface); border:1px solid var(--hairline-soft); border-radius:12px; overflow:hidden; }
.pf-chat-head{ display:flex; align-items:center; gap:12px; padding:16px 20px; border-bottom:1px solid var(--hairline-soft); }
.pf-advisor-avatar{ width:38px; height:38px; border-radius:50%; background:var(--brass-soft); color:var(--brass); display:flex; align-items:center; justify-content:center; flex-shrink:0; }
.pf-advisor-avatar svg{ width:19px; height:19px; }
.pf-chat-messages{ flex:1; overflow-y:auto; padding:20px; display:flex; flex-direction:column; gap:14px; }
.pf-msg{ max-width:78%; padding:11px 14px; border-radius:10px; font-size:13.5px; white-space:pre-wrap; line-height:1.55; }
.pf-msg.user{ align-self:flex-end; background:var(--brass-soft); color:var(--text); border:1px solid rgba(201,162,39,0.25); }
.pf-msg.assistant{ align-self:flex-start; background:var(--surface-2); border:1px solid var(--hairline-soft); }
.pf-msg.assistant.loading{ display:flex; align-items:center; gap:8px; color:var(--text-muted); }
.pf-chip-row{ display:flex; flex-wrap:wrap; gap:8px; padding:0 20px 16px; }
.pf-suggestion-chip{ border:1px solid var(--hairline-soft); background:var(--surface-2); color:var(--text-muted); font-size:12px; padding:8px 13px; border-radius:18px; cursor:pointer; text-align:left; }
.pf-suggestion-chip:hover{ border-color:var(--brass); color:var(--text); }
.pf-chat-input-row{ display:flex; gap:10px; padding:14px 16px; border-top:1px solid var(--hairline-soft); }
.pf-chat-input-row textarea{ flex:1; resize:none; min-height:42px; max-height:120px; }
.pf-disclaimer{ font-size:11px; color:var(--text-dim); padding:0 20px 14px; }

.pf-spin{ animation:pf-spin 0.9s linear infinite; }
@keyframes pf-spin{ from{transform:rotate(0deg);} to{transform:rotate(360deg);} }

.pf-loading-screen{ display:flex; flex-direction:column; align-items:center; justify-content:center; height:60vh; color:var(--text-dim); gap:10px; }

@media (max-width: 900px){
  .pf-stat-grid{ grid-template-columns:repeat(2,1fr); }
  .pf-form-grid, .pf-form-grid.cols-3{ grid-template-columns:1fr; }
}
@media (max-width: 600px){
  .pf-header{ padding:14px 16px 0; }
  .pf-main{ padding:18px 16px 70px; }
  .pf-stat-grid{ grid-template-columns:1fr 1fr; gap:10px; }
  .pf-msg{ max-width:90%; }
}
`;

/* ========================================================================
   SMALL REUSABLE COMPONENTS
   ======================================================================== */

function StatCard({ label, value, sub, delta, deltaDir, mono }) {
  return (
    <div className="pf-stat-card">
      <div className="pf-stat-label">{label}</div>
      <div className={`pf-stat-value ${mono ? 'pf-mono' : ''}`}>{value}</div>
      {sub && <div className="pf-text-muted" style={{ marginTop: 6 }}>{sub}</div>}
      {delta && (
        <div className={`pf-stat-delta ${deltaDir}`}>
          {deltaDir === 'up' ? <ArrowUpRight /> : deltaDir === 'down' ? <ArrowDownRight /> : null}
          {delta}
        </div>
      )}
    </div>
  );
}

function CategoryBadge({ category }) {
  const color = CATEGORY_COLOR[category] || CATEGORY_COLOR['Uncategorized'];
  return (
    <span className="pf-badge" style={{ borderColor: color + '55', background: color + '1c', color }}>
      {category}
    </span>
  );
}

function Modal({ title, onClose, children, footer, width }) {
  return (
    <div className="pf-modal-overlay" onMouseDown={(e) => { if (e.target === e.currentTarget) onClose(); }}>
      <div className="pf-modal" style={width ? { maxWidth: width } : undefined}>
        <div className="pf-modal-head">
          <div className="pf-modal-title">{title}</div>
          <button className="pf-icon-btn" onClick={onClose}><X /></button>
        </div>
        <div className="pf-modal-body">{children}</div>
        {footer && <div className="pf-modal-foot">{footer}</div>}
      </div>
    </div>
  );
}

function ChartTooltipStyle() {
  return { background: 'var(--surface-2)', border: '1px solid var(--hairline)', borderRadius: 8, color: 'var(--text)', fontSize: 12.5, padding: '8px 11px' };
}

/* ========================================================================
   DASHBOARD VIEW
   ======================================================================== */

function DashboardView({ investments, liabilities, investmentHistory, liabilityHistory, expenses, onGoTab, onExport, onRestore }) {
  const totalAssets = investments.reduce((s, a) => s + (a.balance || 0), 0);
  const totalLiabilities = liabilities.reduce((s, a) => s + (a.balance || 0), 0);
  const netWorth = totalAssets - totalLiabilities;

  const netSeries = useMemo(() => buildNetWorthSeries(investments, investmentHistory, liabilities, liabilityHistory), [investments, investmentHistory, liabilities, liabilityHistory]);
  const firstNet = netSeries.length ? netSeries[0].netWorth : netWorth;
  const netChange = netSeries.length > 1 ? netWorth - firstNet : null;
  const netChangePct = netSeries.length > 1 && firstNet !== 0 ? (netChange / Math.abs(firstNet)) * 100 : null;

  const now = new Date();
  const monthExpenses = expenses.filter(e => !e.excluded && inRange(e.date, 'month')).reduce((s, e) => s + e.amount, 0);

  const catTotalsThisMonth = useMemo(() => {
    const map = {};
    expenses.filter(e => !e.excluded && inRange(e.date, 'month')).forEach(e => { map[e.category] = (map[e.category] || 0) + e.amount; });
    return Object.entries(map).sort((a, b) => b[1] - a[1]).slice(0, 5);
  }, [expenses]);

  const recent = useMemo(() => [...expenses].sort((a, b) => b.date.localeCompare(a.date)).slice(0, 6), [expenses]);

  return (
    <div>
      <div className="pf-section-head">
        <div>
          <p className="pf-eyebrow">Overview</p>
          <h1 className="pf-h1">Good day. Here's where things stand.</h1>
        </div>
        <div className="pf-export-row">
          <label className="pf-btn small">
            <FileUp /> Restore backup
            <input type="file" accept=".json" style={{ display: 'none' }} onChange={onRestore} />
          </label>
          <button className="pf-btn small" onClick={onExport}><Download /> Export backup</button>
        </div>
      </div>
      <p className="pf-text-muted" style={{ marginTop: -10, marginBottom: 18 }}>Your home value and mortgage are tracked separately on the Home tab and not included below.</p>

      <div className="pf-stat-grid">
        <StatCard label="Net Worth" value={fmtCurrency(netWorth)} mono
          delta={netChange != null ? `${fmtCurrency(Math.abs(netChange))} (${fmtPct(netChangePct)}) since you started tracking` : 'Add a balance update to start tracking trend'}
          deltaDir={netChange == null ? undefined : netChange >= 0 ? 'up' : 'down'} />
        <StatCard label="Total Assets" value={fmtCurrency(totalAssets)} mono sub={`${investments.length} accounts`} />
        <StatCard label="Total Liabilities" value={fmtCurrency(totalLiabilities)} mono sub={`${liabilities.length} accounts`} />
        <StatCard label="Spent This Month" value={fmtCurrency(monthExpenses)} mono sub={`${now.toLocaleString('en-US', { month: 'long' })} ${now.getFullYear()}`} />
      </div>

      <div className="pf-panel">
        <div className="pf-panel-head">
          <div className="pf-panel-title">Net worth over time</div>
          <span className="pf-text-muted">Assets minus liabilities</span>
        </div>
        {netSeries.length > 1 ? (
          <ResponsiveContainer width="100%" height={240}>
            <LineChart data={netSeries} margin={{ top: 5, right: 10, left: 0, bottom: 0 }}>
              <CartesianGrid strokeDasharray="3 3" stroke="rgba(255,255,255,0.06)" vertical={false} />
              <XAxis dataKey="date" tickFormatter={fmtMonthShort} stroke="var(--text-dim)" fontSize={11} tickLine={false} axisLine={false} />
              <YAxis tickFormatter={(v) => fmtCurrency(v)} stroke="var(--text-dim)" fontSize={11} tickLine={false} axisLine={false} width={70} />
              <Tooltip contentStyle={ChartTooltipStyle()} labelFormatter={fmtDateShort} formatter={(v) => fmtCurrency(v)} />
              <Line type="monotone" dataKey="netWorth" name="Net Worth" stroke="var(--brass)" strokeWidth={2.5} dot={false} connectNulls />
            </LineChart>
          </ResponsiveContainer>
        ) : (
          <div className="pf-empty"><TrendingUp /><div>Log a balance update on the Assets or Liabilities tab to begin charting your net worth trend.</div></div>
        )}
      </div>

      <div className="pf-form-grid" style={{ alignItems: 'start' }}>
        <div className="pf-panel" style={{ margin: 0 }}>
          <div className="pf-panel-head"><div className="pf-panel-title">Top categories this month</div></div>
          {catTotalsThisMonth.length === 0 ? (
            <div className="pf-text-muted">No expenses logged for this month yet.</div>
          ) : catTotalsThisMonth.map(([cat, amt]) => (
            <div key={cat} style={{ display: 'flex', alignItems: 'center', justifyContent: 'space-between', padding: '9px 0', borderBottom: '1px solid rgba(255,255,255,0.045)' }}>
              <CategoryBadge category={cat} />
              <span className="pf-mono" style={{ fontSize: 13.5 }}>{fmtCurrency(amt)}</span>
            </div>
          ))}
          <button className="pf-btn ghost small" style={{ marginTop: 12 }} onClick={() => onGoTab('expenses')}>View all expenses →</button>
        </div>

        <div className="pf-panel" style={{ margin: 0 }}>
          <div className="pf-panel-head"><div className="pf-panel-title">Recent transactions</div></div>
          {recent.length === 0 ? (
            <div className="pf-text-muted">Nothing imported yet. Head to the Expenses tab to upload a statement.</div>
          ) : recent.map(e => (
            <div key={e.id} style={{ display: 'flex', alignItems: 'center', justifyContent: 'space-between', padding: '9px 0', borderBottom: '1px solid rgba(255,255,255,0.045)', gap: 10 }}>
              <div style={{ overflow: 'hidden' }}>
                <div style={{ fontSize: 13, whiteSpace: 'nowrap', overflow: 'hidden', textOverflow: 'ellipsis' }}>{e.description}</div>
                <div className="pf-text-muted" style={{ fontSize: 11 }}>{fmtDateShort(e.date)} · {e.source}</div>
              </div>
              <span className="pf-mono" style={{ fontSize: 13.5, flexShrink: 0, color: e.excluded ? 'var(--text-dim)' : undefined }}>{fmtCurrency(e.amount)}</span>
            </div>
          ))}
        </div>
      </div>

      <div className="pf-panel" style={{ background: 'var(--brass-soft)', border: '1px solid rgba(201,162,39,0.3)', display: 'flex', alignItems: 'center', justifyContent: 'space-between', flexWrap: 'wrap', gap: 14 }}>
        <div style={{ display: 'flex', alignItems: 'center', gap: 12 }}>
          <div className="pf-advisor-avatar"><Bot /></div>
          <div>
            <div style={{ fontWeight: 600, fontSize: 14 }}>Have a question about your numbers?</div>
            <div className="pf-text-muted">Marcus has 50 years of experience and your full ledger in front of him.</div>
          </div>
        </div>
        <button className="pf-btn primary" onClick={() => onGoTab('advisor')}><Sparkles /> Ask the advisor</button>
      </div>
    </div>
  );
}

/* ========================================================================
   ACCOUNTS VIEW (shared shape for Assets + Liabilities)
   ======================================================================== */

function AccountsView({ isLiability, accounts, history, onOpenAddAccount, onOpenManage }) {
  const [chartMode, setChartMode] = useState('total');
  const series = useMemo(() => buildSeries(accounts, history), [accounts, history]);
  const total = accounts.reduce((s, a) => s + (a.balance || 0), 0);
  const first = series.length ? series[0].total : total;
  const change = series.length > 1 ? total - first : null;
  const changePct = series.length > 1 && first !== 0 ? (change / Math.abs(first)) * 100 : null;
  const goodDirection = isLiability ? (change != null && change < 0) : (change != null && change > 0);

  const lineColor = isLiability ? 'var(--clay)' : 'var(--jade)';
  const title = isLiability ? 'Liabilities' : 'Assets';
  const subtitle = isLiability
    ? 'Every dollar of debt you owe, and how it shrinks over time.'
    : 'Every dollar working for you, and how it grows over time.';

  const totalPaidOff = isLiability ? accounts.reduce((s, a) => s + Math.max(0, (a.originalAmount || 0) - (a.balance || 0)), 0) : 0;

  return (
    <div>
      <div className="pf-section-head">
        <div>
          <p className="pf-eyebrow">{title}</p>
          <h1 className="pf-h1">{subtitle}</h1>
        </div>
        <button className="pf-btn primary" onClick={onOpenAddAccount}><Plus /> Add account</button>
      </div>

      <div className="pf-stat-grid" style={{ gridTemplateColumns: 'repeat(3,1fr)' }}>
        <StatCard label={`Total ${title}`} value={fmtCurrency(total)} mono sub={`${accounts.length} accounts`} />
        <StatCard label={isLiability ? 'Paid down so far' : `Change since tracking began`}
          value={isLiability ? fmtCurrency(totalPaidOff) : (change != null ? fmtCurrency(change) : '—')}
          mono
          delta={change != null ? fmtPct(changePct) + ' overall' : undefined}
          deltaDir={change == null ? undefined : goodDirection ? 'up' : 'down'} />
        <StatCard label={isLiability ? 'Avg. interest rate' : 'Largest account'}
          value={isLiability
            ? (() => { const rates = accounts.filter(a => a.interestRate).map(a => parseFloat(a.interestRate)).filter(n => !isNaN(n)); return rates.length ? (rates.reduce((s, n) => s + n, 0) / rates.length).toFixed(2) + '%' : '—'; })()
            : (() => { const top = [...accounts].sort((a, b) => b.balance - a.balance)[0]; return top ? top.name : '—'; })()
          } />
      </div>

      <div className="pf-panel">
        <div className="pf-panel-head">
          <div className="pf-panel-title">{isLiability ? 'Balance over time' : 'Growth over time'}</div>
          <div className="pf-toggle-group">
            <button className={`pf-toggle-btn ${chartMode === 'total' ? 'active' : ''}`} onClick={() => setChartMode('total')}>Total</button>
            <button className={`pf-toggle-btn ${chartMode === 'byAccount' ? 'active' : ''}`} onClick={() => setChartMode('byAccount')}>By account</button>
          </div>
        </div>
        {series.length === 0 ? (
          <div className="pf-empty">{isLiability ? <TrendingDown /> : <TrendingUp />}<div>No balance history yet. Use "Update balance" on an account below to begin.</div></div>
        ) : (
          <ResponsiveContainer width="100%" height={260}>
            <LineChart data={series} margin={{ top: 5, right: 10, left: 0, bottom: 0 }}>
              <CartesianGrid strokeDasharray="3 3" stroke="rgba(255,255,255,0.06)" vertical={false} />
              <XAxis dataKey="date" tickFormatter={fmtMonthShort} stroke="var(--text-dim)" fontSize={11} tickLine={false} axisLine={false} />
              <YAxis tickFormatter={(v) => fmtCurrency(v)} stroke="var(--text-dim)" fontSize={11} tickLine={false} axisLine={false} width={70} />
              <Tooltip contentStyle={ChartTooltipStyle()} labelFormatter={fmtDateShort} formatter={(v) => fmtCurrency(v)} />
              {chartMode === 'total' ? (
                <Line type="monotone" dataKey="total" name={`Total ${title}`} stroke={lineColor} strokeWidth={2.5} dot={false} connectNulls />
              ) : (
                <>
                  <Legend wrapperStyle={{ fontSize: 11.5 }} />
                  {accounts.map((a, i) => (
                    <Line key={a.id} type="monotone" dataKey={a.id} name={a.name} stroke={PALETTE[i % PALETTE.length]} strokeWidth={2} dot={false} connectNulls />
                  ))}
                </>
              )}
            </LineChart>
          </ResponsiveContainer>
        )}
      </div>

      <div className="pf-panel">
        <div className="pf-panel-head"><div className="pf-panel-title">Accounts</div></div>
        <div className="pf-account-grid">
          {accounts.map(a => {
            const Icon = ACCOUNT_ICONS[a.type] || Wallet;
            const pct = isLiability && a.originalAmount > 0 ? Math.min(100, Math.max(0, ((a.originalAmount - a.balance) / a.originalAmount) * 100)) : null;
            return (
              <div key={a.id} className="pf-account-card">
                <div className="pf-account-top">
                  <div className="pf-account-icon"><Icon /></div>
                  <button className="pf-icon-btn" onClick={() => onOpenManage(a)}><Pencil /></button>
                </div>
                <div>
                  <div className="pf-account-name">{a.name}</div>
                  <div className="pf-account-type">{a.type}</div>
                </div>
                <div className="pf-account-balance pf-mono">{fmtCurrency(a.balance)}</div>
                {pct != null && (
                  <>
                    <div className="pf-progress-bar"><div className="pf-progress-fill" style={{ width: pct + '%', background: 'var(--clay)' }} /></div>
                    <div className="pf-account-updated">{pct.toFixed(0)}% paid off{a.interestRate ? ` · ${a.interestRate}% APR` : ''}</div>
                  </>
                )}
                {a.lastUpdated && <div className="pf-account-updated">Updated {fmtDateShort(a.lastUpdated)}</div>}
                <div className="pf-account-actions">
                  <button className="pf-btn small" style={{ flex: 1 }} onClick={() => onOpenManage(a, true)}>Update balance</button>
                </div>
              </div>
            );
          })}
        </div>
      </div>
    </div>
  );
}

/* ========================================================================
   HOME VIEW (house value + mortgage, kept separate from Assets/Liabilities)
   ======================================================================== */

function HomeView({ homeAsset, homeLiability, assetHistory, liabilityHistory, onOpenManage, onAddAsset, onAddLiability }) {
  const [chartMode, setChartMode] = useState('value');
  const series = useMemo(
    () => buildNetWorthSeries(homeAsset ? [homeAsset] : [], assetHistory, homeLiability ? [homeLiability] : [], liabilityHistory),
    [homeAsset, homeLiability, assetHistory, liabilityHistory]
  );
  const value = homeAsset ? homeAsset.balance : 0;
  const owed = homeLiability ? homeLiability.balance : 0;
  const equity = value - owed;
  const pctPaid = homeLiability && homeLiability.originalAmount > 0
    ? Math.min(100, Math.max(0, ((homeLiability.originalAmount - homeLiability.balance) / homeLiability.originalAmount) * 100))
    : null;

  return (
    <div>
      <div className="pf-section-head">
        <div>
          <p className="pf-eyebrow">Home</p>
          <h1 className="pf-h1">Your house, tracked on its own.</h1>
        </div>
      </div>
      <p className="pf-text-muted" style={{ marginTop: -10, marginBottom: 18 }}>Kept separate from the Assets and Liabilities tabs and totals — your call.</p>

      <div className="pf-stat-grid" style={{ gridTemplateColumns: 'repeat(4,1fr)' }}>
        <StatCard label="Home value" value={fmtCurrency(value)} mono sub={homeAsset?.lastUpdated ? `Updated ${fmtDateShort(homeAsset.lastUpdated)}` : undefined} />
        <StatCard label="Mortgage owed" value={fmtCurrency(owed)} mono sub={homeLiability?.lastUpdated ? `Updated ${fmtDateShort(homeLiability.lastUpdated)}` : undefined} />
        <StatCard label="Home equity" value={fmtCurrency(equity)} mono deltaDir={equity >= 0 ? 'up' : 'down'} />
        <StatCard label="Mortgage paid off" value={pctPaid != null ? `${pctPaid.toFixed(1)}%` : '—'} mono sub={homeLiability?.originalAmount ? `of ${fmtCurrency(homeLiability.originalAmount)} purchase price` : undefined} />
      </div>

      <div className="pf-panel">
        <div className="pf-panel-head">
          <div className="pf-panel-title">Home value vs. mortgage</div>
          <div className="pf-toggle-group">
            <button className={`pf-toggle-btn ${chartMode === 'value' ? 'active' : ''}`} onClick={() => setChartMode('value')}>Value &amp; mortgage</button>
            <button className={`pf-toggle-btn ${chartMode === 'equity' ? 'active' : ''}`} onClick={() => setChartMode('equity')}>Equity</button>
          </div>
        </div>
        {series.length < 2 ? (
          <div className="pf-empty"><Home /><div>Log an update to your home value or mortgage to start charting this over time.</div></div>
        ) : (
          <ResponsiveContainer width="100%" height={260}>
            <LineChart data={series} margin={{ top: 5, right: 10, left: 0, bottom: 0 }}>
              <CartesianGrid strokeDasharray="3 3" stroke="rgba(255,255,255,0.06)" vertical={false} />
              <XAxis dataKey="date" tickFormatter={fmtMonthShort} stroke="var(--text-dim)" fontSize={11} tickLine={false} axisLine={false} />
              <YAxis tickFormatter={(v) => fmtCurrency(v)} stroke="var(--text-dim)" fontSize={11} tickLine={false} axisLine={false} width={70} />
              <Tooltip contentStyle={ChartTooltipStyle()} labelFormatter={fmtDateShort} formatter={(v) => fmtCurrency(v)} />
              {chartMode === 'value' ? (
                <>
                  <Legend wrapperStyle={{ fontSize: 11.5 }} />
                  <Line type="monotone" dataKey="assets" name="Home value" stroke="var(--jade)" strokeWidth={2.5} dot={false} connectNulls />
                  <Line type="monotone" dataKey="liabilities" name="Mortgage owed" stroke="var(--clay)" strokeWidth={2.5} dot={false} connectNulls />
                </>
              ) : (
                <Line type="monotone" dataKey="netWorth" name="Home equity" stroke="var(--brass)" strokeWidth={2.5} dot={false} connectNulls />
              )}
            </LineChart>
          </ResponsiveContainer>
        )}
      </div>

      <div className="pf-form-grid">
        <div className="pf-panel" style={{ margin: 0 }}>
          <div className="pf-panel-head"><div className="pf-panel-title">Property</div></div>
          {homeAsset ? (
            <div className="pf-account-card" style={{ background: 'transparent', border: 'none', padding: 0 }}>
              <div className="pf-account-top">
                <div className="pf-account-icon"><Home /></div>
                <button className="pf-icon-btn" onClick={() => onOpenManage(homeAsset, false)}><Pencil /></button>
              </div>
              <div className="pf-account-name">{homeAsset.name}</div>
              <div className="pf-account-balance pf-mono">{fmtCurrency(homeAsset.balance)}</div>
              <button className="pf-btn small" style={{ marginTop: 10 }} onClick={() => onOpenManage(homeAsset, false, true)}>Update value</button>
            </div>
          ) : (
            <div className="pf-empty"><Home /><div>No home value tracked.</div><button className="pf-btn small" style={{ marginTop: 10 }} onClick={onAddAsset}>Add home value</button></div>
          )}
        </div>
        <div className="pf-panel" style={{ margin: 0 }}>
          <div className="pf-panel-head"><div className="pf-panel-title">Mortgage</div></div>
          {homeLiability ? (
            <div className="pf-account-card" style={{ background: 'transparent', border: 'none', padding: 0 }}>
              <div className="pf-account-top">
                <div className="pf-account-icon"><Landmark /></div>
                <button className="pf-icon-btn" onClick={() => onOpenManage(homeLiability, true)}><Pencil /></button>
              </div>
              <div className="pf-account-name">{homeLiability.name}</div>
              <div className="pf-account-balance pf-mono">{fmtCurrency(homeLiability.balance)}</div>
              {pctPaid != null && (
                <div className="pf-progress-bar"><div className="pf-progress-fill" style={{ width: pctPaid + '%', background: 'var(--clay)' }} /></div>
              )}
              <button className="pf-btn small" style={{ marginTop: 10 }} onClick={() => onOpenManage(homeLiability, true, true)}>Update balance</button>
            </div>
          ) : (
            <div className="pf-empty"><Landmark /><div>No mortgage tracked.</div><button className="pf-btn small" style={{ marginTop: 10 }} onClick={onAddLiability}>Add mortgage</button></div>
          )}
        </div>
      </div>
    </div>
  );
}


function ExpensesView({ expenses, onOpenImport, onOpenAddExpense, onUpdateCategory, onToggleExcluded, onDelete }) {
  const [range, setRange] = useState('month');
  const [sourceFilter, setSourceFilter] = useState('all');
  const [search, setSearch] = useState('');

  const filtered = useMemo(() => {
    return expenses
      .filter(e => inRange(e.date, range))
      .filter(e => sourceFilter === 'all' || e.source === sourceFilter)
      .filter(e => !search || e.description.toLowerCase().includes(search.toLowerCase()))
      .sort((a, b) => b.date.localeCompare(a.date));
  }, [expenses, range, sourceFilter, search]);

  const included = filtered.filter(e => !e.excluded);
  const total = included.reduce((s, e) => s + e.amount, 0);

  const pieData = useMemo(() => {
    const map = {};
    included.forEach(e => { map[e.category] = (map[e.category] || 0) + e.amount; });
    return Object.entries(map).map(([key, value]) => ({ name: key, value })).sort((a, b) => b.value - a.value);
  }, [included]);

  const RANGE_LABELS = { month: 'This month', last30: 'Last 30 days', last90: 'Last 90 days', ytd: 'Year to date', all: 'All time' };

  return (
    <div>
      <div className="pf-section-head">
        <div>
          <p className="pf-eyebrow">Expenses</p>
          <h1 className="pf-h1">Every dollar, where it went.</h1>
        </div>
        <div style={{ display: 'flex', gap: 8 }}>
          <button className="pf-btn" onClick={onOpenAddExpense}><Plus /> Add manually</button>
          <button className="pf-btn primary" onClick={onOpenImport}><Upload /> Import statement</button>
        </div>
      </div>

      <div className="pf-filter-bar">
        {Object.entries(RANGE_LABELS).map(([key, label]) => (
          <button key={key} className={`pf-filter-chip ${range === key ? 'active' : ''}`} onClick={() => setRange(key)}>{label}</button>
        ))}
        <select className="pf-select" style={{ width: 'auto', minWidth: 150 }} value={sourceFilter} onChange={e => setSourceFilter(e.target.value)}>
          <option value="all">All sources</option>
          {EXPENSE_SOURCES.map(s => <option key={s} value={s}>{s}</option>)}
        </select>
        <div className="pf-search-wrap">
          <Search />
          <input className="pf-input" placeholder="Search description…" value={search} onChange={e => setSearch(e.target.value)} />
        </div>
      </div>

      <div className="pf-stat-grid" style={{ gridTemplateColumns: 'repeat(3,1fr)' }}>
        <StatCard label={RANGE_LABELS[range]} value={fmtCurrency(total)} mono sub={`${included.length} transactions`} />
        <StatCard label="Largest category" value={pieData[0] ? pieData[0].name : '—'} sub={pieData[0] ? fmtCurrency(pieData[0].value) : ''} />
        <StatCard label="Excluded (payments/transfers)" value={String(filtered.filter(e => e.excluded).length)} sub="not counted as spending" />
      </div>

      <div className="pf-form-grid" style={{ alignItems: 'start', gridTemplateColumns: '1fr 1.3fr' }}>
        <div className="pf-panel" style={{ margin: 0 }}>
          <div className="pf-panel-head"><div className="pf-panel-title">By category</div></div>
          {pieData.length === 0 ? (
            <div className="pf-empty"><Receipt /><div>Nothing to chart for this range yet.</div></div>
          ) : (
            <>
              <ResponsiveContainer width="100%" height={240}>
                <PieChart>
                  <Pie data={pieData} dataKey="value" nameKey="name" innerRadius={55} outerRadius={88} paddingAngle={1.5}
                    label={({ percent }) => percent > 0.06 ? `${(percent * 100).toFixed(0)}%` : ''} labelLine={false} fontSize={11}>
                    {pieData.map((d, i) => <Cell key={d.name} fill={CATEGORY_COLOR[d.name] || PALETTE[i % PALETTE.length]} stroke="var(--surface)" strokeWidth={1.5} />)}
                  </Pie>
                  <Tooltip contentStyle={ChartTooltipStyle()} formatter={(v) => fmtCurrency(v)} />
                </PieChart>
              </ResponsiveContainer>
              <div>
                {pieData.map(d => (
                  <div key={d.name} style={{ display: 'flex', alignItems: 'center', justifyContent: 'space-between', padding: '6px 0' }}>
                    <CategoryBadge category={d.name} />
                    <span className="pf-mono" style={{ fontSize: 12.5 }}>{fmtCurrency(d.value)}</span>
                  </div>
                ))}
              </div>
            </>
          )}
        </div>

        <div className="pf-panel" style={{ margin: 0 }}>
          <div className="pf-panel-head"><div className="pf-panel-title">Transactions</div></div>
          <div className="pf-table-wrap">
            <table className="pf-table">
              <thead><tr><th>Date</th><th>Description</th><th>Category</th><th>Source</th><th style={{ textAlign: 'right' }}>Amount</th><th></th></tr></thead>
              <tbody>
                {filtered.length === 0 ? (
                  <tr><td colSpan={6}><div className="pf-empty"><Receipt /><div>No transactions match these filters.</div></div></td></tr>
                ) : filtered.map(e => (
                  <tr key={e.id} style={{ opacity: e.excluded ? 0.55 : 1 }}>
                    <td style={{ whiteSpace: 'nowrap' }}>{fmtDateShort(e.date)}</td>
                    <td style={{ maxWidth: 220, overflow: 'hidden', textOverflow: 'ellipsis' }}>{e.description}{e.excluded && <div className="pf-excluded-tag">excluded from spending</div>}</td>
                    <td>
                      <select className="pf-select" style={{ fontSize: 11.5, padding: '4px 6px' }} value={e.category} onChange={ev => onUpdateCategory(e.id, ev.target.value)}>
                        {CATEGORY_KEYS.map(c => <option key={c} value={c}>{c}</option>)}
                      </select>
                    </td>
                    <td><span className="pf-source-tag">{e.source}</span></td>
                    <td className="num">{fmtCurrency(e.amount, true)}</td>
                    <td>
                      <div style={{ display: 'flex', gap: 2 }}>
                        <button className="pf-icon-btn" title={e.excluded ? 'Count as spending' : 'Exclude from spending'} onClick={() => onToggleExcluded(e.id)}><RotateCcw /></button>
                        <button className="pf-icon-btn" onClick={() => onDelete(e.id)}><Trash2 /></button>
                      </div>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </div>
  );
}

/* ========================================================================
   ADVISOR (AI) VIEW
   ======================================================================== */

function AdvisorView({ messages, setMessages, financialContext }) {
  const [input, setInput] = useState('');
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState('');
  const scrollRef = useRef(null);

  useEffect(() => {
    if (scrollRef.current) scrollRef.current.scrollTop = scrollRef.current.scrollHeight;
  }, [messages, loading]);

  async function send(text) {
    const question = (text != null ? text : input).trim();
    if (!question || loading) return;
    const next = [...messages, { role: 'user', content: question }];
    setMessages(next);
    setInput('');
    setError('');
    setLoading(true);
    try {
      const systemPrompt = `You are Marcus, a personal financial advisor with over 50 years of experience guiding individuals and families toward financial security. You are warm, direct, plain-spoken, and practical — never preachy. You have the user's real financial snapshot below; ground every answer in their actual numbers rather than generic platitudes, and reference specific figures from it. Keep answers focused and conversational, a few short paragraphs at most unless asked for more detail. Respond in plain prose without markdown symbols (no asterisks, headers, or bullet characters) since this renders as plain text. If a question depends on information you don't have (tax situation, full risk tolerance, estate details, etc.), say so plainly and answer with the caveats that implies. For decisions with real tax, legal, or investment risk, give your honest, well-reasoned take but note that a licensed advisor or CPA should review the specifics before they act, since you don't have their complete financial and tax picture.

CURRENT FINANCIAL SNAPSHOT:
${financialContext}`;

      const response = await fetch('https://api.anthropic.com/v1/messages', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          model: 'claude-sonnet-4-6',
          max_tokens: 1000,
          system: systemPrompt,
          messages: next.map(m => ({ role: m.role, content: m.content })),
        }),
      });
      if (!response.ok) throw new Error('Request failed');
      const data = await response.json();
      const textBlocks = (data.content || []).filter(b => b.type === 'text').map(b => b.text).join('\n').trim();
      setMessages([...next, { role: 'assistant', content: textBlocks || "I wasn't able to put together a response there — could you try rephrasing the question?" }]);
    } catch (e) {
      setError('Could not reach the advisor just now. Please try again in a moment.');
      setMessages(next);
    } finally {
      setLoading(false);
    }
  }

  return (
    <div>
      <div className="pf-section-head">
        <div>
          <p className="pf-eyebrow">Advisor</p>
          <h1 className="pf-h1">Ask Marcus anything about your finances.</h1>
        </div>
      </div>

      <div className="pf-chat-shell">
        <div className="pf-chat-head">
          <div className="pf-advisor-avatar"><Bot /></div>
          <div>
            <div style={{ fontWeight: 600, fontSize: 14 }}>Marcus — Personal Financial Advisor</div>
            <div className="pf-text-muted" style={{ fontSize: 12 }}>50 years of experience · reads your full ledger before answering</div>
          </div>
        </div>

        <div className="pf-chat-messages" ref={scrollRef}>
          {messages.length === 0 && (
            <div className="pf-text-muted" style={{ padding: '20px 0' }}>
              Marcus can see your assets, liabilities, and expense history. Ask about your net worth, spending patterns, debt payoff strategy, or how your accounts are allocated — he'll answer using your real numbers.
            </div>
          )}
          {messages.map((m, i) => (
            <div key={i} className={`pf-msg ${m.role}`}>{m.content}</div>
          ))}
          {loading && <div className="pf-msg assistant loading"><Loader2 className="pf-spin" /> Marcus is reviewing your ledger…</div>}
        </div>

        {messages.length === 0 && (
          <div className="pf-chip-row">
            {SUGGESTED_QUESTIONS.map(q => (
              <button key={q} className="pf-suggestion-chip" onClick={() => send(q)}>{q}</button>
            ))}
          </div>
        )}

        {error && <div className="pf-disclaimer" style={{ color: 'var(--danger)' }}><AlertCircle style={{ width: 12, height: 12, display: 'inline', marginRight: 4 }} />{error}</div>}

        <div className="pf-chat-input-row">
          <textarea className="pf-input" placeholder="Ask about your finances…" value={input}
            onChange={e => setInput(e.target.value)}
            onKeyDown={e => { if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); send(); } }} />
          <button className="pf-btn primary" onClick={() => send()} disabled={loading || !input.trim()}><Send /></button>
        </div>
        <div className="pf-disclaimer">For informational purposes only — not a substitute for a licensed financial, tax, or legal advisor for decisions specific to your situation.</div>
      </div>
    </div>
  );
}

/* ========================================================================
   IMPORT MODAL
   ======================================================================== */

function ImportModal({ onClose, onImport, existingExpenses }) {
  const [step, setStep] = useState('select');
  const [source, setSource] = useState(EXPENSE_SOURCES[0]);
  const [headers, setHeaders] = useState([]);
  const [rows, setRows] = useState([]);
  const [colMap, setColMap] = useState({ date: '', description: '', amount: '' });
  const [chargesPositive, setChargesPositive] = useState(true);
  const [fileError, setFileError] = useState('');
  const [summary, setSummary] = useState(null);

  function handleFile(file) {
    if (!file) return;
    setFileError('');
    Papa.parse(file, {
      header: true,
      skipEmptyLines: true,
      complete: (results) => {
        const fields = results.meta.fields || [];
        if (!fields.length) { setFileError("Could not find any columns in that file. Make sure it's a CSV export from your bank, not a PDF."); return; }
        setHeaders(fields);
        setRows(results.data);
        const gDate = guessColumn(fields, DATE_HEADER_HINTS);
        const gDesc = guessColumn(fields, DESC_HEADER_HINTS);
        const gAmt = guessColumn(fields, AMOUNT_HEADER_HINTS);
        setColMap({ date: gDate, description: gDesc, amount: gAmt });
        const sample = results.data.slice(0, 50).map(r => parseAmount(r[gAmt])).filter(n => n !== 0);
        const posCount = sample.filter(n => n > 0).length;
        setChargesPositive(sample.length ? posCount >= sample.length / 2 : true);
        setStep('map');
      },
      error: () => setFileError("Could not read that file. Please make sure it's a CSV export."),
    });
  }

  function confirmImport() {
    const existingKeys = new Set(existingExpenses.map(dedupeKey));
    let added = []; let skipped = 0;
    rows.forEach(row => {
      const rawDesc = (row[colMap.description] || '').toString().trim();
      const rawAmtStr = row[colMap.amount];
      if (!rawDesc && (rawAmtStr == null || rawAmtStr === '')) return;
      const rawAmt = parseAmount(rawAmtStr);
      if (rawAmt === 0) return;
      const isCharge = chargesPositive ? rawAmt > 0 : rawAmt < 0;
      const amount = Math.abs(rawAmt);
      const date = normalizeDate(row[colMap.date]);
      const category = guessCategory(rawDesc);
      const excluded = !isCharge || isPaymentLike(rawDesc);
      const exp = { id: uid(), date, description: rawDesc || '(no description)', amount, category, source, excluded };
      const key = dedupeKey(exp);
      if (existingKeys.has(key)) { skipped++; return; }
      existingKeys.add(key);
      added.push(exp);
    });
    onImport(added);
    setSummary({ added: added.length, skipped });
    setStep('done');
  }

  return (
    <Modal title="Import a statement" onClose={onClose} width={560}
      footer={
        step === 'map' ? (
          <>
            <button className="pf-btn ghost" onClick={() => setStep('select')}>Back</button>
            <button className="pf-btn primary" onClick={confirmImport}>Import {rows.length} rows</button>
          </>
        ) : step === 'done' ? (
          <button className="pf-btn primary" onClick={onClose}>Done</button>
        ) : null
      }>
      <div className="pf-stepper">
        <span className={step === 'select' ? 'on' : ''}>1. Choose file</span>·
        <span className={step === 'map' ? 'on' : ''}>2. Confirm columns</span>·
        <span className={step === 'done' ? 'on' : ''}>3. Done</span>
      </div>

      {step === 'select' && (
        <>
          <div className="pf-field">
            <label>Which account is this from?</label>
            <select className="pf-select" value={source} onChange={e => setSource(e.target.value)}>
              {EXPENSE_SOURCES.map(s => <option key={s} value={s}>{s}</option>)}
            </select>
          </div>
          <label className="pf-dropzone" htmlFor="pf-file-input">
            <Upload style={{ display: 'block', margin: '0 auto 8px' }} />
            <div style={{ fontWeight: 500, color: 'var(--text)' }}>Click to choose a CSV file</div>
            <div style={{ fontSize: 12, marginTop: 4 }}>Export your transactions as CSV from your bank's website, then upload it here.</div>
            <input id="pf-file-input" type="file" accept=".csv,text/csv" style={{ display: 'none' }} onChange={e => handleFile(e.target.files[0])} />
          </label>
          {fileError && <div style={{ color: 'var(--danger)', fontSize: 12.5 }}>{fileError}</div>}
          <div className="pf-text-muted">Tip: most banks list a "Download" or "Export transactions" option on the statements page — choose CSV, not PDF. PDF statements can't be parsed automatically here; you can add those transactions with "Add manually" instead.</div>
        </>
      )}

      {step === 'map' && (
        <>
          <div className="pf-text-muted">We matched these columns automatically — adjust if anything looks off.</div>
          <div className="pf-form-grid cols-3">
            <div className="pf-field"><label>Date column</label>
              <select className="pf-select" value={colMap.date} onChange={e => setColMap({ ...colMap, date: e.target.value })}>
                {headers.map(h => <option key={h} value={h}>{h}</option>)}
              </select>
            </div>
            <div className="pf-field"><label>Description column</label>
              <select className="pf-select" value={colMap.description} onChange={e => setColMap({ ...colMap, description: e.target.value })}>
                {headers.map(h => <option key={h} value={h}>{h}</option>)}
              </select>
            </div>
            <div className="pf-field"><label>Amount column</label>
              <select className="pf-select" value={colMap.amount} onChange={e => setColMap({ ...colMap, amount: e.target.value })}>
                {headers.map(h => <option key={h} value={h}>{h}</option>)}
              </select>
            </div>
          </div>
          <div className="pf-field">
            <label>In this file, charges (money spent) appear as:</label>
            <div className="pf-radio-row">
              <label><input type="radio" checked={chargesPositive} onChange={() => setChargesPositive(true)} /> Positive numbers</label>
              <label><input type="radio" checked={!chargesPositive} onChange={() => setChargesPositive(false)} /> Negative numbers</label>
            </div>
          </div>
          <div className="pf-preview-table">
            <table>
              <thead><tr>{headers.map(h => <th key={h}>{h}</th>)}</tr></thead>
              <tbody>
                {rows.slice(0, 5).map((r, i) => (
                  <tr key={i}>{headers.map(h => <td key={h}>{String(r[h] ?? '')}</td>)}</tr>
                ))}
              </tbody>
            </table>
          </div>
          <div className="pf-text-muted">{rows.length} rows found. Payments and transfers (like "payment thank you") are detected automatically and excluded from your spending totals.</div>
        </>
      )}

      {step === 'done' && summary && (
        <div style={{ textAlign: 'center', padding: '12px 0' }}>
          <div style={{ fontSize: 32, fontWeight: 600, color: 'var(--jade)' }}>{summary.added}</div>
          <div className="pf-text-muted">transactions imported{summary.skipped > 0 ? `, ${summary.skipped} duplicates skipped` : ''}.</div>
        </div>
      )}
    </Modal>
  );
}

/* ========================================================================
   ADD EXPENSE MODAL
   ======================================================================== */

function AddExpenseModal({ onClose, onAdd }) {
  const [date, setDate] = useState(isoToday());
  const [description, setDescription] = useState('');
  const [amount, setAmount] = useState('');
  const [category, setCategory] = useState('Uncategorized');
  const [source, setSource] = useState(EXPENSE_SOURCES[0]);

  function submit() {
    const amt = parseFloat(amount);
    if (!description.trim() || isNaN(amt) || amt <= 0) return;
    onAdd({ id: uid(), date, description: description.trim(), amount: amt, category, source, excluded: false });
    onClose();
  }

  return (
    <Modal title="Add an expense" onClose={onClose}
      footer={<button className="pf-btn primary" onClick={submit}>Add expense</button>}>
      <div className="pf-form-grid">
        <div className="pf-field"><label>Date</label><input className="pf-input" type="date" value={date} onChange={e => setDate(e.target.value)} /></div>
        <div className="pf-field"><label>Amount</label><input className="pf-input" type="number" step="0.01" placeholder="0.00" value={amount} onChange={e => setAmount(e.target.value)} /></div>
      </div>
      <div className="pf-field"><label>Description</label><input className="pf-input" placeholder="e.g. Whole Foods Market" value={description} onChange={e => setDescription(e.target.value)} /></div>
      <div className="pf-form-grid">
        <div className="pf-field"><label>Category</label>
          <select className="pf-select" value={category} onChange={e => setCategory(e.target.value)}>{CATEGORY_KEYS.map(c => <option key={c} value={c}>{c}</option>)}</select>
        </div>
        <div className="pf-field"><label>Source</label>
          <select className="pf-select" value={source} onChange={e => setSource(e.target.value)}>{EXPENSE_SOURCES.map(s => <option key={s} value={s}>{s}</option>)}</select>
        </div>
      </div>
    </Modal>
  );
}

/* ========================================================================
   ADD ACCOUNT MODAL
   ======================================================================== */

function AddAccountModal({ isLiability, onClose, onAdd }) {
  const [name, setName] = useState('');
  const [type, setType] = useState(isLiability ? LIABILITY_TYPES[0] : INVESTMENT_TYPES[0]);
  const [balance, setBalance] = useState('');
  const [originalAmount, setOriginalAmount] = useState('');
  const [interestRate, setInterestRate] = useState('');

  function submit() {
    const bal = parseFloat(balance) || 0;
    if (!name.trim()) return;
    if (isLiability) {
      onAdd({ id: uid(), name: name.trim(), type, balance: bal, originalAmount: parseFloat(originalAmount) || bal, interestRate });
    } else {
      onAdd({ id: uid(), name: name.trim(), type, balance: bal });
    }
    onClose();
  }

  return (
    <Modal title={isLiability ? 'Add a liability' : 'Add an account'} onClose={onClose}
      footer={<button className="pf-btn primary" onClick={submit}>Add account</button>}>
      <div className="pf-field"><label>Name</label><input className="pf-input" placeholder="e.g. Vanguard Roth IRA" value={name} onChange={e => setName(e.target.value)} /></div>
      <div className="pf-form-grid">
        <div className="pf-field"><label>Type</label>
          <select className="pf-select" value={type} onChange={e => setType(e.target.value)}>
            {(isLiability ? LIABILITY_TYPES : INVESTMENT_TYPES).map(t => <option key={t} value={t}>{t}</option>)}
          </select>
        </div>
        <div className="pf-field"><label>Current balance</label><input className="pf-input" type="number" step="0.01" placeholder="0.00" value={balance} onChange={e => setBalance(e.target.value)} /></div>
      </div>
      {isLiability && (
        <div className="pf-form-grid">
          <div className="pf-field"><label>Original amount (optional)</label><input className="pf-input" type="number" step="0.01" value={originalAmount} onChange={e => setOriginalAmount(e.target.value)} /></div>
          <div className="pf-field"><label>Interest rate % (optional)</label><input className="pf-input" type="number" step="0.01" value={interestRate} onChange={e => setInterestRate(e.target.value)} /></div>
        </div>
      )}
    </Modal>
  );
}

/* ========================================================================
   MANAGE ACCOUNT MODAL (update balance / edit / delete)
   ======================================================================== */

function ManageAccountModal({ account, isLiability, focusBalance, onClose, onUpdateBalance, onEditDetails, onDelete }) {
  const [date, setDate] = useState(isoToday());
  const [value, setValue] = useState(String(account.balance ?? ''));
  const [name, setName] = useState(account.name);
  const [type, setType] = useState(account.type);
  const [originalAmount, setOriginalAmount] = useState(String(account.originalAmount ?? ''));
  const [interestRate, setInterestRate] = useState(String(account.interestRate ?? ''));

  function submitBalance() {
    const v = parseFloat(value);
    if (isNaN(v)) return;
    onUpdateBalance(account.id, date, v);
    onClose();
  }
  function submitDetails() {
    if (!name.trim()) return;
    const patch = { name: name.trim(), type };
    if (isLiability) { patch.originalAmount = parseFloat(originalAmount) || 0; patch.interestRate = interestRate; }
    onEditDetails(account.id, patch);
    onClose();
  }

  return (
    <Modal title={account.name} onClose={onClose}
      footer={<button className="pf-btn danger" onClick={() => { if (window.confirm(`Remove ${account.name}? This deletes its balance history too.`)) { onDelete(account.id); onClose(); } }}><Trash2 /> Delete account</button>}>
      <div className="pf-panel" style={{ margin: 0, background: 'var(--surface-2)' }}>
        <div className="pf-panel-title" style={{ marginBottom: 10 }}>Update balance</div>
        <div className="pf-form-grid">
          <div className="pf-field"><label>As of date</label><input className="pf-input" type="date" value={date} onChange={e => setDate(e.target.value)} /></div>
          <div className="pf-field"><label>New balance</label><input className="pf-input" type="number" step="0.01" value={value} autoFocus={focusBalance} onChange={e => setValue(e.target.value)} /></div>
        </div>
        <button className="pf-btn primary small" style={{ marginTop: 10 }} onClick={submitBalance}>Save balance</button>
      </div>

      <div className="pf-panel" style={{ margin: 0, background: 'var(--surface-2)' }}>
        <div className="pf-panel-title" style={{ marginBottom: 10 }}>Account details</div>
        <div className="pf-field"><label>Name</label><input className="pf-input" value={name} onChange={e => setName(e.target.value)} /></div>
        <div className="pf-form-grid" style={{ marginTop: 10 }}>
          <div className="pf-field"><label>Type</label>
            <select className="pf-select" value={type} onChange={e => setType(e.target.value)}>
              {(isLiability ? LIABILITY_TYPES : INVESTMENT_TYPES).map(t => <option key={t} value={t}>{t}</option>)}
            </select>
          </div>
          {isLiability && <div className="pf-field"><label>Interest rate %</label><input className="pf-input" type="number" step="0.01" value={interestRate} onChange={e => setInterestRate(e.target.value)} /></div>}
        </div>
        {isLiability && <div className="pf-field" style={{ marginTop: 10 }}><label>Original loan amount</label><input className="pf-input" type="number" step="0.01" value={originalAmount} onChange={e => setOriginalAmount(e.target.value)} /></div>}
        <button className="pf-btn small" style={{ marginTop: 10 }} onClick={submitDetails}>Save details</button>
      </div>
    </Modal>
  );
}

/* ========================================================================
   MAIN APP
   ======================================================================== */

export default function App() {
  const [loaded, setLoaded] = useState(false);
  const [activeTab, setActiveTab] = useState('dashboard');

  const [expenses, setExpenses] = useState([]);
  const [investments, setInvestments] = useState(DEFAULT_INVESTMENTS);
  const [liabilities, setLiabilities] = useState(DEFAULT_LIABILITIES);
  const [investmentHistory, setInvestmentHistory] = useState([]);
  const [liabilityHistory, setLiabilityHistory] = useState([]);
  const [chatMessages, setChatMessages] = useState([]);

  const [modal, setModal] = useState(null); // { type, payload }

  useEffect(() => {
    (async () => {
      const [exp, inv, liab, invHist, liabHist, chat] = await Promise.all([
        loadData('pf-expenses', []),
        loadData('pf-investments-v4', null),
        loadData('pf-liabilities-v4', null),
        loadData('pf-investment-history-v4', null),
        loadData('pf-liability-history-v4', null),
        loadData('pf-chat', []),
      ]);
      const inv2 = inv || DEFAULT_INVESTMENTS.map(a => ({ ...a }));
      const liab2 = liab || DEFAULT_LIABILITIES.map(a => ({ ...a }));
      const invHist2 = invHist || seedHistoryFor(inv2, INVESTMENT_HISTORY_SEED);
      const liabHist2 = liabHist || seedHistoryFor(liab2, LIABILITY_HISTORY_SEED);
      setExpenses(exp || []);
      setInvestments(inv2);
      setLiabilities(liab2);
      setInvestmentHistory(invHist2);
      setLiabilityHistory(liabHist2);
      setChatMessages(chat || []);
      setLoaded(true);
    })();
  }, []);

  useEffect(() => { if (loaded) saveData('pf-expenses', expenses); }, [expenses, loaded]);
  useEffect(() => { if (loaded) saveData('pf-investments-v4', investments); }, [investments, loaded]);
  useEffect(() => { if (loaded) saveData('pf-liabilities-v4', liabilities); }, [liabilities, loaded]);
  useEffect(() => { if (loaded) saveData('pf-investment-history-v4', investmentHistory); }, [investmentHistory, loaded]);
  useEffect(() => { if (loaded) saveData('pf-liability-history-v4', liabilityHistory); }, [liabilityHistory, loaded]);
  useEffect(() => { if (loaded) saveData('pf-chat', chatMessages); }, [chatMessages, loaded]);

  function closeModal() { setModal(null); }

  // ---- expense actions ----
  function handleImportRows(rows) { if (rows.length) setExpenses(prev => [...rows, ...prev]); }
  function handleAddExpense(exp) { setExpenses(prev => [exp, ...prev]); }
  function handleUpdateCategory(id, category) { setExpenses(prev => prev.map(e => e.id === id ? { ...e, category } : e)); }
  function handleToggleExcluded(id) { setExpenses(prev => prev.map(e => e.id === id ? { ...e, excluded: !e.excluded } : e)); }
  function handleDeleteExpense(id) { if (window.confirm('Delete this transaction?')) setExpenses(prev => prev.filter(e => e.id !== id)); }

  // ---- account actions ----
  function updateBalance(accountId, date, value, isLiability) {
    const setAcc = isLiability ? setLiabilities : setInvestments;
    const setHist = isLiability ? setLiabilityHistory : setInvestmentHistory;
    setAcc(prev => prev.map(a => a.id === accountId ? { ...a, balance: value, lastUpdated: date } : a));
    setHist(prev => [...prev.filter(h => !(h.accountId === accountId && h.date === date)), { id: uid(), accountId, date, value }]);
  }
  function editAccountDetails(accountId, patch, isLiability) {
    const setAcc = isLiability ? setLiabilities : setInvestments;
    setAcc(prev => prev.map(a => a.id === accountId ? { ...a, ...patch } : a));
  }
  function deleteAccount(accountId, isLiability) {
    const setAcc = isLiability ? setLiabilities : setInvestments;
    const setHist = isLiability ? setLiabilityHistory : setInvestmentHistory;
    setAcc(prev => prev.filter(a => a.id !== accountId));
    setHist(prev => prev.filter(h => h.accountId !== accountId));
  }
  function addAccount(acc, isLiability) {
    const setAcc = isLiability ? setLiabilities : setInvestments;
    const setHist = isLiability ? setLiabilityHistory : setInvestmentHistory;
    setAcc(prev => [...prev, acc]);
    setHist(prev => [...prev, { id: uid(), accountId: acc.id, date: isoToday(), value: acc.balance }]);
  }
  function addHomeAsset() { addAccount({ id: HOME_ASSET_ID, name: 'Home Value', type: 'Real Estate', balance: 0 }, false); }
  function addHomeLiability() { addAccount({ id: HOME_LIABILITY_ID, name: 'Home Mortgage', type: 'Mortgage', balance: 0, originalAmount: 0, interestRate: '' }, true); }

  // ---- export / restore ----
  function handleExport() {
    const payload = { expenses, investments, liabilities, investmentHistory, liabilityHistory, exportedAt: new Date().toISOString() };
    const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url; a.download = `wealth-ledger-backup-${isoToday()}.json`;
    document.body.appendChild(a); a.click(); document.body.removeChild(a);
    URL.revokeObjectURL(url);
  }
  function handleRestore(e) {
    const file = e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = () => {
      try {
        const data = JSON.parse(reader.result);
        if (!window.confirm('This will replace your current data with the backup file. Continue?')) return;
        setExpenses(data.expenses || []);
        setInvestments(data.investments || DEFAULT_INVESTMENTS);
        setLiabilities(data.liabilities || DEFAULT_LIABILITIES);
        setInvestmentHistory(data.investmentHistory || []);
        setLiabilityHistory(data.liabilityHistory || []);
      } catch (err) {
        alert("That file doesn't look like a valid backup.");
      }
    };
    reader.readAsText(file);
    e.target.value = '';
  }

  // ---- home (tracked separately from the main Assets/Liabilities totals) ----
  const HOME_ASSET_ID = 'homevalue';
  const HOME_LIABILITY_ID = 'mortgage';
  const homeAsset = investments.find(a => a.id === HOME_ASSET_ID);
  const homeLiability = liabilities.find(a => a.id === HOME_LIABILITY_ID);
  const homeAssetHistory = investmentHistory.filter(h => h.accountId === HOME_ASSET_ID);
  const homeLiabilityHistory = liabilityHistory.filter(h => h.accountId === HOME_LIABILITY_ID);
  const investmentsExcHome = investments.filter(a => a.id !== HOME_ASSET_ID);
  const liabilitiesExcHome = liabilities.filter(a => a.id !== HOME_LIABILITY_ID);
  const investmentHistoryExcHome = investmentHistory.filter(h => h.accountId !== HOME_ASSET_ID);
  const liabilityHistoryExcHome = liabilityHistory.filter(h => h.accountId !== HOME_LIABILITY_ID);

  // ---- financial context for the advisor ----
  const financialContext = useMemo(() => {
    const totalAssets = investmentsExcHome.reduce((s, a) => s + (a.balance || 0), 0);
    const totalLiabilities = liabilitiesExcHome.reduce((s, a) => s + (a.balance || 0), 0);
    const lines = [];
    lines.push(`Net worth (excluding home, see below): ${fmtCurrency(totalAssets - totalLiabilities)}`);
    lines.push(`Total assets: ${fmtCurrency(totalAssets)}`);
    investmentsExcHome.forEach(a => lines.push(`  - ${a.name} (${a.type}): ${fmtCurrency(a.balance)}`));
    lines.push(`Total liabilities: ${fmtCurrency(totalLiabilities)}`);
    liabilitiesExcHome.forEach(a => lines.push(`  - ${a.name} (${a.type}): ${fmtCurrency(a.balance)}${a.interestRate ? `, ${a.interestRate}% APR` : ''}${a.originalAmount ? `, original amount ${fmtCurrency(a.originalAmount)}` : ''}`));
    if (homeAsset || homeLiability) {
      const hv = homeAsset ? homeAsset.balance : 0;
      const ho = homeLiability ? homeLiability.balance : 0;
      lines.push(`Home (tracked separately, not in the net worth above): value ${fmtCurrency(hv)}, mortgage owed ${fmtCurrency(ho)}${homeLiability?.interestRate ? ` at ${homeLiability.interestRate}% APR` : ''}, home equity ${fmtCurrency(hv - ho)}`);
    }
    const thisMonth = expenses.filter(e => !e.excluded && inRange(e.date, 'month'));
    const monthTotal = thisMonth.reduce((s, e) => s + e.amount, 0);
    lines.push(`Spending this month so far: ${fmtCurrency(monthTotal)} across ${thisMonth.length} transactions`);
    const byCat = {};
    thisMonth.forEach(e => { byCat[e.category] = (byCat[e.category] || 0) + e.amount; });
    const topCats = Object.entries(byCat).sort((a, b) => b[1] - a[1]).slice(0, 6);
    if (topCats.length) lines.push('Top spending categories this month: ' + topCats.map(([c, v]) => `${c} ${fmtCurrency(v)}`).join(', '));
    const last90 = expenses.filter(e => !e.excluded && inRange(e.date, 'last90'));
    lines.push(`Total spending, last 90 days: ${fmtCurrency(last90.reduce((s, e) => s + e.amount, 0))}`);
    return lines.join('\n');
  }, [investmentsExcHome, liabilitiesExcHome, homeAsset, homeLiability, expenses]);

  if (!loaded) {
    return (
      <div className="pf-app">
        <style>{STYLES}</style>
        <div className="pf-loading-screen"><Loader2 className="pf-spin" style={{ width: 26, height: 26 }} /> Opening your ledger…</div>
      </div>
    );
  }

  const TABS = [
    { key: 'dashboard', label: 'Dashboard', icon: LayoutDashboard },
    { key: 'assets', label: 'Assets', icon: TrendingUp },
    { key: 'liabilities', label: 'Liabilities', icon: TrendingDown },
    { key: 'home', label: 'Home', icon: Home },
    { key: 'expenses', label: 'Expenses', icon: Receipt },
    { key: 'advisor', label: 'Advisor', icon: Bot },
  ];

  return (
    <div className="pf-app">
      <style>{`@import url('https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600&family=Inter:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500;600&display=swap');`}</style>
      <style>{STYLES}</style>

      <header className="pf-header">
        <div className="pf-brand-row">
          <div className="pf-brand">
            <span className="pf-brand-mark pf-serif">LEDGERLINE</span>
            <span className="pf-brand-sub">Personal wealth &amp; cash flow, kept privately in your browser</span>
          </div>
        </div>
        <nav className="pf-nav">
          {TABS.map(t => {
            const Icon = t.icon;
            return (
              <button key={t.key} className={`pf-nav-btn ${activeTab === t.key ? 'active' : ''}`} onClick={() => setActiveTab(t.key)}>
                <Icon /> {t.label}
              </button>
            );
          })}
        </nav>
      </header>

      <main className="pf-main">
        {activeTab === 'dashboard' && (
          <DashboardView investments={investmentsExcHome} liabilities={liabilitiesExcHome} investmentHistory={investmentHistoryExcHome}
            liabilityHistory={liabilityHistoryExcHome} expenses={expenses} onGoTab={setActiveTab} onExport={handleExport} onRestore={handleRestore} />
        )}
        {activeTab === 'assets' && (
          <AccountsView isLiability={false} accounts={investmentsExcHome} history={investmentHistoryExcHome}
            onOpenAddAccount={() => setModal({ type: 'addAccount', isLiability: false })}
            onOpenManage={(acc, focusBalance) => setModal({ type: 'manageAccount', isLiability: false, account: acc, focusBalance })} />
        )}
        {activeTab === 'liabilities' && (
          <AccountsView isLiability={true} accounts={liabilitiesExcHome} history={liabilityHistoryExcHome}
            onOpenAddAccount={() => setModal({ type: 'addAccount', isLiability: true })}
            onOpenManage={(acc, focusBalance) => setModal({ type: 'manageAccount', isLiability: true, account: acc, focusBalance })} />
        )}
        {activeTab === 'home' && (
          <HomeView homeAsset={homeAsset} homeLiability={homeLiability} assetHistory={homeAssetHistory} liabilityHistory={homeLiabilityHistory}
            onOpenManage={(acc, isLiability, focusBalance) => setModal({ type: 'manageAccount', isLiability, account: acc, focusBalance })}
            onAddAsset={addHomeAsset}
            onAddLiability={addHomeLiability} />
        )}
        {activeTab === 'expenses' && (
          <ExpensesView expenses={expenses}
            onOpenImport={() => setModal({ type: 'importCsv' })}
            onOpenAddExpense={() => setModal({ type: 'addExpense' })}
            onUpdateCategory={handleUpdateCategory} onToggleExcluded={handleToggleExcluded} onDelete={handleDeleteExpense} />
        )}
        {activeTab === 'advisor' && (
          <AdvisorView messages={chatMessages} setMessages={setChatMessages} financialContext={financialContext} />
        )}
      </main>

      {modal?.type === 'importCsv' && (
        <ImportModal onClose={closeModal} existingExpenses={expenses} onImport={handleImportRows} />
      )}
      {modal?.type === 'addExpense' && (
        <AddExpenseModal onClose={closeModal} onAdd={handleAddExpense} />
      )}
      {modal?.type === 'addAccount' && (
        <AddAccountModal isLiability={modal.isLiability} onClose={closeModal} onAdd={(acc) => addAccount(acc, modal.isLiability)} />
      )}
      {modal?.type === 'manageAccount' && (
        <ManageAccountModal account={modal.account} isLiability={modal.isLiability} focusBalance={modal.focusBalance} onClose={closeModal}
          onUpdateBalance={(id, date, value) => updateBalance(id, date, value, modal.isLiability)}
          onEditDetails={(id, patch) => editAccountDetails(id, patch, modal.isLiability)}
          onDelete={(id) => deleteAccount(id, modal.isLiability)} />
      )}
    </div>
  );
}
