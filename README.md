# Meu-app-financeiro
import { useState, useEffect, useMemo } from "react";
import {
  AreaChart, Area, XAxis, YAxis, CartesianGrid,
  Tooltip, ResponsiveContainer, PieChart, Pie, Cell,
} from "recharts";

// ─── DESIGN TOKENS ────────────────────────────────────────────────────────────
const T = {
  bg:        "#0A0A0F",
  surface:   "#12121A",
  card:      "#1A1A26",
  border:    "#2A2A3D",
  accent:    "#7C5CFC",
  accentSoft:"#9B7DFF",
  gold:      "#F0C05A",
  green:     "#4ADE80",
  red:       "#F87171",
  orange:    "#FB923C",
  text:      "#F0EEF8",
  muted:     "#8B89A0",
  subtle:    "#3D3B55",
};

const fmt = (v) =>
  new Intl.NumberFormat("pt-BR", { style: "currency", currency: "BRL" }).format(v);
const fmtShort = (v) => {
  if (Math.abs(v) >= 1000) return `R$${(v / 1000).toFixed(1)}k`;
  return `R$${v.toFixed(0)}`;
};
const fmtDate = (iso) =>
  new Date(iso + "T12:00:00").toLocaleDateString("pt-BR", { day: "2-digit", month: "short", year: "numeric" });

const INCOME_CATS  = ["Serviço prestado","Projeto","Consultoria","Freelance","Recorrente","Outros"];
const EXPENSE_CATS = ["Alimentação","Moradia","Transporte","Saúde","Educação","Lazer","Ferramentas","Marketing","Impostos","Outros"];
const COMMIT_CATS  = ["Dívida","Fatura","Aluguel","Imposto","Parcela","Assinatura","Mensalidade","Outros"];
const MONTHS = ["Jan","Fev","Mar","Abr","Mai","Jun","Jul","Ago","Set","Out","Nov","Dez"];

// ─── STORAGE ──────────────────────────────────────────────────────────────────
const STORE_KEY = "financeapp_v3";
const GEMINI_KEY_STORAGE = "gemini_api_key";
const load = () => {
  try { const d = localStorage.getItem(STORE_KEY); return d ? JSON.parse(d) : null; }
  catch { return null; }
};
const save = (data) => {
  try { localStorage.setItem(STORE_KEY, JSON.stringify(data)); } catch {}
};

// ─── AI CALLS ─────────────────────────────────────────────────────────────────
async function callAI(systemPrompt, userMessage, history = []) {
  const apiKey = localStorage.getItem(GEMINI_KEY_STORAGE);
  if (!apiKey) throw new Error("API Key ausente");

  const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=${apiKey}`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      system_instruction: { parts: [{ text: systemPrompt }] },
      contents: [
        ...history.map(m => ({
          role: m.role === "assistant" ? "model" : "user",
          parts: [{ text: m.content }]
        })),
        { role: "user", parts: [{ text: userMessage }] }
      ],
      generationConfig: { maxOutputTokens: 1000 }
    }),
  });
  const data = await res.json();
  if (data.error) throw new Error(data.error.message);
  return data.candidates?.[0]?.content?.parts?.[0]?.text || "Sem resposta da IA.";
}

async function callAIWithSearch(systemPrompt, userMessage, history = []) {
  const apiKey = localStorage.getItem(GEMINI_KEY_STORAGE);
  if (!apiKey) throw new Error("API Key ausente");

  const res = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=${apiKey}`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      system_instruction: { parts: [{ text: systemPrompt }] },
      contents: [
        ...history.map(m => ({
          role: m.role === "assistant" ? "model" : "user",
          parts: [{ text: m.content }]
        })),
        { role: "user", parts: [{ text: userMessage }] }
      ],
      tools: [{ google_search_retrieval: {} }],
      generationConfig: { maxOutputTokens: 1000 }
    }),
  });
  const data = await res.json();
  if (data.error) throw new Error(data.error.message);
  return data.candidates?.[0]?.content?.parts?.[0]?.text || "Sem resposta da IA.";
}

function buildFinancialContext(transactions, commitments = []) {
  const now = new Date();
  const thisMonth = transactions.filter(t => {
    const d = new Date(t.date);
    return d.getMonth() === now.getMonth() && d.getFullYear() === now.getFullYear();
  });
  const income  = thisMonth.filter(t => t.type === "income").reduce((s,t) => s+t.amount, 0);
  const expense = thisMonth.filter(t => t.type === "expense").reduce((s,t) => s+t.amount, 0);
  const byCategory = {};
  thisMonth.filter(t => t.type === "expense").forEach(t => {
    byCategory[t.category] = (byCategory[t.category]||0) + t.amount;
  });
  const catStr = Object.entries(byCategory).map(([k,v]) => `${k}: ${fmt(v)}`).join(", ");
  const daysInMonth = new Date(now.getFullYear(), now.getMonth()+1, 0).getDate();
  const daysPassed = now.getDate();
  const dailyAvgExpense = daysPassed > 0 ? expense / daysPassed : 0;
  const projectedExpense = dailyAvgExpense * daysInMonth;
  const pendingCommitments = commitments.filter(c => !c.paid);
  const totalPending = pendingCommitments.reduce((s,c) => s+c.amount, 0);
  const comStr = pendingCommitments.map(c => `${c.title} (${fmt(c.amount)}, vence ${fmtDate(c.dueDate)})`).join("; ");
  return `Contexto financeiro da usuária (autônoma, sem renda fixa):
- Mês atual: ${MONTHS[now.getMonth()]}/${now.getFullYear()}
- Receitas este mês: ${fmt(income)}
- Despesas este mês: ${fmt(expense)}
- Saldo atual: ${fmt(income - expense)}
- Gastos por categoria: ${catStr || "nenhum ainda"}
- Média diária de gastos: ${fmt(dailyAvgExpense)}
- Projeção de gastos no mês: ${fmt(projectedExpense)}
- Compromissos futuros pendentes: ${totalPending > 0 ? comStr : "nenhum"}
- Total comprometido futuro: ${fmt(totalPending)}
- Saldo real (descontando futuros): ${fmt(income - expense - totalPending)}`;
}

// ─── SHARED UI ────────────────────────────────────────────────────────────────
function GlassCard({ children, style = {}, onClick }) {
  return (
    <div onClick={onClick} style={{
      background: T.card, border: `1px solid ${T.border}`,
      borderRadius: 20, padding: "20px", ...style,
      cursor: onClick ? "pointer" : "default",
    }}>{children}</div>
  );
}
function Badge({ label, color }) {
  return (
    <span style={{
      background: color+"22", color, border: `1px solid ${color}44`,
      borderRadius: 8, padding: "2px 10px", fontSize: 11, fontWeight: 700, letterSpacing: 0.5,
    }}>{label}</span>
  );
}
function Pill({ children, active, onClick }) {
  return (
    <button onClick={onClick} style={{
      background: active ? T.accent : T.surface,
      color: active ? "#fff" : T.muted,
      border: `1px solid ${active ? T.accent : T.border}`,
      borderRadius: 100, padding: "8px 18px", fontSize: 13,
      fontWeight: active ? 700 : 400, cursor: "pointer",
      transition: "all 0.2s", whiteSpace: "nowrap",
    }}>{children}</button>
  );
}

// ─── ADD TRANSACTION MODAL ────────────────────────────────────────────────────
function AddModal({ type, onClose, onSave }) {
  const [form, setForm] = useState({
    type, amount: "", category: "", description: "",
    date: new Date().toISOString().split("T")[0],
  });
  const cats = type === "income" ? INCOME_CATS : EXPENSE_CATS;
  const handle = (k,v) => setForm(f => ({ ...f, [k]: v }));
  return (
    <div style={{
      position: "fixed", inset: 0, background: "#000000CC",
      display: "flex", alignItems: "flex-end", justifyContent: "center",
      zIndex: 1000, backdropFilter: "blur(8px)",
    }}>
      <div style={{
        background: T.surface, border: `1px solid ${T.border}`,
        borderRadius: "28px 28px 0 0", padding: "32px 24px 48px",
        width: "100%", maxWidth: 480,
      }}>
        <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:28 }}>
          <div>
            <div style={{ fontSize:11, color:T.muted, letterSpacing:1, marginBottom:4, textTransform:"uppercase" }}>
              {type === "income" ? "Nova Entrada" : "Nova Saída"}
            </div>
            <div style={{ fontSize:22, fontWeight:700, color:T.text }}>
              {type === "income" ? "💰 Receita" : "💸 Despesa"}
            </div>
          </div>
          <button onClick={onClose} style={{ background:T.card, border:`1px solid ${T.border}`, borderRadius:12, width:36, height:36, color:T.muted, cursor:"pointer", fontSize:18 }}>✕</button>
        </div>
        <div style={{ marginBottom:16 }}>
          <label style={{ fontSize:11, color:T.muted, letterSpacing:0.8, display:"block", marginBottom:8, textTransform:"uppercase" }}>Valor</label>
          <div style={{ position:"relative" }}>
            <span style={{ position:"absolute", left:16, top:"50%", transform:"translateY(-50%)", color: type==="income"?T.green:T.red, fontWeight:700, fontSize:18 }}>R$</span>
            <input type="number" placeholder="0,00" value={form.amount} onChange={e=>handle("amount",e.target.value)}
              style={{ width:"100%", background:T.card, border:`1px solid ${T.border}`, borderRadius:14, padding:"16px 16px 16px 48px", color:T.text, fontSize:24, fontWeight:700, boxSizing:"border-box", outline:"none" }} />
          </div>
        </div>
        <div style={{ marginBottom:16 }}>
          <label style={{ fontSize:11, color:T.muted, letterSpacing:0.8, display:"block", marginBottom:8, textTransform:"uppercase" }}>Categoria</label>
          <div style={{ display:"flex", flexWrap:"wrap", gap:8 }}>
            {cats.map(c => (
              <button key={c} onClick={() => handle("category",c)} style={{
                background: form.category===c ? T.accent : T.card,
                color: form.category===c ? "#fff" : T.muted,
                border: `1px solid ${form.category===c ? T.accent : T.border}`,
                borderRadius:10, padding:"8px 14px", fontSize:13, cursor:"pointer",
              }}>{c}</button>
            ))}
          </div>
        </div>
        <div style={{ marginBottom:16 }}>
          <label style={{ fontSize:11, color:T.muted, letterSpacing:0.8, display:"block", marginBottom:8, textTransform:"uppercase" }}>Descrição</label>
          <input type="text" placeholder="Ex: Projeto de identidade visual..." value={form.description} onChange={e=>handle("description",e.target.value)}
            style={{ width:"100%", background:T.card, border:`1px solid ${T.border}`, borderRadius:14, padding:"14px 16px", color:T.text, fontSize:15, boxSizing:"border-box", outline:"none" }} />
        </div>
        <div style={{ marginBottom:28 }}>
          <label style={{ fontSize:11, color:T.muted, letterSpacing:0.8, display:"block", marginBottom:8, textTransform:"uppercase" }}>Data</label>
          <input type="date" value={form.date} onChange={e=>handle("date",e.target.value)}
            style={{ width:"100%", background:T.card, border:`1px solid ${T.border}`, borderRadius:14, padding:"14px 16px", color:T.text, fontSize:15, boxSizing:"border-box", outline:"none", colorScheme:"dark" }} />
        </div>
        <button onClick={() => { if(!form.amount||!form.category) return; onSave({...form, amount:parseFloat(form.amount), id:Date.now()}); onClose(); }}
          style={{ width:"100%", background:`linear-gradient(135deg,${T.accent},${T.accentSoft})`, border:"none", borderRadius:16, padding:"18px", color:"#fff", fontSize:17, fontWeight:700, cursor:"pointer" }}>
          Salvar Lançamento
        </button>
      </div>
    </div>
  );
}

// ─── ADD COMMITMENT MODAL ─────────────────────────────────────────────────────
function AddCommitmentModal({ onClose, onSave, editing }) {
  const [form, setForm] = useState(editing || {
    title: "", amount: "", category: "", dueDate: "", notes: "", alertDays: "3",
  });
  const handle = (k,v) => setForm(f => ({ ...f, [k]: v }));

  return (
    <div style={{
      position:"fixed", inset:0, background:"#000000CC",
      display:"flex", alignItems:"flex-end", justifyContent:"center",
      zIndex:1000, backdropFilter:"blur(8px)",
    }}>
      <div style={{
        background:T.surface, border:`1px solid ${T.border}`,
        borderRadius:"28px 28px 0 0", padding:"32px 24px 48px",
        width:"100%", maxWidth:480, maxHeight:"90vh", overflowY:"auto",
      }}>
        <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:28 }}>
          <div>
            <div style={{ fontSize:11, color:T.muted, letterSpacing:1, marginBottom:4, textTransform:"uppercase" }}>Planejamento</div>
            <div style={{ fontSize:22, fontWeight:700, color:T.text }}>📅 Compromisso Futuro</div>
          </div>
          <button onClick={onClose} style={{ background:T.card, border:`1px solid ${T.border}`, borderRadius:12, width:36, height:36, color:T.muted, cursor:"pointer", fontSize:18 }}>✕</button>
        </div>

        {/* Title */}
        <div style={{ marginBottom:16 }}>
          <label style={{ fontSize:11, color:T.muted, letterSpacing:0.8, display:"block", marginBottom:8, textTransform:"uppercase" }}>Nome do compromisso</label>
          <input type="text" placeholder="Ex: Fatura do cartão, Aluguel, DARF..." value={form.title} onChange={e=>handle("title",e.target.value)}
            style={{ width:"100%", background:T.card, border:`1px solid ${T.border}`, borderRadius:14, padding:"14px 16px", color:T.text, fontSize:15, boxSizing:"border-box", outline:"none" }} />
        </div>

        {/* Amount */}
        <div style={{ marginBottom:16 }}>
          <label style={{ fontSize:11, color:T.muted, letterSpacing:0.8, display:"block", marginBottom:8, textTransform:"uppercase" }}>Valor</label>
          <div style={{ position:"relative" }}>
            <span style={{ position:"absolute", left:16, top:"50%", transform:"translateY(-50%)", color:T.orange, fontWeight:700, fontSize:18 }}>R$</span>
            <input type="number" placeholder="0,00" value={form.amount} onChange={e=>handle("amount",e.target.value)}
              style={{ width:"100%", background:T.card, border:`1px solid ${T.border}`, borderRadius:14, padding:"16px 16px 16px 48px", color:T.text, fontSize:24, fontWeight:700, boxSizing:"border-box", outline:"none" }} />
          </div>
        </div>

        {/* Category */}
        <div style={{ marginBottom:16 }}>
          <label style={{ fontSize:11, color:T.muted, letterSpacing:0.8, display:"block", marginBottom:8, textTransform:"uppercase" }}>Categoria</label>
          <div style={{ display:"flex", flexWrap:"wrap", gap:8 }}>
            {COMMIT_CATS.map(c => (
              <button key={c} onClick={() => handle("category",c)} style={{
                background: form.category===c ? T.orange : T.card,
                color: form.category===c ? "#fff" : T.muted,
                border:`1px solid ${form.category===c ? T.orange : T.border}`,
                borderRadius:10, padding:"8px 14px", fontSize:13, cursor:"pointer",
              }}>{c}</button>
            ))}
          </div>
        </div>

        {/* Due date */}
        <div style={{ marginBottom:16 }}>
          <label style={{ fontSize:11, color:T.muted, letterSpacing:0.8, display:"block", marginBottom:8, textTransform:"uppercase" }}>Data de vencimento</label>
          <input type="date" value={form.dueDate} onChange={e=>handle("dueDate",e.target.value)}
            style={{ width:"100%", background:T.card, border:`1px solid ${T.border}`, borderRadius:14, padding:"14px 16px", color:T.text, fontSize:15, boxSizing:"border-box", outline:"none", colorScheme:"dark" }} />
        </div>

        {/* Alert days */}
        <div style={{ marginBottom:16 }}>          <label style={{ fontSize:11, color:T.muted, letterSpacing:0.8, display:"block", marginBottom:8, textTransform:"u
(Content truncated due to size limit. Use line ranges to read remaining content)
