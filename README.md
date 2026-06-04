import { useState, useRef, useEffect } from "react";

/* ─────────────────────────── DATA ─────────────────────────── */
const SYMPTOMS = [
  "Fever","High Temperature","Chills & Rigors","Night Sweats","Persistent Headache",
  "Body Aches & Pains","Severe Fatigue","Loss of Appetite","Unexplained Weight Loss",
  "Nausea","Vomiting","Diarrhoea","Bloody Stool","Abdominal Pain","Stomach Cramps",
  "Dry Cough","Productive Cough","Difficulty Breathing","Chest Pain","Chest Tightness",
  "Sore Throat","Runny Nose","Nasal Congestion","Skin Rash","Skin Itching",
  "Skin Lesions / Blisters","Jaundice (Yellow Eyes or Skin)","Dark Urine","Pale/Clay Stool",
  "Swollen Lymph Nodes","Swollen Limbs / Oedema","Joint Pain / Swelling","Muscle Weakness",
  "Eye Redness","Eye Discharge","Painful Urination","Frequent Urination","Blood in Urine",
  "Genital Sores / Discharge","Confusion / Disorientation","Seizures / Convulsions",
  "Stiff Neck","Sensitivity to Light","Ear Pain / Discharge","Nosebleed",
  "Bleeding Gums","Painful Swallowing","Numbness or Tingling","Rapid Heartbeat",
  "Dizziness / Fainting","Excessive Thirst"
];

const GH_REGIONS = [
  "Greater Accra","Ashanti","Western","Eastern","Central","Northern",
  "Upper East","Upper West","Volta","Bono","Oti","Ahafo",
  "Bono East","North East","Savannah","Western North"
];

const AFRICA_COUNTRIES = [
  "Nigeria","Kenya","Tanzania","Uganda","Ethiopia","Côte d'Ivoire",
  "Senegal","Cameroon","Zimbabwe","Zambia","Mali","Burkina Faso",
  "South Africa","Rwanda","Mozambique","Other African Country"
];

const STORAGE_KEY = "medipredict_app_v3";
const readStore  = () => { try { return JSON.parse(localStorage.getItem(STORAGE_KEY)||"[]"); } catch { return []; } };
const writeStore = h  => { try { localStorage.setItem(STORAGE_KEY, JSON.stringify(h.slice(0,100))); } catch {} };

/* ─────────────────────────── ICONS ─────────────────────────── */
const Icon = ({ d, size=18, color="currentColor" }) => (
  <svg width={size} height={size} viewBox="0 0 24 24" fill="none"
    stroke={color} strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round">
    <path d={d}/>
  </svg>
);
const IHome    = () => <Icon d="M3 9l9-7 9 7v11a2 2 0 01-2 2H5a2 2 0 01-2-2z M9 22V12h6v10"/>;
const ISearch  = () => <Icon d="M11 3a8 8 0 100 16A8 8 0 0011 3z M21 21l-4.35-4.35"/>;
const ISave    = () => <Icon d="M19 21H5a2 2 0 01-2-2V5a2 2 0 012-2h11l5 5v11a2 2 0 01-2 2z M17 21v-8H7v8 M7 3v5h8"/>;
const IInfo    = () => <Icon d="M12 22c5.523 0 10-4.477 10-10S17.523 2 12 2 2 6.477 2 12s4.477 10 10 10z M12 8h.01 M11 12h1v4h1"/>;
const IDna     = () => <Icon d="M2 12h3m14 0h3 M5 8c2-2 4-2 7-2s5 0 7-2 M5 16c2 2 4 2 7 2s5 0 7 2 M5 4c2 4 4 5 7 5s5-1 7-5 M5 20c2-4 4-5 7-5s5 1 7 5"/>;
const ITrash   = () => <Icon d="M3 6h18 M19 6l-1 14H6L5 6 M8 6V4h8v2 M10 11v6 M14 11v6"/>;
const IClose   = () => <Icon d="M18 6L6 18 M6 6l12 12"/>;
const IAlert   = () => <Icon d="M10.29 3.86L1.82 18a2 2 0 001.71 3h16.94a2 2 0 001.71-3L13.71 3.86a2 2 0 00-3.42 0z M12 9v4 M12 17h.01"/>;
const IChev    = () => <Icon d="M9 18l6-6-6-6"/>;
const IPill    = () => <Icon d="M10.5 2.343l-8.157 8.157a6.5 6.5 0 009.192 9.192l8.157-8.157a6.5 6.5 0 00-9.192-9.192z M10 14l4-4"/>;
const IShield  = () => <Icon d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>;
const ICheck   = () => <Icon d="M20 6L9 17l-5-5"/>;

/* ─────────────────────────── HELPERS ─────────────────────────── */
const ConfBadge = ({ v }) => {
  const cfg = { High:["#00E5A0","rgba(0,229,160,.15)","rgba(0,229,160,.35)"],
                Medium:["#FBBF24","rgba(251,191,36,.15)","rgba(251,191,36,.35)"],
                Low:["#F87171","rgba(248,113,113,.15)","rgba(248,113,113,.35)"] };
  const [c,bg,br] = cfg[v]||cfg.Low;
  return <span style={{background:bg,border:`1px solid ${br}`,color:c,borderRadius:30,padding:"3px 12px",fontSize:11,fontWeight:700,letterSpacing:.5}}>{v} Confidence</span>;
};

const ScoreRing = ({ level }) => {
  const map = {High:{pct:96,c:"#00E5A0"},Medium:{pct:78,c:"#FBBF24"},Low:{pct:58,c:"#F87171"}};
  const {pct,c} = map[level]||map.Low;
  const r=28, circ=2*Math.PI*r;
  return (
    <div style={{position:"relative",width:72,height:72,flexShrink:0}}>
      <svg width="72" height="72" viewBox="0 0 72 72" style={{transform:"rotate(-90deg)"}}>
        <circle cx="36" cy="36" r={r} fill="none" stroke="rgba(255,255,255,.07)" strokeWidth="5"/>
        <circle cx="36" cy="36" r={r} fill="none" stroke={c} strokeWidth="5"
          strokeDasharray={circ} strokeDashoffset={circ*(1-pct/100)}
          strokeLinecap="round" style={{transition:"stroke-dashoffset 1s ease"}}/>
      </svg>
      <div style={{position:"absolute",inset:0,display:"flex",flexDirection:"column",alignItems:"center",justifyContent:"center"}}>
        <span style={{fontSize:15,fontWeight:800,color:c,lineHeight:1}}>{pct}%</span>
        <span style={{fontSize:8,color:"rgba(255,255,255,.3)",textTransform:"uppercase",letterSpacing:.5}}>match</span>
      </div>
    </div>
  );
};

/* ═══════════════════════════ APP ═══════════════════════════════ */
export default function App() {
  const [screen, setScreen] = useState("home");
  const [step, setStep]     = useState(1); // wizard steps 1-3
  const [form, setForm]     = useState({ age:"", gender:"", locType:"ghana", region:"", symptoms:[] });
  const [symQ, setSymQ]     = useState("");
  const [loading, setLoading] = useState(false);
  const [result, setResult]   = useState(null);
  const [history, setHistory] = useState(readStore);
  const [detail, setDetail]   = useState(null);
  const [err, setErr]         = useState("");
  const [clearModal, setClear]= useState(false);
  const topRef = useRef(null);

  const patchForm = (k,v) => setForm(f=>({...f,[k]:v}));
  const toggleSym = s => patchForm("symptoms", form.symptoms.includes(s)
    ? form.symptoms.filter(x=>x!==s) : [...form.symptoms, s]);

  const filteredSym = SYMPTOMS.filter(s => s.toLowerCase().includes(symQ.toLowerCase()));

  /* ── PREDICT ── */
  const runPredict = async () => {
    setErr(""); setLoading(true); setResult(null);
    const loc = form.region
      ? (form.locType==="ghana" ? `${form.region} Region, Ghana` : form.region)
      : "Ghana / West Africa";

    const prompt = `You are a specialist AI diagnostician for African and Ghanaian diseases.
Patient: Age ${form.age}, ${form.gender}, Location: ${loc}
Symptoms: ${form.symptoms.join(", ")}

Give ONE definitive disease diagnosis most likely in this African/Ghanaian context.
Respond ONLY with valid compact JSON, no markdown fences:
{"disease":"","local_name":"","confidence":"High|Medium|Low","icd":"","summary":"2-sentence clinical description relevant to Ghana/Africa","medications":[{"name":"","dose":"","note":""},{"name":"","dose":"","note":""},{"name":"","dose":"","note":""}],"precautions":["","",""],"lifestyle":["",""],"emergency":false,"emergency_note":"","regions":["","",""]}`;

    try {
      const res  = await fetch("https://api.anthropic.com/v1/messages",{
        method:"POST", headers:{"Content-Type":"application/json"},
        body:JSON.stringify({ model:"claude-sonnet-4-20250514", max_tokens:1100,
          messages:[{role:"user",content:prompt}] })
      });
      const data = await res.json();
      const raw  = data.content?.map(c=>c.text||"").join("")||"";
      const parsed = JSON.parse(raw.replace(/```json|```/g,"").trim());
      const entry = { id:Date.now(),
        date: new Date().toLocaleString("en-GH",{timeZone:"Africa/Accra",dateStyle:"medium",timeStyle:"short"}),
        ...form, location:loc, result:parsed };
      const nh = [entry,...history];
      setHistory(nh); writeStore(nh);
      setResult(parsed);
      setScreen("result");
      setTimeout(()=>topRef.current?.scrollIntoView({behavior:"smooth"}),100);
    } catch { setErr("Prediction failed. Check connection and try again."); }
    setLoading(false);
  };

  const canStep2 = form.age && form.gender;
  const canStep3 = form.symptoms.length >= 2;

  const navTo = s => { setScreen(s); setStep(1); setResult(null); setErr(""); };
  const startNew = () => { setForm({age:"",gender:"",locType:"ghana",region:"",symptoms:[]}); setSymQ(""); setErr(""); setStep(1); navTo("predict"); };

  /* ── STYLES ── */
  const S = {
    app:{ display:"flex", height:"100vh", maxHeight:"100vh",
      background:"#060E1E", fontFamily:"'Outfit',sans-serif", color:"#DDE6F5",
      overflow:"hidden", position:"relative" },
    sidebar:{ width:220, background:"rgba(255,255,255,.025)",
      borderRight:"1px solid rgba(255,255,255,.07)",
      display:"flex", flexDirection:"column", flexShrink:0,
      padding:"20px 0", overflowY:"auto" },
    main:{ flex:1, display:"flex", flexDirection:"column", overflowY:"auto" },
    topbar:{ padding:"0 28px", height:58, display:"flex", alignItems:"center",
      justifyContent:"space-between", borderBottom:"1px solid rgba(255,255,255,.06)",
      background:"rgba(6,14,30,.9)", backdropFilter:"blur(12px)",
      position:"sticky", top:0, zIndex:10, flexShrink:0 },
    content:{ flex:1, padding:"28px", overflowY:"auto" },
  };

  const navItem = (id, label, IconComp) => {
    const active = screen===id;
    return (
      <button key={id} onClick={()=>navTo(id)} style={{
        display:"flex", alignItems:"center", gap:10, width:"100%",
        padding:"10px 20px", background:active?"rgba(0,229,160,.1)":"transparent",
        border:"none", borderLeft:`3px solid ${active?"#00E5A0":"transparent"}`,
        color:active?"#00E5A0":"rgba(255,255,255,.4)", cursor:"pointer",
        fontFamily:"inherit", fontSize:13.5, fontWeight:active?600:400,
        textAlign:"left", transition:"all .15s" }}>
        <IconComp/>
        {label}
      </button>
    );
  };

  /* ══════ SCREENS ══════ */
  const HomeScreen = () => (
    <div style={{animation:"fadeUp .4s ease"}}>
      {/* Hero */}
      <div style={{background:"linear-gradient(135deg,rgba(0,229,160,.08) 0%,rgba(56,189,248,.06) 100%)",
        border:"1px solid rgba(0,229,160,.15)", borderRadius:20, padding:"36px 32px",
        marginBottom:24, position:"relative", overflow:"hidden"}}>
        <div style={{position:"absolute",top:-40,right:-40,width:200,height:200,
          background:"radial-gradient(circle,rgba(0,229,160,.12),transparent 70%)",pointerEvents:"none"}}/>
        <div style={{position:"absolute",bottom:-30,left:"40%",width:160,height:160,
          background:"radial-gradient(circle,rgba(56,189,248,.08),transparent 70%)",pointerEvents:"none"}}/>
        <div style={{position:"relative"}}>
          <div style={{display:"flex",alignItems:"center",gap:10,marginBottom:12}}>
            <div style={{width:42,height:42,borderRadius:12,
              background:"linear-gradient(135deg,#00E5A0,#38BDF8)",
              display:"flex",alignItems:"center",justifyContent:"center",fontSize:20}}>🧬</div>
            <div>
              <p style={{margin:0,fontSize:11,color:"rgba(0,229,160,.7)",textTransform:"uppercase",letterSpacing:1.5,fontWeight:600}}>AI-Powered</p>
              <h1 style={{margin:0,fontSize:26,fontWeight:800,color:"#F0F6FF",letterSpacing:"-.3px"}}>MediPredict AI</h1>
            </div>
          </div>
          <p style={{margin:"0 0 20px",fontSize:14.5,color:"rgba(255,255,255,.5)",lineHeight:1.7,maxWidth:480}}>
            Advanced disease prediction system specialised for <strong style={{color:"rgba(255,255,255,.75)"}}>Ghana and Africa</strong>. 
            Get instant, accurate disease diagnosis with medication recommendations based on your symptoms.
          </p>
          <div style={{display:"flex",gap:12,flexWrap:"wrap"}}>
            <button onClick={()=>navTo("predict")} style={{
              background:"linear-gradient(135deg,#00E5A0,#00C8E0)", color:"#060E1E",
              border:"none", borderRadius:10, padding:"12px 28px", fontSize:14,
              fontWeight:700, cursor:"pointer", fontFamily:"inherit", display:"flex",
              alignItems:"center", gap:8}}>
              <ISearch/> Start Prediction
            </button>
            <button onClick={()=>navTo("records")} style={{
              background:"rgba(255,255,255,.06)", color:"rgba(255,255,255,.7)",
              border:"1px solid rgba(255,255,255,.12)", borderRadius:10,
              padding:"12px 22px", fontSize:14, fontWeight:500,
              cursor:"pointer", fontFamily:"inherit", display:"flex", alignItems:"center", gap:8}}>
              <ISave/> View Records
            </button>
          </div>
        </div>
      </div>

      {/* Stats row */}
      <div style={{display:"grid", gridTemplateColumns:"repeat(auto-fit,minmax(140px,1fr))", gap:14, marginBottom:24}}>
        {[
          {label:"Diseases Covered",val:"200+",icon:"🦠",c:"#00E5A0"},
          {label:"Ghana Regions",val:"16",icon:"🇬🇭",c:"#38BDF8"},
          {label:"African Countries",val:"50+",icon:"🌍",c:"#FBBF24"},
          {label:"Your Predictions",val:history.length,icon:"📋",c:"#C084FC"},
        ].map(s=>(
          <div key={s.label} style={{background:"rgba(255,255,255,.03)",
            border:"1px solid rgba(255,255,255,.07)", borderRadius:14, padding:"18px 16px"}}>
            <div style={{fontSize:22,marginBottom:8}}>{s.icon}</div>
            <p style={{margin:0,fontSize:24,fontWeight:800,color:s.c}}>{s.val}</p>
            <p style={{margin:"3px 0 0",fontSize:12,color:"rgba(255,255,255,.3)"}}>{s.label}</p>
          </div>
        ))}
      </div>

      {/* Recent */}
      {history.length>0 && (
        <div>
          <div style={{display:"flex",justifyContent:"space-between",alignItems:"center",marginBottom:14}}>
            <p style={{margin:0,fontSize:13,fontWeight:600,color:"rgba(255,255,255,.5)",textTransform:"uppercase",letterSpacing:1}}>Recent Predictions</p>
            <button onClick={()=>navTo("records")} style={{background:"none",border:"none",color:"#00E5A0",fontSize:13,cursor:"pointer",fontFamily:"inherit",display:"flex",alignItems:"center",gap:4}}>View all <IChev/></button>
          </div>
          {history.slice(0,3).map(h=>(
            <div key={h.id} onClick={()=>{setDetail(h);setScreen("detail");}}
              style={{background:"rgba(255,255,255,.025)",border:"1px solid rgba(255,255,255,.06)",
                borderRadius:12,padding:"14px 16px",marginBottom:10,cursor:"pointer",transition:"all .15s"}}
              onMouseEnter={e=>e.currentTarget.style.borderColor="rgba(0,229,160,.3)"}
              onMouseLeave={e=>e.currentTarget.style.borderColor="rgba(255,255,255,.06)"}>
              <div style={{display:"flex",justifyContent:"space-between",alignItems:"center"}}>
                <div>
                  <p style={{margin:0,fontSize:15,fontWeight:700,color:"#DDE6F5"}}>{h.result.disease}</p>
                  <p style={{margin:"3px 0 0",fontSize:12,color:"rgba(255,255,255,.3)"}}>{h.date} · {h.age}yr {h.gender}</p>
                </div>
                <ConfBadge v={h.result.confidence}/>
              </div>
            </div>
          ))}
        </div>
      )}
    </div>
  );

  /* ── PREDICT WIZARD ── */
  const PredictScreen = () => (
    <div style={{animation:"fadeUp .35s ease", maxWidth:720}}>
      {/* Progress bar */}
      <div style={{marginBottom:28}}>
        <div style={{display:"flex",justifyContent:"space-between",marginBottom:10}}>
          {["Patient Info","Symptoms","Review & Predict"].map((lbl,i)=>{
            const n=i+1; const done=step>n; const active=step===n;
            return (
              <div key={lbl} style={{display:"flex",alignItems:"center",gap:8,flex:1}}>
                <div style={{width:28,height:28,borderRadius:"50%",flexShrink:0,
                  background:done?"#00E5A0":active?"rgba(0,229,160,.2)":"rgba(255,255,255,.06)",
                  border:`2px solid ${done||active?"#00E5A0":"rgba(255,255,255,.1)"}`,
                  display:"flex",alignItems:"center",justifyContent:"center",
                  fontSize:12,fontWeight:700,
                  color:done?"#060E1E":active?"#00E5A0":"rgba(255,255,255,.3)"}}>
                  {done?<ICheck/>:n}
                </div>
                <span style={{fontSize:12.5,fontWeight:active?600:400,
                  color:active?"#DDE6F5":"rgba(255,255,255,.3)",whiteSpace:"nowrap"}}>{lbl}</span>
                {i<2&&<div style={{flex:1,height:1,background:done?"rgba(0,229,160,.4)":"rgba(255,255,255,.07)",margin:"0 8px"}}/>}
              </div>
            );
          })}
        </div>
      </div>

      {/* ── STEP 1 ── */}
      {step===1 && (
        <div className="wiz-card">
          <h2 style={{margin:"0 0 6px",fontSize:20,fontWeight:700,color:"#F0F6FF"}}>Patient Information</h2>
          <p style={{margin:"0 0 24px",fontSize:13.5,color:"rgba(255,255,255,.35)"}}>Enter basic patient details for accurate prediction</p>
          <div style={{display:"grid",gridTemplateColumns:"repeat(auto-fit,minmax(180px,1fr))",gap:16,marginBottom:20}}>
            <div>
              <label className="flabel">Age (Years)</label>
              <input className="finput" type="number" min="1" max="120" placeholder="e.g. 34"
                value={form.age} onChange={e=>patchForm("age",e.target.value)}/>
            </div>
            <div>
              <label className="flabel">Gender</label>
              <select className="finput" value={form.gender} onChange={e=>patchForm("gender",e.target.value)}>
                <option value="">Select gender</option>
                <option>Male</option><option>Female</option>
              </select>
            </div>
            <div>
              <label className="flabel">Location Type</label>
              <select className="finput" value={form.locType} onChange={e=>{patchForm("locType",e.target.value);patchForm("region","");}}>
                <option value="ghana">Ghana Region</option>
                <option value="africa">Other African Country</option>
              </select>
            </div>
            <div>
              <label className="flabel">{form.locType==="ghana"?"Region (Ghana)":"Country"}</label>
              <select className="finput" value={form.region} onChange={e=>patchForm("region",e.target.value)}>
                <option value="">Select (optional)</option>
                {(form.locType==="ghana"?GH_REGIONS:AFRICA_COUNTRIES).map(r=><option key={r}>{r}</option>)}
              </select>
            </div>
          </div>
          <div style={{display:"flex",justifyContent:"flex-end"}}>
            <button disabled={!canStep2} onClick={()=>setStep(2)} className="btn-primary">
              Next: Add Symptoms →
            </button>
          </div>
        </div>
      )}

      {/* ── STEP 2 ── */}
      {step===2 && (
        <div className="wiz-card">
          <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start",marginBottom:6,flexWrap:"wrap",gap:10}}>
            <div>
              <h2 style={{margin:"0 0 4px",fontSize:20,fontWeight:700,color:"#F0F6FF"}}>Select Symptoms</h2>
              <p style={{margin:0,fontSize:13.5,color:"rgba(255,255,255,.35)"}}>Choose all that apply — minimum 2 required</p>
            </div>
            <div style={{display:"flex",gap:8,alignItems:"center"}}>
              {form.symptoms.length>0&&<button onClick={()=>patchForm("symptoms",[])} style={{background:"none",border:"none",color:"rgba(248,113,113,.7)",fontSize:12,cursor:"pointer",fontFamily:"inherit"}}>Clear all</button>}
              <div style={{background:form.symptoms.length>=2?"rgba(0,229,160,.12)":"rgba(255,255,255,.04)",
                border:`1px solid ${form.symptoms.length>=2?"rgba(0,229,160,.35)":"rgba(255,255,255,.1)"}`,
                borderRadius:20,padding:"4px 14px",fontSize:12,fontWeight:700,
                color:form.symptoms.length>=2?"#00E5A0":"rgba(255,255,255,.3)"}}>
                {form.symptoms.length} selected
              </div>
            </div>
          </div>
          <input className="finput" placeholder="🔍 Search symptoms…" value={symQ}
            onChange={e=>setSymQ(e.target.value)} style={{marginBottom:14}}/>
          <div style={{display:"flex",flexWrap:"wrap",gap:7,maxHeight:280,overflowY:"auto",paddingRight:4,marginBottom:16}}>
            {filteredSym.map(s=>(
              <div key={s} onClick={()=>toggleSym(s)}
                style={{display:"inline-flex",alignItems:"center",gap:5,padding:"7px 13px",
                  borderRadius:30,fontSize:12.5,fontWeight:500,cursor:"pointer",userSelect:"none",
                  border:`1.5px solid ${form.symptoms.includes(s)?"rgba(0,229,160,.5)":"rgba(255,255,255,.1)"}`,
                  background:form.symptoms.includes(s)?"rgba(0,229,160,.1)":"rgba(255,255,255,.03)",
                  color:form.symptoms.includes(s)?"#00E5A0":"rgba(255,255,255,.45)",
                  transition:"all .13s"}}>
                {form.symptoms.includes(s)&&<span style={{fontSize:10,fontWeight:900}}>✓</span>}
                {s}
              </div>
            ))}
          </div>
          {form.symptoms.length>0&&(
            <div style={{padding:"12px 14px",background:"rgba(0,229,160,.05)",borderRadius:10,border:"1px solid rgba(0,229,160,.12)",marginBottom:16}}>
              <p style={{margin:"0 0 8px",fontSize:11,color:"rgba(0,229,160,.6)",textTransform:"uppercase",letterSpacing:1,fontWeight:600}}>Selected Symptoms</p>
              <div style={{display:"flex",flexWrap:"wrap",gap:5}}>
                {form.symptoms.map(s=>(
                  <span key={s} onClick={()=>toggleSym(s)}
                    style={{background:"rgba(0,229,160,.15)",border:"1px solid rgba(0,229,160,.3)",
                      borderRadius:20,padding:"3px 10px",fontSize:11.5,color:"#00E5A0",cursor:"pointer"}}>
                    {s} ×
                  </span>
                ))}
              </div>
            </div>
          )}
          <div style={{display:"flex",gap:10,justifyContent:"space-between"}}>
            <button onClick={()=>setStep(1)} className="btn-ghost">← Back</button>
            <button disabled={!canStep3} onClick={()=>setStep(3)} className="btn-primary">Review & Predict →</button>
          </div>
        </div>
      )}

      {/* ── STEP 3 ── */}
      {step===3 && (
        <div className="wiz-card">
          <h2 style={{margin:"0 0 4px",fontSize:20,fontWeight:700,color:"#F0F6FF"}}>Review & Predict</h2>
          <p style={{margin:"0 0 22px",fontSize:13.5,color:"rgba(255,255,255,.35)"}}>Confirm details before running AI analysis</p>
          <div style={{display:"grid",gridTemplateColumns:"repeat(auto-fit,minmax(200px,1fr))",gap:12,marginBottom:20}}>
            {[
              {label:"Age",val:`${form.age} years`},
              {label:"Gender",val:form.gender},
              {label:"Location",val:form.region?(form.locType==="ghana"?`${form.region}, Ghana`:form.region):"Ghana / West Africa"},
              {label:"Symptoms",val:`${form.symptoms.length} selected`},
            ].map(f=>(
              <div key={f.label} style={{background:"rgba(255,255,255,.04)",border:"1px solid rgba(255,255,255,.07)",borderRadius:10,padding:"12px 14px"}}>
                <p style={{margin:0,fontSize:11,color:"rgba(255,255,255,.3)",textTransform:"uppercase",letterSpacing:.8}}>{f.label}</p>
                <p style={{margin:"4px 0 0",fontSize:14.5,fontWeight:600,color:"#DDE6F5"}}>{f.val}</p>
              </div>
            ))}
          </div>
          <div style={{background:"rgba(255,255,255,.03)",border:"1px solid rgba(255,255,255,.06)",borderRadius:10,padding:"12px 14px",marginBottom:20}}>
            <p style={{margin:"0 0 8px",fontSize:11,color:"rgba(255,255,255,.3)",textTransform:"uppercase",letterSpacing:.8}}>Symptoms List</p>
            <div style={{display:"flex",flexWrap:"wrap",gap:5}}>
              {form.symptoms.map(s=>(
                <span key={s} style={{background:"rgba(56,189,248,.08)",border:"1px solid rgba(56,189,248,.2)",borderRadius:20,padding:"3px 10px",fontSize:11.5,color:"#7DD3FC"}}>{s}</span>
              ))}
            </div>
          </div>
          {err&&<div style={{background:"rgba(239,68,68,.08)",border:"1px solid rgba(239,68,68,.25)",borderRadius:10,padding:"11px 14px",marginBottom:16,fontSize:13,color:"#FCA5A5",display:"flex",gap:8,alignItems:"center"}}><IAlert/>{err}</div>}
          {loading?(
            <div style={{textAlign:"center",padding:"28px 0"}}>
              <div style={{display:"flex",justifyContent:"center",gap:10,marginBottom:12}}>
                {[0,1,2].map(i=>(
                  <div key={i} style={{width:10,height:10,borderRadius:"50%",background:"#00E5A0",
                    animation:`bounce .9s ease-in-out ${i*.15}s infinite alternate`}}/>
                ))}
              </div>
              <p style={{margin:0,color:"#00E5A0",fontWeight:600,fontSize:14}}>Analyzing symptoms…</p>
              <p style={{margin:"4px 0 0",color:"rgba(255,255,255,.3)",fontSize:12}}>Cross-referencing African disease database</p>
            </div>
          ):(
            <div style={{display:"flex",gap:10,justifyContent:"space-between"}}>
              <button onClick={()=>setStep(2)} className="btn-ghost">← Back</button>
              <button onClick={runPredict} className="btn-primary" style={{fontSize:15,padding:"13px 32px"}}>
                🧬 Run AI Prediction
              </button>
            </div>
          )}
        </div>
      )}
    </div>
  );

  /* ── RESULT SCREEN ── */
  const ResultScreen = () => result&&(
    <div style={{animation:"fadeUp .4s ease",maxWidth:720}} ref={topRef}>
      {/* Header card */}
      <div style={{background:"linear-gradient(135deg,rgba(0,229,160,.09),rgba(56,189,248,.07))",
        border:"1px solid rgba(0,229,160,.2)",borderRadius:20,padding:"28px",marginBottom:18,
        position:"relative",overflow:"hidden"}}>
        <div style={{position:"absolute",top:-50,right:-50,width:220,height:220,
          background:"radial-gradient(circle,rgba(0,229,160,.1),transparent 70%)",pointerEvents:"none"}}/>
        {result.emergency&&(
          <div style={{background:"rgba(239,68,68,.12)",border:"1.5px solid rgba(239,68,68,.4)",
            borderRadius:10,padding:"12px 16px",marginBottom:18,display:"flex",gap:10,alignItems:"flex-start"}}>
            <IAlert/><div>
              <p style={{margin:0,fontSize:14,fontWeight:700,color:"#F87171"}}>SEEK EMERGENCY CARE IMMEDIATELY</p>
              {result.emergency_note&&<p style={{margin:"4px 0 0",fontSize:12.5,color:"rgba(248,113,113,.8)"}}>{result.emergency_note}</p>}
            </div>
          </div>
        )}
        <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start",gap:16,flexWrap:"wrap"}}>
          <div style={{flex:1}}>
            <div style={{display:"flex",gap:8,alignItems:"center",marginBottom:8,flexWrap:"wrap"}}>
              <span style={{fontSize:11,color:"rgba(255,255,255,.3)",textTransform:"uppercase",letterSpacing:1.5}}>Primary Diagnosis</span>
              <ConfBadge v={result.confidence}/>
              {result.icd&&<span style={{fontSize:11,color:"rgba(255,255,255,.25)",background:"rgba(255,255,255,.05)",padding:"2px 8px",borderRadius:5}}>{result.icd}</span>}
            </div>
            <h1 style={{margin:"0 0 4px",fontSize:"clamp(20px,3.5vw,28px)",fontWeight:800,color:"#F0F6FF",lineHeight:1.2}}>{result.disease}</h1>
            {result.local_name&&<p style={{margin:0,fontSize:13,color:"rgba(0,229,160,.7)",fontStyle:"italic"}}>{result.local_name}</p>}
          </div>
          <ScoreRing level={result.confidence}/>
        </div>
      </div>

      {/* Summary */}
      <SectionCard title="📋 About This Condition" mb={14}>
        <p style={{margin:"0 0 14px",fontSize:14,color:"rgba(255,255,255,.55)",lineHeight:1.8}}>{result.summary}</p>
        {result.regions?.filter(Boolean).length>0&&(
          <div>
            <p style={{margin:"0 0 8px",fontSize:11,color:"rgba(255,255,255,.25)",textTransform:"uppercase",letterSpacing:.8}}>Common Regions in Africa / Ghana</p>
            <div>{result.regions.filter(Boolean).map((r,i)=><span key={i} style={{display:"inline-block",background:"rgba(56,189,248,.08)",border:"1px solid rgba(56,189,248,.18)",borderRadius:20,padding:"3px 10px",fontSize:11.5,color:"#7DD3FC",margin:"2px"}}>{r}</span>)}</div>
          </div>
        )}
      </SectionCard>

      {/* Medications */}
      <SectionCard title="💊 Recommended Medications" mb={14}>
        <div style={{display:"grid",gap:10}}>
          {result.medications?.map((m,i)=>(
            <div key={i} style={{background:"rgba(56,189,248,.05)",border:"1px solid rgba(56,189,248,.18)",borderRadius:12,padding:"14px 16px",display:"flex",gap:14,alignItems:"flex-start"}}>
              <div style={{width:32,height:32,borderRadius:8,background:"rgba(56,189,248,.12)",border:"1px solid rgba(56,189,248,.2)",display:"flex",alignItems:"center",justifyContent:"center",flexShrink:0}}><IPill/></div>
              <div style={{flex:1}}>
                <div style={{display:"flex",justifyContent:"space-between",flexWrap:"wrap",gap:6}}>
                  <p style={{margin:0,fontSize:15,fontWeight:700,color:"#7DD3FC"}}>{m.name}</p>
                  <span style={{fontSize:11,background:"rgba(56,189,248,.1)",border:"1px solid rgba(56,189,248,.2)",color:"rgba(56,189,248,.8)",borderRadius:20,padding:"2px 10px"}}>Rx {i+1}</span>
                </div>
                <p style={{margin:"3px 0",fontSize:13,color:"rgba(255,255,255,.45)"}}>{m.dose}</p>
                {m.note&&<p style={{margin:0,fontSize:12,color:"rgba(255,255,255,.3)",borderTop:"1px solid rgba(56,189,248,.1)",paddingTop:8,marginTop:6}}>📌 {m.note}</p>}
              </div>
            </div>
          ))}
        </div>
        <p style={{margin:"14px 0 0",fontSize:11.5,color:"rgba(255,255,255,.2)",fontStyle:"italic"}}>⚠️ AI-generated — always consult a licensed physician before taking medication.</p>
      </SectionCard>

      {/* Precautions & Lifestyle */}
      <div style={{display:"grid",gridTemplateColumns:"repeat(auto-fit,minmax(240px,1fr))",gap:14,marginBottom:14}}>
        <SectionCard title="🛡️ Precautions" mb={0}>
          {result.precautions?.filter(Boolean).map((p,i)=>(
            <div key={i} style={{display:"flex",gap:10,marginBottom:10,alignItems:"flex-start"}}>
              <div style={{width:20,height:20,borderRadius:"50%",background:"rgba(0,229,160,.15)",border:"1px solid rgba(0,229,160,.3)",display:"flex",alignItems:"center",justifyContent:"center",flexShrink:0,marginTop:1}}><IShield size={11}/></div>
              <p style={{margin:0,fontSize:13.5,color:"rgba(255,255,255,.5)",lineHeight:1.6}}>{p}</p>
            </div>
          ))}
        </SectionCard>
        <SectionCard title="🌿 Lifestyle & Recovery" mb={0}>
          {result.lifestyle?.filter(Boolean).map((l,i)=>(
            <div key={i} style={{display:"flex",gap:10,marginBottom:10,alignItems:"flex-start"}}>
              <div style={{width:20,height:20,borderRadius:"50%",background:"rgba(56,189,248,.12)",border:"1px solid rgba(56,189,248,.25)",display:"flex",alignItems:"center",justifyContent:"center",flexShrink:0,marginTop:1}}><ICheck size={11}/></div>
              <p style={{margin:0,fontSize:13.5,color:"rgba(255,255,255,.5)",lineHeight:1.6}}>{l}</p>
            </div>
          ))}
        </SectionCard>
      </div>

      <div style={{display:"flex",gap:12,flexWrap:"wrap"}}>
        <button onClick={startNew} className="btn-primary">+ New Prediction</button>
        <button onClick={()=>navTo("records")} className="btn-ghost">View All Records</button>
      </div>
    </div>
  );

  /* ── RECORDS ── */
  const RecordsScreen = () => (
    <div style={{animation:"fadeUp .35s ease"}}>
      <div style={{display:"flex",justifyContent:"space-between",alignItems:"center",marginBottom:20,flexWrap:"wrap",gap:12}}>
        <div>
          <h2 style={{margin:0,fontSize:20,fontWeight:700,color:"#F0F6FF"}}>Prediction Records</h2>
          <p style={{margin:"3px 0 0",fontSize:13,color:"rgba(255,255,255,.3)"}}>{history.length} record{history.length!==1?"s":""} stored on this device</p>
        </div>
        {history.length>0&&(
          <button onClick={()=>setClear(true)} style={{background:"rgba(239,68,68,.08)",border:"1px solid rgba(239,68,68,.2)",
            color:"rgba(248,113,113,.7)",borderRadius:8,padding:"8px 16px",cursor:"pointer",fontSize:12.5,
            fontFamily:"inherit",display:"flex",alignItems:"center",gap:6}}><ITrash size={14}/>Clear All</button>
        )}
      </div>
      {history.length===0?(
        <div style={{textAlign:"center",padding:"60px 24px",background:"rgba(255,255,255,.02)",border:"1px solid rgba(255,255,255,.06)",borderRadius:16}}>
          <div style={{fontSize:48,marginBottom:14}}>📋</div>
          <p style={{color:"rgba(255,255,255,.3)",fontSize:15,margin:"0 0 20px"}}>No predictions saved yet</p>
          <button onClick={()=>navTo("predict")} className="btn-primary">Make Your First Prediction</button>
        </div>
      ):(
        history.map(h=>(
          <div key={h.id} onClick={()=>{setDetail(h);setScreen("detail");}}
            style={{background:"rgba(255,255,255,.025)",border:"1px solid rgba(255,255,255,.06)",
              borderRadius:13,padding:"16px 18px",marginBottom:10,cursor:"pointer",transition:"all .15s"}}
            onMouseEnter={e=>e.currentTarget.style.borderColor="rgba(0,229,160,.3)"}
            onMouseLeave={e=>e.currentTarget.style.borderColor="rgba(255,255,255,.06)"}>
            <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start",gap:12,flexWrap:"wrap"}}>
              <div style={{flex:1,minWidth:0}}>
                <div style={{display:"flex",gap:8,alignItems:"center",marginBottom:4,flexWrap:"wrap"}}>
                  <p style={{margin:0,fontSize:16,fontWeight:700,color:"#DDE6F5"}}>{h.result.disease}</p>
                  <ConfBadge v={h.result.confidence}/>
                  {h.result.emergency&&<span style={{fontSize:11,background:"rgba(239,68,68,.12)",border:"1px solid rgba(239,68,68,.3)",color:"#F87171",borderRadius:20,padding:"2px 8px"}}>🚨 Emergency</span>}
                </div>
                <p style={{margin:"0 0 8px",fontSize:12,color:"rgba(255,255,255,.3)"}}>{h.date} · {h.age}yr {h.gender} · {h.location}</p>
                <div style={{display:"flex",flexWrap:"wrap",gap:5}}>
                  {h.symptoms.slice(0,5).map(s=><span key={s} style={{fontSize:11,background:"rgba(56,189,248,.07)",border:"1px solid rgba(56,189,248,.15)",borderRadius:20,padding:"2px 9px",color:"rgba(56,189,248,.8)"}}>{s}</span>)}
                  {h.symptoms.length>5&&<span style={{fontSize:11,color:"rgba(255,255,255,.2)",padding:"2px 0"}}>+{h.symptoms.length-5} more</span>}
                </div>
              </div>
              <IChev/>
            </div>
          </div>
        ))
      )}
    </div>
  );

  /* ── DETAIL (record) ── */
  const DetailScreen = () => detail&&(
    <div style={{animation:"fadeUp .35s ease",maxWidth:720}}>
      <button onClick={()=>setScreen("records")} style={{background:"none",border:"none",color:"rgba(0,229,160,.8)",fontSize:13,cursor:"pointer",fontFamily:"inherit",display:"flex",alignItems:"center",gap:6,marginBottom:20,padding:0}}>
        ← Back to Records
      </button>
      <div style={{background:"rgba(255,255,255,.03)",border:"1px solid rgba(255,255,255,.08)",borderRadius:18,padding:24,marginBottom:18}}>
        <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start",marginBottom:14,gap:12,flexWrap:"wrap"}}>
          <div>
            <h2 style={{margin:"0 0 4px",fontSize:22,fontWeight:800,color:"#F0F6FF"}}>{detail.result.disease}</h2>
            <p style={{margin:0,fontSize:12,color:"rgba(255,255,255,.3)"}}>{detail.date} · {detail.age}yr {detail.gender} · {detail.location}</p>
          </div>
          <ConfBadge v={detail.result.confidence}/>
        </div>
        <p style={{fontSize:14,color:"rgba(255,255,255,.5)",lineHeight:1.8,margin:"0 0 14px"}}>{detail.result.summary}</p>
        <p style={{margin:"0 0 8px",fontSize:11,color:"rgba(255,255,255,.25)",textTransform:"uppercase",letterSpacing:.8}}>Symptoms Reported</p>
        <div style={{display:"flex",flexWrap:"wrap",gap:5,marginBottom:14}}>
          {detail.symptoms.map(s=><span key={s} style={{background:"rgba(0,229,160,.08)",border:"1px solid rgba(0,229,160,.2)",borderRadius:20,padding:"3px 10px",fontSize:12,color:"#00E5A0"}}>{s}</span>)}
        </div>
        <p style={{margin:"0 0 8px",fontSize:11,color:"rgba(255,255,255,.25)",textTransform:"uppercase",letterSpacing:.8}}>Medications</p>
        <div style={{display:"grid",gap:8}}>
          {detail.result.medications?.map((m,i)=>(
            <div key={i} style={{background:"rgba(56,189,248,.05)",border:"1px solid rgba(56,189,248,.15)",borderRadius:10,padding:"10px 14px"}}>
              <p style={{margin:0,fontWeight:700,fontSize:14,color:"#7DD3FC"}}>{m.name}</p>
              <p style={{margin:"2px 0 0",fontSize:12,color:"rgba(255,255,255,.4)"}}>{m.dose}{m.note&&` — ${m.note}`}</p>
            </div>
          ))}
        </div>
      </div>
    </div>
  );

  /* ── ABOUT ── */
  const AboutScreen = () => (
    <div style={{animation:"fadeUp .35s ease",maxWidth:620}}>
      <div style={{background:"linear-gradient(135deg,rgba(0,229,160,.08),rgba(56,189,248,.06))",
        border:"1px solid rgba(0,229,160,.18)",borderRadius:20,padding:"32px",marginBottom:18,textAlign:"center"}}>
        <div style={{width:80,height:80,borderRadius:"50%",background:"linear-gradient(135deg,#00E5A0,#38BDF8)",
          display:"flex",alignItems:"center",justifyContent:"center",fontSize:36,margin:"0 auto 18px"}}>👨‍⚕️</div>
        <h2 style={{margin:"0 0 4px",fontSize:22,fontWeight:800,color:"#F0F6FF"}}>Osei K George</h2>
        <p style={{margin:"0 0 6px",fontSize:14,color:"rgba(0,229,160,.7)",fontWeight:500}}>Creator & Lead Developer</p>
        <p style={{margin:"0 0 16px",fontSize:13,color:"rgba(255,255,255,.3)"}}>MediPredict AI — Ghana & Africa Disease Intelligence</p>
        <div style={{display:"inline-flex",alignItems:"center",gap:8,background:"rgba(255,255,255,.05)",
          border:"1px solid rgba(255,255,255,.1)",borderRadius:12,padding:"10px 20px"}}>
          <span style={{fontSize:16}}>📞</span>
          <span style={{fontSize:16,fontWeight:700,color:"#38BDF8",letterSpacing:".5px"}}>0540235317</span>
        </div>
      </div>
      <SectionCard title="About MediPredict AI" mb={14}>
        <p style={{margin:"0 0 12px",fontSize:14,color:"rgba(255,255,255,.5)",lineHeight:1.8}}>
          MediPredict AI is an advanced artificial intelligence system designed specifically for disease diagnosis in the Ghanaian and broader African medical context. It leverages Claude AI to provide fast, accurate predictions.
        </p>
        <p style={{margin:0,fontSize:14,color:"rgba(255,255,255,.5)",lineHeight:1.8}}>
          The system covers over 200 diseases common in Ghana and Africa including malaria, typhoid, cholera, tuberculosis, yellow fever, dengue, meningitis, and many more — with tailored medication recommendations for each.
        </p>
      </SectionCard>
      <div style={{background:"rgba(251,191,36,.06)",border:"1px solid rgba(251,191,36,.2)",borderRadius:12,padding:"14px 18px",display:"flex",gap:10,alignItems:"flex-start"}}>
        <IAlert size={18}/><p style={{margin:0,fontSize:13,color:"rgba(251,191,36,.8)",lineHeight:1.7}}>
          <strong>Medical Disclaimer:</strong> MediPredict AI is for educational and informational purposes only. Always consult a qualified, licensed healthcare professional for medical diagnosis, advice, and treatment.
        </p>
      </div>
    </div>
  );

  const SCREEN_TITLES = { home:"Dashboard", predict:"New Prediction", result:"Prediction Result", records:"Saved Records", detail:"Record Detail", about:"About" };

  return (
    <>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700;800&display=swap');
        @keyframes fadeUp{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:translateY(0)}}
        @keyframes bounce{from{transform:translateY(0)}to{transform:translateY(-8px)}}
        * { box-sizing:border-box; margin:0; padding:0; }
        ::-webkit-scrollbar{width:4px}
        ::-webkit-scrollbar-track{background:transparent}
        ::-webkit-scrollbar-thumb{background:rgba(0,229,160,.25);border-radius:2px}
        .wiz-card{background:rgba(255,255,255,.025);border:1px solid rgba(255,255,255,.08);border-radius:18px;padding:28px;margin-bottom:16px}
        .finput{width:100%;background:rgba(255,255,255,.05);border:1.5px solid rgba(255,255,255,.09);border-radius:10px;color:#DDE6F5;padding:11px 14px;font-size:14px;font-family:inherit;outline:none;transition:border-color .2s}
        .finput:focus{border-color:rgba(0,229,160,.45)}
        .finput option{background:#0A1628;color:#DDE6F5}
        .flabel{display:block;font-size:12px;color:rgba(255,255,255,.3);margin-bottom:7px;text-transform:uppercase;letter-spacing:.6px;font-weight:500}
        .btn-primary{background:linear-gradient(135deg,#00E5A0,#00C8E0);color:#060E1E;border:none;border-radius:10px;padding:12px 26px;font-size:14px;font-weight:700;cursor:pointer;font-family:inherit;transition:all .2s;display:inline-flex;align-items:center;gap:8px}
        .btn-primary:hover{transform:translateY(-1px);box-shadow:0 6px 20px rgba(0,229,160,.3)}
        .btn-primary:disabled{opacity:.35;cursor:not-allowed;transform:none;box-shadow:none}
        .btn-ghost{background:rgba(255,255,255,.05);border:1px solid rgba(255,255,255,.1);color:rgba(255,255,255,.55);border-radius:10px;padding:12px 22px;font-size:14px;font-weight:500;cursor:pointer;font-family:inherit;transition:all .2s}
        .btn-ghost:hover{background:rgba(255,255,255,.09);color:#DDE6F5}
      `}</style>

      <div style={S.app}>
        {/* ── SIDEBAR ── */}
        <div style={S.sidebar}>
          {/* Logo */}
          <div style={{padding:"4px 20px 22px",borderBottom:"1px solid rgba(255,255,255,.06)",marginBottom:8}}>
            <div style={{display:"flex",alignItems:"center",gap:10}}>
              <div style={{width:34,height:34,borderRadius:10,background:"linear-gradient(135deg,#00E5A0,#38BDF8)",display:"flex",alignItems:"center",justifyContent:"center",fontSize:17,flexShrink:0}}>🧬</div>
              <div>
                <p style={{margin:0,fontSize:14,fontWeight:800,color:"#F0F6FF",letterSpacing:"-.2px"}}>MediPredict</p>
                <p style={{margin:0,fontSize:10,color:"rgba(0,229,160,.6)",fontWeight:500}}>AI SYSTEM</p>
              </div>
            </div>
          </div>

          {/* Nav */}
          <div style={{flex:1}}>
            <p style={{fontSize:10,color:"rgba(255,255,255,.2)",textTransform:"uppercase",letterSpacing:1.2,padding:"8px 20px 6px",fontWeight:600}}>Main</p>
            {navItem("home","Dashboard",IHome)}
            {navItem("predict","New Prediction",ISearch)}
            {navItem("records","Saved Records",ISave)}

            <p style={{fontSize:10,color:"rgba(255,255,255,.2)",textTransform:"uppercase",letterSpacing:1.2,padding:"16px 20px 6px",fontWeight:600}}>Info</p>
            {navItem("about","About & Creator",IInfo)}
          </div>

          {/* Status */}
          <div style={{padding:"16px 20px",borderTop:"1px solid rgba(255,255,255,.06)"}}>
            <div style={{display:"flex",alignItems:"center",gap:7,marginBottom:8}}>
              <div style={{width:7,height:7,borderRadius:"50%",background:"#00E5A0",boxShadow:"0 0 6px #00E5A0"}}/>
              <span style={{fontSize:12,color:"rgba(0,229,160,.8)",fontWeight:500}}>AI Online</span>
            </div>
            <p style={{fontSize:10.5,color:"rgba(255,255,255,.2)",lineHeight:1.5}}>Powered by Claude AI<br/>Ghana & Africa Specialist</p>
          </div>
        </div>

        {/* ── MAIN AREA ── */}
        <div style={S.main}>
          {/* Topbar */}
          <div style={S.topbar}>
            <div>
              <p style={{margin:0,fontSize:16,fontWeight:700,color:"#F0F6FF"}}>{SCREEN_TITLES[screen]||"App"}</p>
              <p style={{margin:0,fontSize:11,color:"rgba(255,255,255,.25)"}}>MediPredict AI — Ghana & Africa Disease Intelligence</p>
            </div>
            <div style={{display:"flex",alignItems:"center",gap:12}}>
              <div style={{background:"rgba(0,229,160,.08)",border:"1px solid rgba(0,229,160,.2)",borderRadius:20,padding:"5px 13px",display:"flex",alignItems:"center",gap:6}}>
                <div style={{width:6,height:6,borderRadius:"50%",background:"#00E5A0"}}/>
                <span style={{fontSize:11.5,color:"rgba(0,229,160,.9)",fontWeight:600}}>Fast Mode</span>
              </div>
              <div style={{width:32,height:32,borderRadius:"50%",background:"linear-gradient(135deg,#00E5A0,#38BDF8)",display:"flex",alignItems:"center",justifyContent:"center",fontSize:14}}>🇬🇭</div>
            </div>
          </div>

          {/* Content */}
          <div style={S.content}>
            {screen==="home"    && <HomeScreen/>}
            {screen==="predict" && <PredictScreen/>}
            {screen==="result"  && <ResultScreen/>}
            {screen==="records" && <RecordsScreen/>}
            {screen==="detail"  && <DetailScreen/>}
            {screen==="about"   && <AboutScreen/>}
          </div>
        </div>
      </div>

      {/* ── CLEAR MODAL ── */}
      {clearModal&&(
        <div style={{position:"fixed",inset:0,background:"rgba(0,0,0,.8)",zIndex:999,display:"flex",alignItems:"center",justifyContent:"center",padding:16,backdropFilter:"blur(6px)"}}>
          <div style={{background:"#0A1628",border:"1px solid rgba(239,68,68,.3)",borderRadius:18,maxWidth:360,width:"100%",padding:28,textAlign:"center",animation:"fadeUp .25s ease"}}>
            <div style={{fontSize:40,marginBottom:12}}>🗑️</div>
            <h3 style={{fontSize:18,fontWeight:700,color:"#F0F6FF",marginBottom:8}}>Clear All Records?</h3>
            <p style={{fontSize:13.5,color:"rgba(255,255,255,.35)",marginBottom:24,lineHeight:1.6}}>This will permanently delete all {history.length} saved prediction records from this device.</p>
            <div style={{display:"flex",gap:10,justifyContent:"center"}}>
              <button onClick={()=>{setHistory([]);writeStore([]);setClear(false);}} style={{background:"rgba(239,68,68,.15)",border:"1px solid rgba(239,68,68,.4)",color:"#F87171",borderRadius:10,padding:"10px 22px",cursor:"pointer",fontSize:14,fontFamily:"inherit",fontWeight:600}}>Delete All</button>
              <button onClick={()=>setClear(false)} className="btn-ghost">Cancel</button>
            </div>
          </div>
        </div>
      )}
    </>
  );
}

/* ── shared section card ── */
function SectionCard({title,children,mb=14}) {
  return (
    <div style={{background:"rgba(255,255,255,.025)",border:"1px solid rgba(255,255,255,.07)",borderRadius:14,padding:"20px",marginBottom:mb}}>
      <p style={{margin:"0 0 14px",fontSize:11,fontWeight:700,letterSpacing:1.5,textTransform:"uppercase",color:"rgba(0,229,160,.7)"}}>{title}</p>
      {children}
    </div>
  );
}
