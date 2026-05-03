import { useState, useEffect, useRef } from "react";
import { LineChart, Line, XAxis, YAxis, Tooltip, ResponsiveContainer, BarChart, Bar, Cell } from "recharts";

const C = {
  bg: "#07080c",
  surface: "#0d0f15",
  card: "#111420",
  border: "#1a1d2e",
  accent: "#c9a84c",
  accentDim: "#c9a84c18",
  accentBorder: "#c9a84c40",
  accentText: "#f0c96a",
  green: "#22c984",
  greenDim: "#22c98418",
  red: "#e84545",
  redDim: "#e8454518",
  blue: "#4a9eff",
  muted: "#5a607a",
  dim: "#181b28",
  text: "#dde1f0",
  sub: "#8890aa",
};

const RULES = [
  { id: 1, key: "monday", label: "Rule 1 — Monday Restriction", desc: "No trading on Mondays", tf: null },
  { id: 2, key: "daily_bias", label: "Rule 2 — Daily Bias", desc: "Daily candle direction & price targets defined", tf: "Daily" },
  { id: 3, key: "h4_structure", label: "Rule 3 — 4H Market Structure", desc: "FVGs, S/R, or MSS identified on 4H", tf: "4H" },
  { id: 4, key: "h1_refine", label: "Rule 4 — 1H Refinement", desc: "MSS, Retest, or Fibo on 1H chart", tf: "1H" },
  { id: 5, key: "m30_psych", label: "Rule 5 — 30Min Psych Levels", desc: "Psychological levels verified on 30M", tf: "30M" },
  { id: 6, key: "m15_confirm", label: "Rule 6 — 15Min Confirmation", desc: "Additional confirmation on 15M", tf: "15M" },
  { id: 7, key: "m5_exec", label: "Rule 7 — 5Min Execution", desc: "All rules verified — safe to execute on 5M", tf: "5M" },
  { id: 8, key: "be_managed", label: "Rule 8 — Trade Management", desc: "Move to B.E once 1:1 R:R is reached", tf: null },
];

const SAMPLE_TRADES = [
  { id: 1, symbol: "XAU/USD", direction: "LONG", entry: 3280, exit: 3340, sl: 3260, tp: 3360, size: 0.5, date: "2025-05-01", time: "09:45", strategy: "Breakout", emotion: "Confident", pnl: 300, rr: 3.0, notes: "Perfect ATH breakout. All 7 rules met.", rules: { monday: true, daily_bias: true, h4_structure: true, h1_refine: true, m30_psych: true, m15_confirm: true, m5_exec: true, be_managed: true }, bias: "Bullish", fvg: "FVG at 3275", mss_h1: "MSS confirmed", psych: "3300 respected", confirm_m15: "Bull engulf", exec_note: "Broke above range" },
  { id: 2, symbol: "EUR/USD", direction: "LONG", entry: 1.0850, exit: 1.0920, sl: 1.0820, tp: 1.0950, size: 1.0, date: "2025-04-29", time: "11:20", strategy: "Trend Follow", emotion: "Calm", pnl: 70, rr: 2.3, notes: "Clean daily uptrend. Entered on 1H retest.", rules: { monday: true, daily_bias: true, h4_structure: true, h1_refine: true, m30_psych: true, m15_confirm: true, m5_exec: true, be_managed: false }, bias: "Bullish", fvg: "4H FVG at 1.0830", mss_h1: "Retest of BOS", psych: "1.0850 key level", confirm_m15: "Pin bar", exec_note: "5M MSS up" },
  { id: 3, symbol: "GBP/USD", direction: "LONG", entry: 1.2650, exit: 1.2590, sl: 1.2600, tp: 1.2750, size: 0.8, date: "2025-04-28", time: "14:05", strategy: "Reversal", emotion: "FOMO", pnl: -48, rr: -1.2, notes: "Entered without 1H confirmation. FOMO trade.", rules: { monday: true, daily_bias: true, h4_structure: true, h1_refine: false, m30_psych: false, m15_confirm: false, m5_exec: false, be_managed: false }, bias: "Bullish", fvg: "4H S/R zone", mss_h1: "— skipped", psych: "— skipped", confirm_m15: "— skipped", exec_note: "Rushed entry" },
];

async function callClaude(system, userMsg, onChunk) {
  const res = await fetch("https://api.anthropic.com/v1/messages", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      model: "claude-sonnet-4-20250514",
      max_tokens: 1000,
      stream: true,
      system,
      messages: [{ role: "user", content: userMsg }],
    }),
  });
  const reader = res.body.getReader();
  const dec = new TextDecoder();
  let buf = "";
  while (true) {
    const { done, value } = await reader.read();
    if (done) break;
    buf += dec.decode(value, { stream: true });
    const lines = buf.split("\n");
    buf = lines.pop();
    for (const line of lines) {
      if (line.startsWith("data: ")) {
        try {
          const d = JSON.parse(line.slice(6));
          if (d.type === "content_block_delta" && d.delta?.text) onChunk(d.delta.text);
        } catch {}
      }
    }
  }
}

const SYS_COACH = `You are the AI Trading Coach for melg777v — a specialized ICT/SMC trading journal. The trader follows 8 strict rules: Monday ban, Daily bias, 4H FVG/MSS, 1H refinement, 30M psychological levels, 15M confirmation, 5M execution, B.E management at 1:1 R:R. When reviewing trades or answering questions, always reference these rules specifically. Be sharp, honest, and data-driven. Respond in 2-4 paragraphs max. If the trader missed rules, point it out clearly.`;

const SYS_REVIEW = `You are a senior ICT/SMC trading analyst reviewing a trade in the melg777v journal. The trader uses 8 rules: Monday ban, Daily bias (Rule 2), 4H FVG/MSS (Rule 3), 1H Fibo/MSS (Rule 4), 30M psychological levels (Rule 5), 15M confirmation (Rule 6), 5M execution (Rule 7), B.E at 1:1 (Rule 8). Analyze which rules were followed, which were skipped, and what to improve. Be brutally honest. Under 200 words.`;

function LiveClock() {
  const [now, setNow] = useState(new Date());
  useEffect(() => { const t = setInterval(() => setNow(new Date()), 1000); return () => clearInterval(t); }, []);
  const days = ["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"];
  const isMonday = now.getDay() === 1;
  return (
    <div style={{ textAlign: "right" }}>
      <div style={{ fontSize: 18, fontWeight: 600, fontFamily: "'JetBrains Mono', monospace", color: isMonday ? C.red : C.accentText, letterSpacing: "0.05em" }}>
        {now.toLocaleTimeString("en-GB")}
      </div>
      <div style={{ fontSize: 10, color: isMonday ? C.red : C.muted, marginTop: 2 }}>
        {isMonday ? "⛔ MONDAY — NO TRADING" : days[now.getDay()] + " · " + now.toLocaleDateString("en-GB")}
      </div>
    </div>
  );
}

function RuleChecklist({ checked, onChange, readOnly = false }) {
  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 6 }}>
      {RULES.map(r => {
        const done = checked[r.key];
        return (
          <div key={r.key} onClick={() => !readOnly && onChange(r.key, !done)}
            style={{ display: "flex", alignItems: "center", gap: 10, padding: "9px 12px", borderRadius: 6, cursor: readOnly ? "default" : "pointer", background: done ? C.greenDim : C.dim, border: `1px solid ${done ? "#22c98440" : C.border}`, transition: "all 0.15s" }}>
            <div style={{ width: 18, height: 18, borderRadius: 4, border: `1.5px solid ${done ? C.green : C.muted}`, background: done ? C.green : "transparent", display: "flex", alignItems: "center", justifyContent: "center", flexShrink: 0, transition: "all 0.15s" }}>
              {done && <span style={{ color: "#000", fontSize: 11, fontWeight: 700 }}>✓</span>}
            </div>
            <div style={{ flex: 1 }}>
              <div style={{ fontSize: 11, fontWeight: 600, color: done ? C.green : C.sub }}>{r.label}</div>
              <div style={{ fontSize: 10, color: C.muted, marginTop: 1 }}>{r.tf && <span style={{ color: C.accent, marginRight: 6 }}>[{r.tf}]</span>}{r.desc}</div>
            </div>
          </div>
        );
      })}
    </div>
  );
}

const emptyForm = () => ({
  symbol: "", direction: "LONG", entry: "", exit: "", sl: "", tp: "", size: "",
  date: new Date().toISOString().split("T")[0],
  time: new Date().toTimeString().slice(0, 5),
  strategy: "Breakout", emotion: "Confident", notes: "",
  bias: "", fvg: "", mss_h1: "", psych: "", confirm_m15: "", exec_note: "",
  rules: { monday: true, daily_bias: false, h4_structure: false, h1_refine: false, m30_psych: false, m15_confirm: false, m5_exec: false, be_managed: false }
});

export default function Melg777v() {
  const [view, setView] = useState("dashboard");
  const [trades, setTrades] = useState(SAMPLE_TRADES);
  const [showAdd, setShowAdd] = useState(false);
  const [expanded, setExpanded] = useState(null);
  const [aiReviews, setAiReviews] = useState({});
  const [aiLoading, setAiLoading] = useState({});
  const [form, setForm] = useState(emptyForm());
  const [addStep, setAddStep] = useState(1);
  const [chat, setChat] = useState([{ role: "assistant", content: "Mrhba! I'm your AI Coach for melg777v 🎯\n\nI know your 8 rules inside out. I can analyze your trades, flag rule violations, and help you improve your ICT/SMC execution. What do you want to work on?" }]);
  const [chatInput, setChatInput] = useState("");
  const [chatLoading, setChatLoading] = useState(false);
  const chatEnd = useRef(null);

  const totalPnl = trades.reduce((s, t) => s + t.pnl, 0);
  const wins = trades.filter(t => t.pnl > 0);
  const losses = trades.filter(t => t.pnl < 0);
  const winRate = Math.round((wins.length / trades.length) * 100);
  const avgRR = +(trades.reduce((s, t) => s + t.rr, 0) / trades.length).toFixed(2);
  const equity = trades.reduce((acc, t, i) => { acc.push({ d: t.date.slice(5), e: +((acc[i - 1]?.e || 10000) + t.pnl).toFixed(0) }); return acc; }, []);
  const ruleAdherence = trades.map(t => ({ sym: t.symbol, score: Math.round((Object.values(t.rules).filter(Boolean).length / 8) * 100) }));

  const doAddTrade = () => {
    const dir = form.direction === "SHORT" ? -1 : 1;
    const pnl = +((parseFloat(form.exit) - parseFloat(form.entry)) * dir * parseFloat(form.size) * 100).toFixed(0);
    const risk = Math.abs(parseFloat(form.entry) - parseFloat(form.sl));
    const rew = Math.abs(parseFloat(form.tp) - parseFloat(form.entry));
    const rr = +((rew / risk) * (pnl >= 0 ? 1 : -1)).toFixed(2);
    const newT = { ...form, id: Date.now(), entry: +form.entry, exit: +form.exit, sl: +form.sl, tp: +form.tp, size: +form.size, pnl, rr };
    setTrades(p => [...p, newT]);
    setShowAdd(false); setAddStep(1); setForm(emptyForm());
  };

  const getReview = async (t) => {
    setAiLoading(p => ({ ...p, [t.id]: true }));
    setAiReviews(p => ({ ...p, [t.id]: "" }));
    const rulesFollowed = Object.entries(t.rules).filter(([, v]) => v).map(([k]) => k).join(", ");
    const rulesMissed = Object.entries(t.rules).filter(([, v]) => !v).map(([k]) => k).join(", ");
    const msg = `Trade: ${t.symbol} ${t.direction} | ${t.date} ${t.time} | Entry:${t.entry} Exit:${t.exit} SL:${t.sl} TP:${t.tp} | P&L:$${t.pnl} R:R:${t.rr}\nRules followed: ${rulesFollowed || "none"}\nRules missed: ${rulesMissed || "none"}\nAnalysis: Bias=${t.bias}, 4H=${t.fvg}, 1H=${t.mss_h1}, 30M=${t.psych}, 15M=${t.confirm_m15}, 5M=${t.exec_note}\nNotes: ${t.notes}`;
    await callClaude(SYS_REVIEW, msg, (c) => setAiReviews(p => ({ ...p, [t.id]: (p[t.id] || "") + c })));
    setAiLoading(p => ({ ...p, [t.id]: false }));
  };

  const sendChat = async () => {
    if (!chatInput.trim() || chatLoading) return;
    const msg = chatInput.trim(); setChatInput(""); setChatLoading(true);
    setChat(p => [...p, { role: "user", content: msg }, { role: "assistant", content: "" }]);
    const ctx = `Trader stats: ${trades.length} trades, WR: ${winRate}%, AvgRR: ${avgRR}, PnL: $${totalPnl}. Last trades: ${trades.slice(-3).map(t => `${t.symbol} ${t.direction} $${t.pnl} rules:${Object.values(t.rules).filter(Boolean).length}/8`).join(" | ")}`;
    await callClaude(SYS_COACH, `Context: ${ctx}\n\nQuestion: ${msg}`, (c) => {
      setChat(p => { const u = [...p]; u[u.length - 1] = { role: "assistant", content: u[u.length - 1].content + c }; return u; });
    });
    setChatLoading(false);
  };

  useEffect(() => { chatEnd.current?.scrollIntoView({ behavior: "smooth" }); }, [chat]);

  const nav = [
    { id: "dashboard", icon: "⬡", label: "Dashboard" },
    { id: "journal", icon: "⬢", label: "Journal" },
    { id: "rules", icon: "◈", label: "My Rules" },
    { id: "ai", icon: "◎", label: "AI Coach" },
  ];

  const inp = (label, key, placeholder, type = "text", sub = null) => (
    <div>
      <div style={{ fontSize: 9, color: C.muted, marginBottom: 4, letterSpacing: "0.1em" }}>{label}</div>
      <input value={sub ? form[sub][key] : form[key]} type={type} placeholder={placeholder}
        onChange={e => sub ? setForm(p => ({ ...p, [sub]: { ...p[sub], [key]: e.target.value } })) : setForm(p => ({ ...p, [key]: e.target.value }))}
        style={{ width: "100%", background: C.dim, border: `1px solid ${C.border}`, borderRadius: 5, padding: "8px 10px", color: C.text, fontSize: 12, fontFamily: "inherit", boxSizing: "border-box" }} />
    </div>
  );

  const sel = (label, key, opts) => (
    <div>
      <div style={{ fontSize: 9, color: C.muted, marginBottom: 4, letterSpacing: "0.1em" }}>{label}</div>
      <select value={form[key]} onChange={e => setForm(p => ({ ...p, [key]: e.target.value }))}
        style={{ width: "100%", background: C.dim, border: `1px solid ${C.border}`, borderRadius: 5, padding: "8px 10px", color: C.text, fontSize: 12, fontFamily: "inherit" }}>
        {opts.map(o => <option key={o}>{o}</option>)}
      </select>
    </div>
  );

  return (
    <div style={{ background: C.bg, minHeight: "100vh", fontFamily: "'JetBrains Mono', 'Fira Code', 'Courier New', monospace", color: C.text, display: "flex" }}>
      <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@300;400;500;600;700&display=swap" rel="stylesheet" />

      {/* Sidebar */}
      <div style={{ width: 210, background: C.surface, borderRight: `1px solid ${C.border}`, display: "flex", flexDirection: "column", position: "sticky", top: 0, height: "100vh" }}>
        <div style={{ padding: "22px 20px 18px", borderBottom: `1px solid ${C.border}` }}>
          <div style={{ fontSize: 15, fontWeight: 700, color: C.accentText, letterSpacing: "0.08em" }}>melg777v</div>
          <div style={{ fontSize: 9, color: C.muted, marginTop: 2, letterSpacing: "0.12em" }}>ICT/SMC TRADING JOURNAL</div>
        </div>
        <div style={{ padding: "16px 10px", flex: 1 }}>
          {nav.map(n => (
            <button key={n.id} onClick={() => setView(n.id)} style={{
              width: "100%", display: "flex", alignItems: "center", gap: 10, padding: "9px 12px",
              background: view === n.id ? C.accentDim : "transparent",
              border: view === n.id ? `1px solid ${C.accentBorder}` : "1px solid transparent",
              borderRadius: 6, cursor: "pointer", marginBottom: 3,
              color: view === n.id ? C.accentText : C.muted, fontSize: 12, fontFamily: "inherit", transition: "all 0.15s"
            }}>
              <span style={{ fontSize: 13 }}>{n.icon}</span> {n.label}
            </button>
          ))}
        </div>
        <div style={{ padding: "14px 18px", borderTop: `1px solid ${C.border}` }}>
          <div style={{ fontSize: 9, color: C.muted, marginBottom: 3 }}>BALANCE</div>
          <div style={{ fontSize: 16, fontWeight: 700, color: totalPnl >= 0 ? C.green : C.red }}>${(10000 + totalPnl).toLocaleString()}</div>
          <div style={{ fontSize: 10, color: totalPnl >= 0 ? C.green : C.red }}>{totalPnl >= 0 ? "▲" : "▼"} ${Math.abs(totalPnl)} P&L</div>
        </div>
      </div>

      {/* Content */}
      <div style={{ flex: 1, overflow: "auto" }}>

        {/* Header bar */}
        <div style={{ padding: "16px 28px", borderBottom: `1px solid ${C.border}`, display: "flex", justifyContent: "space-between", alignItems: "center", background: C.surface, position: "sticky", top: 0, zIndex: 10 }}>
          <div style={{ fontSize: 11, color: C.muted }}>
            {view === "dashboard" && "Performance Overview"}
            {view === "journal" && "Trade Log"}
            {view === "rules" && "Trading Rules & Checklist"}
            {view === "ai" && "AI Trading Coach"}
          </div>
          <LiveClock />
        </div>

        {/* ── DASHBOARD ── */}
        {view === "dashboard" && (
          <div style={{ padding: 26 }}>
            <div style={{ display: "grid", gridTemplateColumns: "repeat(4,1fr)", gap: 10, marginBottom: 16 }}>
              {[
                { l: "WIN RATE", v: `${winRate}%`, c: C.green },
                { l: "AVG R:R", v: `${avgRR}x`, c: C.accentText },
                { l: "TRADES", v: trades.length, c: C.blue },
                { l: "NET P&L", v: `$${totalPnl}`, c: totalPnl >= 0 ? C.green : C.red },
              ].map(s => (
                <div key={s.l} style={{ background: C.card, border: `1px solid ${C.border}`, borderRadius: 8, padding: "14px 16px" }}>
                  <div style={{ fontSize: 9, color: C.muted, letterSpacing: "0.1em", marginBottom: 8 }}>{s.l}</div>
                  <div style={{ fontSize: 22, fontWeight: 700, color: s.c }}>{s.v}</div>
                </div>
              ))}
            </div>

            <div style={{ display: "grid", gridTemplateColumns: "1.7fr 1fr", gap: 12, marginBottom: 12 }}>
              <div style={{ background: C.card, border: `1px solid ${C.border}`, borderRadius: 8, padding: 18 }}>
                <div style={{ fontSize: 9, color: C.muted, letterSpacing: "0.1em", marginBottom: 14 }}>EQUITY CURVE</div>
                <ResponsiveContainer width="100%" height={170}>
                  <LineChart data={equity}>
                    <XAxis dataKey="d" tick={{ fill: C.muted, fontSize: 9 }} axisLine={false} tickLine={false} />
                    <YAxis tick={{ fill: C.muted, fontSize: 9 }} axisLine={false} tickLine={false} width={55} />
                    <Tooltip contentStyle={{ background: C.surface, border: `1px solid ${C.border}`, borderRadius: 6, fontSize: 11, fontFamily: "inherit" }} />
                    <Line type="monotone" dataKey="e" stroke={C.accentText} strokeWidth={2} dot={{ fill: C.accentText, r: 3 }} />
                  </LineChart>
                </ResponsiveContainer>
              </div>
              <div style={{ background: C.card, border: `1px solid ${C.border}`, borderRadius: 8, padding: 18 }}>
                <div style={{ fontSize: 9, color: C.muted, letterSpacing: "0.1em", marginBottom: 14 }}>RULE ADHERENCE</div>
                <ResponsiveContainer width="100%" height={170}>
                  <BarChart data={ruleAdherence} barSize={22}>
                    <XAxis dataKey="sym" tick={{ fill: C.muted, fontSize: 8 }} axisLine={false} tickLine={false} />
                    <YAxis domain={[0, 100]} tick={{ fill: C.muted, fontSize: 9 }} axisLine={false} tickLine={false} width={30} />
                    <Tooltip contentStyle={{ background: C.surface, border: `1px solid ${C.border}`, borderRadius: 6, fontSize: 11 }} formatter={(v) => [`${v}%`, "Rules"]} />
                    <Bar dataKey="score" radius={[4, 4, 0, 0]}>
                      {ruleAdherence.map((r, i) => <Cell key={i} fill={r.score >= 80 ? C.green : r.score >= 50 ? C.accentText : C.red} />)}
                    </Bar>
                  </BarChart>
                </ResponsiveContainer>
              </div>
            </div>

            <div style={{ background: C.card, border: `1px solid ${C.border}`, borderRadius: 8, padding: 18 }}>
              <div style={{ fontSize: 9, color: C.muted, letterSpacing: "0.1em", marginBottom: 12 }}>RECENT TRADES</div>
              <table style={{ width: "100%", borderCollapse: "collapse", fontSize: 11 }}>
                <thead>
                  <tr style={{ borderBottom: `1px solid ${C.border}` }}>
                    {["DATE/TIME", "SYMBOL", "DIR", "P&L", "R:R", "RULES ✓", "STATUS"].map(h => (
                      <th key={h} style={{ padding: "5px 8px", textAlign: "left", color: C.muted, fontWeight: 500, fontSize: 9, letterSpacing: "0.07em" }}>{h}</th>
                    ))}
                  </tr>
                </thead>
                <tbody>
                  {trades.slice().reverse().map(t => {
                    const score = Object.values(t.rules).filter(Boolean).length;
                    const beHit = t.rules.be_managed;
                    return (
                      <tr key={t.id} style={{ borderBottom: `1px solid ${C.border}22` }}>
                        <td style={{ padding: "8px 8px", color: C.muted }}>{t.date.slice(5)} {t.time}</td>
                        <td style={{ padding: "8px 8px", fontWeight: 600 }}>{t.symbol}</td>
                        <td style={{ padding: "8px 8px", color: t.direction === "LONG" ? C.green : C.red, fontSize: 10 }}>{t.direction}</td>
                        <td style={{ padding: "8px 8px", fontWeight: 700, color: t.pnl >= 0 ? C.green : C.red }}>{t.pnl >= 0 ? "+" : ""}${t.pnl}</td>
                        <td style={{ padding: "8px 8px", color: t.rr >= 0 ? C.green : C.red }}>{t.rr}R</td>
                        <td style={{ padding: "8px 8px" }}>
                          <span style={{ color: score >= 7 ? C.green : score >= 5 ? C.accentText : C.red }}>{score}/8</span>
                        </td>
                        <td style={{ padding: "8px 8px" }}>
                          {beHit ? <span style={{ color: C.green, fontSize: 10 }}>B.E ✓</span> : <span style={{ color: C.muted, fontSize: 10 }}>—</span>}
                        </td>
                      </tr>
                    );
                  })}
                </tbody>
              </table>
            </div>
          </div>
        )}

        {/* ── JOURNAL ── */}
        {view === "journal" && (
          <div style={{ padding: 26 }}>
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 20 }}>
              <div style={{ fontSize: 13, fontWeight: 600 }}>All Trades — {trades.length}</div>
              <button onClick={() => { setShowAdd(true); setAddStep(1); }} style={{ background: C.accentText, color: "#0a0400", border: "none", borderRadius: 6, padding: "9px 18px", fontSize: 11, fontWeight: 700, cursor: "pointer", fontFamily: "inherit", letterSpacing: "0.05em" }}>+ LOG TRADE</button>
            </div>

            {/* ADD TRADE MODAL */}
            {showAdd && (
              <div style={{ position: "fixed", inset: 0, background: "#000c", zIndex: 200, display: "flex", alignItems: "center", justifyContent: "center" }}>
                <div style={{ background: C.surface, border: `1px solid ${C.border}`, borderRadius: 10, padding: 26, width: 560, maxHeight: "88vh", overflow: "auto" }}>
                  {/* Step indicator */}
                  <div style={{ display: "flex", gap: 6, marginBottom: 20 }}>
                    {[1, 2, 3].map(s => (
                      <div key={s} onClick={() => setAddStep(s)} style={{ flex: 1, height: 3, borderRadius: 2, background: addStep >= s ? C.accentText : C.border, cursor: "pointer", transition: "background 0.2s" }} />
                    ))}
                  </div>
                  <div style={{ fontSize: 13, fontWeight: 600, marginBottom: 4 }}>
                    {addStep === 1 && "Step 1 — Trade Details"}
                    {addStep === 2 && "Step 2 — Multi-TF Analysis"}
                    {addStep === 3 && "Step 3 — Rule Checklist"}
                  </div>
                  <div style={{ fontSize: 10, color: C.muted, marginBottom: 18 }}>
                    {addStep === 1 && "Enter execution data"}
                    {addStep === 2 && "Document your ICT/SMC analysis per timeframe"}
                    {addStep === 3 && "Check all rules before confirming"}
                  </div>

                  {addStep === 1 && (
                    <div style={{ display: "flex", flexDirection: "column", gap: 12 }}>
                      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr 1fr", gap: 10 }}>
                        {inp("SYMBOL", "symbol", "XAU/USD")}
                        {inp("DATE", "date", "", "date")}
                        {inp("TIME", "time", "09:30", "time")}
                      </div>
                      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 10 }}>
                        {sel("DIRECTION", "direction", ["LONG", "SHORT"])}
                        {sel("STRATEGY", "strategy", ["Breakout", "Reversal", "Trend Follow", "Scalp", "FVG Fill"])}
                        {inp("ENTRY", "entry", "1.0850")}
                        {inp("EXIT", "exit", "1.0920")}
                        {inp("STOP LOSS", "sl", "1.0820")}
                        {inp("TAKE PROFIT", "tp", "1.0950")}
                        {inp("SIZE (LOTS)", "size", "1.0")}
                        {sel("EMOTION", "emotion", ["Confident", "Calm", "Patient", "FOMO", "Anxious", "Revenge"])}
                      </div>
                      <div>
                        <div style={{ fontSize: 9, color: C.muted, marginBottom: 4, letterSpacing: "0.1em" }}>TRADE NOTES</div>
                        <textarea value={form.notes} onChange={e => setForm(p => ({ ...p, notes: e.target.value }))} placeholder="General trade narrative..." style={{ width: "100%", background: C.dim, border: `1px solid ${C.border}`, borderRadius: 5, padding: "8px 10px", color: C.text, fontSize: 12, fontFamily: "inherit", height: 70, resize: "vertical", boxSizing: "border-box" }} />
                      </div>
                    </div>
                  )}

                  {addStep === 2 && (
                    <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
                      {[
                        { label: "DAILY BIAS [Rule 2]", key: "bias", ph: "Bullish — targeting 3350, previous day bearish close" },
                        { label: "4H FVG / MSS / S·R [Rule 3]", key: "fvg", ph: "FVG identified at 3275–3285, 4H BOS to upside" },
                        { label: "1H MSS / RETEST / FIBO [Rule 4]", key: "mss_h1", ph: "1H MSS confirmed, retest of broken structure" },
                        { label: "30MIN PSYCH LEVELS [Rule 5]", key: "psych", ph: "3300 respected 3x, round number confluence" },
                        { label: "15MIN CONFIRMATION [Rule 6]", key: "confirm_m15", ph: "Bullish engulfing on 15M with volume spike" },
                        { label: "5MIN EXECUTION [Rule 7]", key: "exec_note", ph: "5M MSS to upside, entry on close of candle" },
                      ].map(f => (
                        <div key={f.key}>
                          <div style={{ fontSize: 9, color: C.muted, marginBottom: 4, letterSpacing: "0.1em" }}>{f.label}</div>
                          <input value={form[f.key]} placeholder={f.ph} onChange={e => setForm(p => ({ ...p, [f.key]: e.target.value }))}
                            style={{ width: "100%", background: C.dim, border: `1px solid ${C.border}`, borderRadius: 5, padding: "8px 10px", color: C.text, fontSize: 11, fontFamily: "inherit", boxSizing: "border-box" }} />
                        </div>
                      ))}
                    </div>
                  )}

                  {addStep === 3 && (
                    <div>
                      {new Date(form.date).getDay() === 1 && (
                        <div style={{ background: C.redDim, border: `1px solid ${C.red}44`, borderRadius: 6, padding: "10px 14px", marginBottom: 14, fontSize: 11, color: C.red }}>
                          ⛔ WARNING: This trade is logged on a Monday. Rule 1 violation!
                        </div>
                      )}
                      <RuleChecklist checked={form.rules} onChange={(k, v) => setForm(p => ({ ...p, rules: { ...p.rules, [k]: v } }))} />
                    </div>
                  )}

                  <div style={{ display: "flex", gap: 10, marginTop: 20 }}>
                    {addStep > 1 && <button onClick={() => setAddStep(s => s - 1)} style={{ flex: 1, background: "transparent", color: C.muted, border: `1px solid ${C.border}`, borderRadius: 6, padding: 10, fontSize: 12, cursor: "pointer", fontFamily: "inherit" }}>← BACK</button>}
                    {addStep < 3 && <button onClick={() => setAddStep(s => s + 1)} style={{ flex: 1, background: C.accentText, color: "#000", border: "none", borderRadius: 6, padding: 10, fontSize: 12, fontWeight: 700, cursor: "pointer", fontFamily: "inherit" }}>NEXT →</button>}
                    {addStep === 3 && <button onClick={doAddTrade} style={{ flex: 1, background: C.green, color: "#000", border: "none", borderRadius: 6, padding: 10, fontSize: 12, fontWeight: 700, cursor: "pointer", fontFamily: "inherit" }}>✓ CONFIRM TRADE</button>}
                    <button onClick={() => { setShowAdd(false); setAddStep(1); setForm(emptyForm()); }} style={{ background: "transparent", color: C.muted, border: `1px solid ${C.border}`, borderRadius: 6, padding: "10px 16px", fontSize: 12, cursor: "pointer", fontFamily: "inherit" }}>✕</button>
                  </div>
                </div>
              </div>
            )}

            <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
              {trades.slice().reverse().map(t => {
                const score = Object.values(t.rules).filter(Boolean).length;
                const open = expanded === t.id;
                return (
                  <div key={t.id} style={{ background: C.card, border: `1px solid ${open ? C.accentBorder : C.border}`, borderRadius: 8, overflow: "hidden" }}>
                    <div style={{ display: "flex", gap: 12, padding: "13px 16px", cursor: "pointer", alignItems: "center" }} onClick={() => setExpanded(open ? null : t.id)}>
                      <div style={{ width: 44, height: 44, borderRadius: 6, background: t.pnl >= 0 ? C.greenDim : C.redDim, border: `1px solid ${t.pnl >= 0 ? "#22c98440" : "#e8454540"}`, display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", flexShrink: 0 }}>
                        <div style={{ fontSize: 8, fontWeight: 700, color: t.direction === "LONG" ? C.green : C.red }}>{t.direction}</div>
                        <div style={{ fontSize: 9, color: t.pnl >= 0 ? C.green : C.red, fontWeight: 700 }}>{t.rr}R</div>
                      </div>
                      <div style={{ flex: 1 }}>
                        <div style={{ display: "flex", gap: 7, alignItems: "center", flexWrap: "wrap" }}>
                          <span style={{ fontWeight: 700, fontSize: 13 }}>{t.symbol}</span>
                          <span style={{ fontSize: 9, color: C.muted, background: C.dim, padding: "2px 6px", borderRadius: 3 }}>{t.strategy}</span>
                          <span style={{ fontSize: 9, color: t.emotion === "FOMO" || t.emotion === "Revenge" || t.emotion === "Anxious" ? C.red : C.muted, background: C.dim, padding: "2px 6px", borderRadius: 3 }}>{t.emotion}</span>
                          <span style={{ fontSize: 9, color: score >= 7 ? C.green : score >= 5 ? C.accentText : C.red }}>{score}/8 rules</span>
                          {t.rules.be_managed && <span style={{ fontSize: 9, color: C.green, background: C.greenDim, padding: "2px 6px", borderRadius: 3 }}>B.E ✓</span>}
                        </div>
                        <div style={{ fontSize: 10, color: C.muted, marginTop: 3 }}>{t.date} {t.time}</div>
                      </div>
                      <div style={{ textAlign: "right", flexShrink: 0 }}>
                        <div style={{ fontSize: 15, fontWeight: 700, color: t.pnl >= 0 ? C.green : C.red }}>{t.pnl >= 0 ? "+" : ""}${t.pnl}</div>
                        <div style={{ fontSize: 9, color: C.muted }}>{t.entry} → {t.exit}</div>
                      </div>
                    </div>

                    {open && (
                      <div style={{ borderTop: `1px solid ${C.border}`, padding: "16px 16px" }}>
                        <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16, marginBottom: 16 }}>
                          <div>
                            <div style={{ fontSize: 9, color: C.muted, marginBottom: 10, letterSpacing: "0.1em" }}>MULTI-TF ANALYSIS</div>
                            {[
                              { l: "Daily Bias", v: t.bias },
                              { l: "4H Structure", v: t.fvg },
                              { l: "1H Refinement", v: t.mss_h1 },
                              { l: "30M Psych", v: t.psych },
                              { l: "15M Confirm", v: t.confirm_m15 },
                              { l: "5M Execution", v: t.exec_note },
                            ].map(r => (
                              <div key={r.l} style={{ display: "flex", gap: 8, marginBottom: 5, fontSize: 11 }}>
                                <span style={{ color: C.muted, minWidth: 90 }}>{r.l}</span>
                                <span style={{ color: C.text }}>{r.v || "—"}</span>
                              </div>
                            ))}
                          </div>
                          <div>
                            <div style={{ fontSize: 9, color: C.muted, marginBottom: 10, letterSpacing: "0.1em" }}>RULE CHECKLIST</div>
                            <RuleChecklist checked={t.rules} readOnly />
                          </div>
                        </div>
                        {t.notes && <div style={{ fontSize: 11, color: C.sub, marginBottom: 12, fontStyle: "italic" }}>"{t.notes}"</div>}
                        {!aiReviews[t.id] && !aiLoading[t.id] && (
                          <button onClick={() => getReview(t)} style={{ background: C.accentDim, color: C.accentText, border: `1px solid ${C.accentBorder}`, borderRadius: 5, padding: "7px 14px", fontSize: 11, cursor: "pointer", fontFamily: "inherit" }}>◎ AI Trade Review</button>
                        )}
                        {aiLoading[t.id] && <div style={{ fontSize: 11, color: C.accentText }}>Analyzing your trade...</div>}
                        {aiReviews[t.id] && (
                          <div style={{ background: C.accentDim, border: `1px solid ${C.accentBorder}`, borderRadius: 6, padding: "12px 14px", fontSize: 11, lineHeight: 1.75, marginTop: 8, whiteSpace: "pre-wrap", color: C.text }}>
                            <div style={{ fontSize: 9, color: C.accentText, marginBottom: 6, letterSpacing: "0.1em" }}>◎ AI REVIEW</div>
                            {aiReviews[t.id]}
                          </div>
                        )}
                      </div>
                    )}
                  </div>
                );
              })}
            </div>
          </div>
        )}

        {/* ── RULES PAGE ── */}
        {view === "rules" && (
          <div style={{ padding: 26, maxWidth: 640 }}>
            <div style={{ fontSize: 13, fontWeight: 600, marginBottom: 4 }}>Trading Rules & Execution Checklist</div>
            <div style={{ fontSize: 11, color: C.muted, marginBottom: 22 }}>These 8 rules govern every trade in melg777v. No exceptions.</div>
            <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
              {RULES.map(r => (
                <div key={r.key} style={{ background: C.card, border: `1px solid ${C.border}`, borderRadius: 8, padding: "16px 18px" }}>
                  <div style={{ display: "flex", gap: 12, alignItems: "flex-start" }}>
                    <div style={{ width: 30, height: 30, borderRadius: 6, background: C.accentDim, border: `1px solid ${C.accentBorder}`, display: "flex", alignItems: "center", justifyContent: "center", flexShrink: 0 }}>
                      <span style={{ fontSize: 12, fontWeight: 700, color: C.accentText }}>{r.id}</span>
                    </div>
                    <div>
                      <div style={{ fontSize: 12, fontWeight: 600, color: C.accentText }}>{r.label}</div>
                      {r.tf && <div style={{ fontSize: 10, color: C.accent, marginTop: 2 }}>Timeframe: {r.tf}</div>}
                      <div style={{ fontSize: 11, color: C.sub, marginTop: 4, lineHeight: 1.6 }}>{r.desc}</div>
                    </div>
                  </div>
                </div>
              ))}
            </div>
            <div style={{ marginTop: 20, background: C.card, border: `1px solid ${C.accentBorder}`, borderRadius: 8, padding: "14px 18px" }}>
              <div style={{ fontSize: 9, color: C.accentText, marginBottom: 6, letterSpacing: "0.1em" }}>RULE ADHERENCE STATS</div>
              {trades.map(t => {
                const s = Object.values(t.rules).filter(Boolean).length;
                return (
                  <div key={t.id} style={{ display: "flex", gap: 10, alignItems: "center", marginBottom: 6, fontSize: 11 }}>
                    <span style={{ minWidth: 90 }}>{t.symbol} {t.date.slice(5)}</span>
                    <div style={{ flex: 1, height: 6, background: C.dim, borderRadius: 3, overflow: "hidden" }}>
                      <div style={{ width: `${(s / 8) * 100}%`, height: "100%", background: s >= 7 ? C.green : s >= 5 ? C.accentText : C.red, borderRadius: 3, transition: "width 0.3s" }} />
                    </div>
                    <span style={{ color: s >= 7 ? C.green : s >= 5 ? C.accentText : C.red, minWidth: 30 }}>{s}/8</span>
                  </div>
                );
              })}
            </div>
          </div>
        )}

        {/* ── AI COACH ── */}
        {view === "ai" && (
          <div style={{ padding: 26, display: "flex", flexDirection: "column", height: "calc(100vh - 57px)" }}>
            <div style={{ display: "grid", gridTemplateColumns: "repeat(3,1fr)", gap: 8, marginBottom: 16 }}>
              {[
                "Which rule do I break most often?",
                "Analyze my last 3 trades",
                "How can I improve my R:R?",
              ].map(q => (
                <button key={q} onClick={() => setChatInput(q)} style={{ background: C.card, border: `1px solid ${C.border}`, borderRadius: 6, padding: "9px 12px", cursor: "pointer", textAlign: "left", fontFamily: "inherit", fontSize: 11, color: C.muted, display: "flex", gap: 7, alignItems: "center" }}>
                  <span style={{ color: C.accentText }}>◎</span>{q}
                </button>
              ))}
            </div>
            <div style={{ flex: 1, background: C.card, border: `1px solid ${C.border}`, borderRadius: 8, display: "flex", flexDirection: "column", overflow: "hidden" }}>
              <div style={{ flex: 1, overflow: "auto", padding: "18px 18px 8px" }}>
                {chat.map((m, i) => (
                  <div key={i} style={{ marginBottom: 14, display: "flex", justifyContent: m.role === "user" ? "flex-end" : "flex-start" }}>
                    <div style={{
                      maxWidth: "80%", padding: "11px 14px", borderRadius: 8, fontSize: 12, lineHeight: 1.75, whiteSpace: "pre-wrap",
                      background: m.role === "user" ? C.accentText : C.surface,
                      color: m.role === "user" ? "#0a0400" : C.text,
                      border: m.role === "assistant" ? `1px solid ${C.border}` : "none",
                    }}>
                      {m.role === "assistant" && <div style={{ fontSize: 9, color: C.accentText, marginBottom: 5, letterSpacing: "0.1em" }}>◎ AI COACH</div>}
                      {m.content || (chatLoading && i === chat.length - 1 ? <span style={{ color: C.accentText }}>▋</span> : "")}
                    </div>
                  </div>
                ))}
                <div ref={chatEnd} />
              </div>
              <div style={{ padding: "12px 14px", borderTop: `1px solid ${C.border}`, display: "flex", gap: 10 }}>
                <input value={chatInput} onChange={e => setChatInput(e.target.value)} onKeyDown={e => e.key === "Enter" && sendChat()}
                  placeholder="Ask about your rules, setups, psychology..."
                  style={{ flex: 1, background: C.dim, border: `1px solid ${C.border}`, borderRadius: 6, padding: "9px 12px", color: C.text, fontSize: 12, fontFamily: "inherit" }} />
                <button onClick={sendChat} disabled={chatLoading} style={{ background: C.accentText, color: "#000", border: "none", borderRadius: 6, padding: "9px 18px", fontSize: 11, fontWeight: 700, cursor: "pointer", fontFamily: "inherit" }}>SEND</button>
              </div>
            </div>
          </div>
        )}

      </div>
    </div>
  );
}
