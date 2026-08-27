#!/usr/bin/env python3
# -*- coding: utf-8 -*-

import os
import json
import time
import threading
import statistics
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import urlparse, parse_qs

PORT = int(os.environ.get("PORT", "8000"))

# 토큰은 코드에 직접 쓰지 않고 환경변수(Render의 Environment 탭)에서만 읽어옵니다.
TOKEN = os.environ.get("DISCORD_TOKEN")

# ── 진단용: 실제로 어떤 값이 들어왔는지 안전하게(전체 노출 없이) 확인 ──
if TOKEN:
    _t = TOKEN.strip()
    print(f"[진단] DISCORD_TOKEN 길이: {len(TOKEN)}자 (앞뒤 공백 제거 후 {len(_t)}자)")
    print(f"[진단] 앞 6자: {TOKEN[:6]!r} / 뒤 4자: {TOKEN[-4:]!r}")
    if TOKEN != _t:
        print("[진단] ⚠️ 앞뒤에 공백/줄바꿈이 섞여 있습니다! Render에 다시 넣을 때 이 부분을 제거하세요.")
    if TOKEN.count(".") != 2:
        print(f"[진단] ⚠️ 정상 토큰은 보통 '.'이 2개 들어간 3부분 구조인데, 지금 값엔 '.'이 {TOKEN.count('.')}개입니다. 다른 값(Client Secret 등)을 넣었을 가능성이 있습니다.")
else:
    print("[진단] DISCORD_TOKEN 환경변수 자체가 비어있거나 존재하지 않습니다.")

VOTE_LABEL = {"attend": "참여", "non_attend": "미참", "boarding": "부속", "late_attend": "늦참"}

_lock = threading.Lock()
_state = {"id": "none", "status": "idle", "openAt": 0.0, "round": 0}
_entries = {}
_profiles = {}
_history = {}
_last = None

def now_ms() -> float:
    return time.time() * 1000.0

def board_of(rid):
    rows = sorted(_entries.get(rid, []), key=lambda x: x["arrivalMs"])
    return [{"nickname": r["nickname"], "deltaMs": r["deltaMs"], "votingType": r["votingType"],
             "className": r.get("className"), "classType": r.get("classType"),
             "source": r.get("source", "web")} for r in rows]

def archive_current():
    global _last
    b = board_of(_state["id"])
    if b:
        counts = {}
        for e in b:
            counts[e["votingType"]] = counts.get(e["votingType"], 0) + 1
        _last = {"round": _state["round"], "board": b, "counts": counts,
                 "web": sum(1 for e in b if e["source"] == "web"),
                 "discord": sum(1 for e in b if e["source"] == "discord")}

def arm_round(delay_sec: float, opened_by: str = "web"):
    with _lock:
        archive_current()
        _state["round"] += 1
        _state["id"] = f"r{_state['round']}-{int(now_ms())}"
        _state["status"] = "armed"
        _state["openAt"] = now_ms() + delay_sec * 1000.0
        _entries[_state["id"]] = []
        snap = dict(_state)
    print(f"\n=== 거점전 테스트 — {delay_sec:.0f}초 후 오픈 ({opened_by}에서 시작) ===")
    return snap

def record_vote(nickname: str, rid: str, vtype: str, arrival: float, source: str):
    nickname = (nickname or "").strip()
    if vtype not in VOTE_LABEL:
        return False, {"error": "알 수 없는 선택지입니다."}
    with _lock:
        if rid != _state["id"]:
            return False, {"error": "이전 테스트입니다. 새로고침하세요."}
        if _state["status"] != "armed" or arrival < _state["openAt"]:
            return False, {"error": "아직 열리지 않았습니다."}

        rows = _entries.setdefault(rid, [])
        mine = next((r for r in rows if r["nickname"] == nickname), None)
        dup = False
        if mine:
            dup = (mine["votingType"] == vtype)
            mine["votingType"] = vtype
        else:
            p = _profiles.get(nickname) or {}
            mine = {"nickname": nickname, "arrivalMs": arrival,
                    "deltaMs": int(round(arrival - _state["openAt"])),
                    "votingType": vtype, "className": p.get("name"),
                    "classType": p.get("type"), "source": source}
            rows.append(mine)
            _history.setdefault(nickname, []).append(mine["deltaMs"])

        b = board_of(rid)
        rank = next(i + 1 for i, r in enumerate(b) if r["nickname"] == nickname)
        result = {"rank": rank, "deltaMs": mine["deltaMs"], "votingType": vtype,
                  "duplicated": dup, "board": b, "source": mine["source"]}
    if not dup:
        tag = "앱" if source == "discord" else "웹"
        print(f"  {rank:>3}등  [{tag}] {nickname:<14} {VOTE_LABEL[vtype]:<3} +{result['deltaMs']}ms")
    return True, result

HTML = r"""<!DOCTYPE html>
<html lang="ko"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>거점전 선착순 연습</title>
<style>
:root{--color-bg-deep:#0c0a12;--color-bg-mid:#17131f;--color-accent:#a56cff;
--color-accent-soft:#a56cff29;--color-text-main:#f2eee6;--color-text-dim:#a79fb8;
--color-text-faint:#5c5568;--color-line:#ffffff14}
:root{--background:var(--color-bg-deep);--foreground:var(--color-text-main);
--card-bg:var(--color-bg-mid);--border-color:var(--color-line);
--muted:var(--color-text-dim);--accent:var(--color-accent)}
html{color-scheme:dark;height:100%}
html,body{max-width:100vw;overflow-x:hidden}
body{min-height:100%;color:var(--foreground);background:var(--background);
-webkit-font-smoothing:antialiased;flex-direction:column;display:flex;
font-family:-apple-system,BlinkMacSystemFont,Segoe UI,Apple SD Gothic Neo,Noto Sans KR,Roboto,sans-serif}
*{box-sizing:border-box;margin:0;padding:0}
button{font-family:inherit}

.main{flex-direction:column;align-items:center;gap:16px;min-height:100dvh;
padding:24px 16px 48px;display:flex}
.header{justify-content:space-between;align-items:center;width:100%;max-width:480px;display:flex}
.nickname{font-weight:600}
.logoutButton{border:1px solid var(--border-color);color:var(--muted);cursor:pointer;
background:0 0;border-radius:6px;padding:6px 12px;font-size:.85rem}
.card{border:1px solid var(--border-color);background:var(--card-bg);border-radius:16px;
width:100%;max-width:480px;padding:28px 24px}
.title{margin:0 0 8px;font-size:1.25rem}
.dateLine{margin:0 0 4px;font-weight:600}
.instruction{color:var(--muted);margin:0 0 20px;font-size:.875rem}

.buttonRow{grid-template-columns:repeat(2,1fr);gap:10px;display:grid}
.voteButton{border:1px solid var(--border-color);color:var(--foreground);cursor:pointer;
background:0 0;border-radius:10px;padding:14px 12px;font-size:1rem;font-weight:600}
.voteButton:disabled{opacity:.5;cursor:not-allowed}
.primary{border-color:var(--accent);color:var(--accent)}
.grey{border-color:var(--muted)}
.green{color:#2f9e44;border-color:#2f9e44}
.danger{color:#e5484d;border-color:#e5484d}
.selected{background:color-mix(in srgb,currentColor 15%,transparent)}

.notice{color:var(--muted);margin-top:16px;font-size:.9rem;line-height:1.5}
.warning{color:#f0a000;margin-top:16px;font-size:.9rem;line-height:1.5}
.message{margin-top:16px;font-size:.95rem;font-weight:600}
.error{color:#e5484d;margin-top:8px;font-size:.85rem}

.classSection{border-top:1px solid var(--border-color);margin-top:12px;padding-top:16px}
.classStep{flex-direction:column;gap:10px;display:flex}
.classTypeRow{grid-template-columns:repeat(3,1fr);gap:8px;display:grid}
.classTypeButton{border:1px solid var(--border-color);color:var(--foreground);text-align:center;
cursor:pointer;background:0 0;border-radius:10px;padding:14px 6px;font-size:.8rem;font-weight:600}
.classTypeButton:hover{border-color:var(--accent);color:var(--accent)}
.classBackButton{color:var(--muted);cursor:pointer;background:0 0;border:none;
align-self:flex-start;padding:0;font-size:.8rem}
.classGrid{grid-template-columns:repeat(auto-fill,minmax(72px,1fr));gap:10px;display:grid}
.classCard{border:2px solid var(--border-color);color:var(--foreground);cursor:pointer;
background:0 0;border-radius:10px;flex-direction:column;align-items:center;gap:6px;
padding:8px 4px;display:flex}
.classCardSelected{border-color:var(--accent);background:color-mix(in srgb,var(--accent) 15%,transparent)}
.classCardLabel{text-align:center;font-size:.75rem;line-height:1.2}
.classIconPlaceholder{background:var(--border-color);border-radius:8px;width:48px;height:48px;
display:flex;align-items:center;justify-content:center;font-size:.7rem;color:var(--color-text-faint)}

.tabBar{background:var(--background);border:1px solid var(--border-color);border-radius:12px;
grid-template-columns:repeat(3,1fr);gap:6px;margin-bottom:20px;padding:4px;display:grid}
.tabButton{color:var(--muted);cursor:pointer;background:0 0;border:none;border-radius:9px;
padding:10px 8px;font-size:.85rem;font-weight:600}
.tabButtonActive{background:var(--card-bg);color:var(--accent);box-shadow:0 0 0 1px var(--accent)}
@media (max-width:480px){.tabBar{z-index:1;position:sticky;top:0}}

.countdown{font-variant-numeric:tabular-nums;align-items:baseline;gap:8px;margin-top:16px;display:flex}
.countdownSegment{font-size:1.75rem;font-weight:700}
.countdownSoon{color:var(--accent);margin-top:16px;font-size:1.1rem;font-weight:700}

.summaryList{flex-direction:column;gap:8px;margin:16px 0 0;padding:0;list-style:none;display:flex}
.summaryItem{border:1px solid var(--border-color);border-radius:8px;justify-content:space-between;
padding:10px 12px;font-size:.9rem;display:flex}

.rankItem{border:1px solid var(--border-color);border-radius:8px;align-items:center;gap:10px;
padding:9px 12px;font-size:.9rem;display:flex}
.rankItem.first{border-color:var(--accent)}
.rankItem.me{background:var(--color-accent-soft)}
.rankNo{font-variant-numeric:tabular-nums;width:26px;color:var(--muted);font-weight:700}
.rankName{flex:1;min-width:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.rankCls{font-size:.75rem;color:var(--muted);white-space:nowrap}
.rankMs{font-variant-numeric:tabular-nums;color:var(--muted);font-size:.85rem}
.rankItem.first .rankNo,.rankItem.first .rankMs{color:var(--accent)}
.srcTag{font-size:.65rem;font-weight:700;border-radius:4px;padding:2px 5px;white-space:nowrap}
.srcTag.web{background:var(--color-accent-soft);color:var(--accent)}
.srcTag.discord{background:#5865f229;color:#8b94f5}
.hostBar{border-top:1px dashed var(--border-color);margin-top:20px;padding-top:14px}
.hostToggle{color:var(--muted);cursor:pointer;background:0 0;border:none;padding:0;font-size:.8rem}
.hostRow{gap:8px;margin-top:12px;display:flex;flex-wrap:wrap}
.hostBtn{border:1px solid var(--border-color);color:var(--foreground);cursor:pointer;background:0 0;
border-radius:8px;padding:9px 12px;font-size:.8rem;font-weight:600}
.hostBtn:hover{border-color:var(--accent);color:var(--accent)}
.loginRow{gap:8px;margin-top:16px;display:flex}
.loginInput{flex:1;min-width:0;border:1px solid var(--border-color);background:var(--background);
color:var(--foreground);border-radius:8px;padding:11px 12px;font-size:1rem;outline:none}
.loginInput:focus{border-color:var(--accent)}
</style></head><body>
<div class="main">
  <div class="header">
    <span class="nickname" id="hdrNick"></span>
    <button class="logoutButton" id="hdrOut" style="display:none">로그아웃</button>
  </div>
  <div class="card" id="card">불러오는 중…</div>
</div>
<script>
const TL={Succession:"전승",Awaken:"각성",Else:"기타(아처, 샤이, 스칼라)"};
const ELSE_C=["아처","샤이","스칼라"];
const DUAL_C=["워리어","소서러","레인저","자이언트","금수랑","무사","발키리","매화","위자드","위치",
"쿠노이치","닌자","다크나이트","격투가","미스틱","란","가디언","하사신","노바","세이지","커세어",
"드라카니아","우사","매구","도사","데드아이"];
const VOTES=[{t:"attend",c:"primary"},{t:"non_attend",c:"grey"},
{t:"boarding",c:"green"},{t:"late_attend",c:"danger"}];
const VL={attend:"참여",non_attend:"미참",boarding:"부속",late_attend:"늦참"};
const CLASS_SHOW=["attend","boarding"];
const clsFor=t=>t==="Else"?ELSE_C:DUAL_C;
const $=id=>document.getElementById(id);
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const pad=n=>String(n).padStart(2,"0");

let nick=localStorage.getItem('vs_nick'),prof=null;
let st=null,board=[],last=null,offset=0;
let tab='process',pickType=null,showClass=false,hostOpen=false;
let myVote=null,myRank=null,myMs=null,msg=null,err=null,busy=false;
let autoSwitched=false;

async function api(p,b){
  const o=b?{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify(b)}:{};
  return (await fetch(p,o)).json();
}
async function sync(){
  let best=1e9;
  for(let i=0;i<5;i++){
    const t0=Date.now(),j=await api('/api/time'),t1=Date.now();
    if(t1-t0<best){best=t1-t0;offset=j.now-(t1-(t1-t0)/2);}
  }
}
const srvNow=()=>Date.now()+offset;
const isLive=()=>st&&st.status==='armed'&&srvNow()>=st.openAt;

async function pull(){
  const j=await api('/api/state');
  const prevId=st&&st.id;
  st=j.state;board=j.board;last=j.last;
  if(st.id!==prevId){myVote=null;myRank=null;myMs=null;msg=null;err=null;autoSwitched=false;showClass=false;}
  if(isLive()&&!autoSwitched){autoSwitched=true;tab='process';}
  render();
}
async function castVote(type){
  if(busy)return;
  busy=true;err=null;render();
  const j=await api('/api/vote',{nickname:nick,roundId:st.id,type});
  busy=false;
  if(j.ok){
    myVote=j.votingType;myRank=j.rank;myMs=j.deltaMs;board=j.board;
    msg=j.duplicated?`이미 ${VL[j.votingType]}를 선택한 상태입니다.`:`${VL[j.votingType]} 선택.`;
    showClass=CLASS_SHOW.includes(j.votingType);
  }else{err=j.error;}
  render();
}
async function pickClass(name){
  const j=await api('/api/profile',{nickname:nick,name,type:pickType});
  prof=j.profile;pickType=null;render();
}

function classSectionHTML(){
  if(!showClass||!CLASS_SHOW.includes(myVote))return '';
  let inner;
  if(pickType===null){
    inner=`<div class="classStep"><div class="classTypeRow">
      ${Object.keys(TL).map(t=>`<button class="classTypeButton" data-t="${t}">${TL[t]}</button>`).join('')}
    </div></div>`;
  }else{
    inner=`<div class="classStep">
      <button class="classBackButton" id="clsBack">‹ 직업 종류 다시 선택</button>
      <div class="classGrid">${clsFor(pickType).map(n=>`
        <button class="classCard ${prof&&prof.name===n&&prof.type===pickType?'classCardSelected':''}" data-n="${esc(n)}">
          <span class="classIconPlaceholder">${esc(n.slice(0,2))}</span>
          <span class="classCardLabel">${esc(n)}</span></button>`).join('')}</div></div>`;
  }
  return `<div class="classSection">
    ${prof?`<p class="notice">현재 직업: ${esc(prof.name)} (${TL[prof.type].split('(')[0].trim()})<br>직업을 변경하시려면 아래에서 다시 선택해주세요.</p>`
          :`<p class="warning">⚠️ 직업 미등록! 아래에서 직업을 등록해야 인원제한결과에 포함됩니다.</p>`}
    ${inner}</div>`;
}

function processHTML(){
  const live=isLive();
  return `<h1 class="title">거점전 설문조사${live?'':' (대기중)'}</h1>
  <p class="dateLine">거점전 선착순 테스트</p>
  <p class="instruction">선택지는 하나만 선택해주세요. (부속인 경우 부속만 선택)</p>
  <div class="buttonRow">${VOTES.map(v=>`
    <button class="voteButton ${v.c} ${myVote===v.t?'selected':''}" data-v="${v.t}"
      ${(!live||busy)?'disabled':''}>${VL[v.t]}</button>`).join('')}</div>
  ${myRank?`<p class="message">서버 도착 ${myMs}ms · <strong>${myRank}등</strong></p>`:''}
  ${msg?`<p class="notice">${esc(msg)}</p>`:''}
  ${err?`<p class="error">${esc(err)}</p>`:''}
  ${!live?'<p class="notice">아직 테스트가 열리지 않았습니다. 대기중 탭에서 카운트다운을 확인하세요.</p>':''}
  ${classSectionHTML()}
  <div class="classSection"><p class="dateLine">순위 (서버 도착 순)</p>
  <ul class="summaryList">${board.length===0?'<li class="summaryItem"><span>아직 신청자가 없습니다.</span></li>'
    :board.map((e,i)=>`<li class="rankItem ${i===0?'first':''} ${e.nickname===nick?'me':''}">
      <span class="rankNo">${i+1}</span><span class="rankName">${esc(e.nickname)}</span>
      <span class="srcTag ${e.source==='discord'?'discord':'web'}">${e.source==='discord'?'앱':'웹'}</span>
      <span class="rankCls">${esc(VL[e.votingType])}${e.className?' · '+esc(e.className):''}</span>
      <span class="rankMs">${e.deltaMs}ms</span></li>`).join('')}</ul></div>`;
}

function waitHTML(){
  if(!st||st.status!=='armed')
    return `<h1 class="title">거점전 설문조사 (대기중)</h1>
    <p class="instruction">예약된 테스트가 없습니다. 아래 관리자 모드에서 테스트를 시작하세요.</p>`;
  const left=Math.max(0,st.openAt-srvNow());
  const s=Math.floor(left/1000);
  return `<h1 class="title">거점전 설문조사 (대기중)</h1>
  <p class="dateLine">거점전 선착순 테스트</p>
  <p class="instruction">설문이 공개되면 자동으로 진행중 탭으로 전환됩니다.</p>
  ${left<=0?'<p class="countdownSoon">곧 설문이 열립니다...</p>'
    :`<div class="countdown"><span class="countdownSegment">${pad(Math.floor(s/3600))}:${pad(Math.floor(s%3600/60))}:${pad(s%60)}</span></div>`}`;
}

function completeHTML(){
  if(!last)return `<h1 class="title">이전 테스트 결과</h1><p class="instruction">아직 완료된 테스트가 없습니다.</p>`;
  const c=last.counts;
  return `<h1 class="title">이전 테스트 결과</h1>
  <ul class="summaryList">${Object.keys(VL).map(k=>`
    <li class="summaryItem"><span>${VL[k]}</span><span>${c[k]||0}명</span></li>`).join('')}</ul>
  <p class="notice">총 ${last.board.length}명 참여</p>
  <ul class="summaryList">${last.board.map((e,i)=>`
    <li class="rankItem ${i===0?'first':''} ${e.nickname===nick?'me':''}">
    <span class="rankNo">${i+1}</span><span class="rankName">${esc(e.nickname)}</span>
    <span class="srcTag ${e.source==='discord'?'discord':'web'}">${e.source==='discord'?'앱':'웹'}</span>
    <span class="rankCls">${esc(VL[e.votingType])}${e.className?' · '+esc(e.className):''}</span>
    <span class="rankMs">${e.deltaMs}ms</span></li>`).join('')}</ul>`;
}

function render(){
  if(!nick){
    if($('ni')) return;
    $('hdrNick').textContent='';$('hdrOut').style.display='none';
    $('card').innerHTML=`<h1 class="title">거점전 선착순 연습</h1>
      <p class="instruction">가문명을 입력하고 입장하세요. 웹과 디스코드 앱이 <strong>같은 테스트·같은 순위표</strong>를 공유합니다. 디스코드에서 참여할 분은 디스코드 표시 이름과 같은 가문명을 쓰세요.</p>
      <div class="loginRow"><input class="loginInput" id="ni" placeholder="가문명 입력" maxlength="16">
      <button class="voteButton primary" id="jb" style="padding:11px 18px;font-size:.9rem">입장</button></div>`;
    const i=$('ni');
    const go=async()=>{const v=i.value.trim();if(!v)return;
      nick=v;localStorage.setItem('vs_nick',v);
      prof=(await api('/api/profile?nickname='+encodeURIComponent(v))).profile;render();};
    $('jb').onclick=go;i.addEventListener('keydown',e=>{if(e.key==='Enter')go()});i.focus();
    return;
  }
  $('hdrNick').textContent=nick;
  $('hdrOut').style.display='';
  $('hdrOut').onclick=()=>{localStorage.removeItem('vs_nick');nick=null;prof=null;render()};

  const tabs={process:'진행중',wait:'대기중',complete:'이전 테스트'};
  $('card').innerHTML=`<div class="tabBar" role="tablist">
    ${Object.keys(tabs).map(k=>`<button class="tabButton ${tab===k?'tabButtonActive':''}" data-tab="${k}">${tabs[k]}</button>`).join('')}
    </div><div class="tabContent">
    ${tab==='process'?processHTML():tab==='wait'?waitHTML():completeHTML()}</div>
    <div class="hostBar"><button class="hostToggle" id="ht">${hostOpen?'▲ 관리자 모드 닫기':'▼ 관리자 모드 (테스트 진행)'}</button>
    ${hostOpen?`<div class="hostRow">
      <button class="hostBtn" data-d="5">5초 후 오픈</button>
      <button class="hostBtn" data-d="10">10초 후 오픈</button>
      <button class="hostBtn" data-d="30">30초 후 오픈</button>
      <button class="hostBtn" data-d="-1">초기화</button></div>
      <p class="notice" style="font-size:.8rem">테스트를 열면 접속 중인 모두의 화면이 동시에 카운트다운으로 바뀝니다.</p>`:''}</div>`;

  document.querySelectorAll('[data-tab]').forEach(b=>b.onclick=()=>{tab=b.dataset.tab;render()});
  document.querySelectorAll('[data-v]').forEach(b=>b.onclick=()=>castVote(b.dataset.v));
  document.querySelectorAll('[data-t]').forEach(b=>b.onclick=()=>{pickType=b.dataset.t;render()});
  document.querySelectorAll('[data-n]').forEach(b=>b.onclick=()=>pickClass(b.dataset.n));
  const cb=$('clsBack');if(cb)cb.onclick=()=>{pickType=null;render()};
  $('ht').onclick=()=>{hostOpen=!hostOpen;render()};
  document.querySelectorAll('[data-d]').forEach(b=>b.onclick=async()=>{
    const d=Number(b.dataset.d);
    await api(d<0?'/api/reset':'/api/arm',d<0?{}:{delay:d});
    if(d>=0)tab='wait';
    pull();});
}
(async function(){
  await sync();
  if(nick)prof=(await api('/api/profile?nickname='+encodeURIComponent(nick))).profile;
  await pull();
  setInterval(pull,1000);
  setInterval(()=>{if(tab==='wait'&&st&&st.status==='armed')render();},200);
  setInterval(sync,60000);
})();
</script></body></html>
"""

class Handler(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"

    def log_message(self, *a):
        pass

    def _send(self, body, ctype="application/json; charset=utf-8", code=200):
        raw = body.encode("utf-8")
        self.send_response(code)
        self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(raw)))
        self.send_header("Cache-Control", "no-store")
        self.end_headers()
        self.wfile.write(raw)

    def _json(self, obj, code=200):
        self._send(json.dumps(obj, ensure_ascii=False), code=code)

    def _read_body(self):
        n = int(self.headers.get("Content-Length") or 0)
        if not n:
            return {}
        try:
            return json.loads(self.rfile.read(n).decode("utf-8"))
        except Exception:
            return {}

    def do_GET(self):
        path = urlparse(self.path).path
        if path == "/":
            return self._send(HTML, "text/html; charset=utf-8")
        if path == "/api/time":
            return self._json({"now": now_ms()})
        if path == "/api/state":
            with _lock:
                return self._json({"state": _state, "board": board_of(_state["id"]), "last": _last})
        if path == "/api/profile":
            q = parse_qs(urlparse(self.path).query)
            with _lock:
                return self._json({"profile": _profiles.get((q.get("nickname") or [""])[0])})
        return self._json({"error": "not found"}, 404)

    def do_POST(self):
        arrival = now_ms()
        path = urlparse(self.path).path
        data = self._read_body()

        if path == "/api/vote":
            ok, res = record_vote(data.get("nickname"), data.get("roundId"),
                                  data.get("type"), arrival, "web")
            return self._json({"ok": ok, **res})

        if path == "/api/arm":
            d = data.get("delay")
            return self._json({"ok": True, "state": arm_round(float(d) if d is not None else 5.0, "웹")})

        if path == "/api/reset":
            with _lock:
                archive_current()
                _state["status"] = "idle"
                _state["openAt"] = 0.0
                return self._json({"ok": True, "state": _state})

        if path == "/api/profile":
            nick = (data.get("nickname") or "").strip()
            with _lock:
                _profiles[nick] = {"name": data.get("name"), "type": data.get("type")}
                return self._json({"profile": _profiles[nick]})

        return self._json({"error": "not found"}, 404)

class VoteServer(ThreadingHTTPServer):
    request_queue_size = 512
    daemon_threads = True
    allow_reuse_address = True

def local_ips():
    import socket
    ips = set()
    try:
        s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        s.connect(("8.8.8.8", 80))
        ips.add(s.getsockname()[0])
        s.close()
    except Exception:
        pass
    return sorted(ips)

def start_web():
    srv = VoteServer(("0.0.0.0", PORT), Handler)
    threading.Thread(target=srv.serve_forever, daemon=True).start()
    print("=" * 56)
    print("  거점전 선착순 통합 연습장")
    print("=" * 56)
    print(f"  웹 주소:        http://localhost:{PORT}")
    for ip in local_ips():
        print(f"  같은 와이파이:  http://{ip}:{PORT}")
    print("\n  외부(다른 인터넷)에서 접속하려면 새 창에서:")
    print(f"    cloudflared tunnel --url http://localhost:{PORT}")
    return srv

def run_discord():
    import asyncio
    import discord
    from discord import app_commands, ui
    from discord.ext import commands, tasks

    intents = discord.Intents.default()
    bot = commands.Bot(command_prefix="!", intents=intents)
    cfg = {"channel_id": None, "announced": None}

    def embed_for(closed=False):
        with _lock:
            no = _state["round"]
            b = board_of(_state["id"])
            lag = _state.get("lag", 0)
        e = discord.Embed(
            title="⚔️ 거점전 선착순 테스트",
            description="빨리 누르세요!" if not closed else "테스트 종료",
            color=discord.Color.dark_gold() if not closed else discord.Color.greyple())
        if b:
            lines = []
            for i, en in enumerate(b[:15], 1):
                mark = "🥇" if i == 1 else f"{i}."
                tag = "📱" if en["source"] == "discord" else "🌐"
                lines.append(f"{mark} {tag} **{en['nickname']}** — {en['deltaMs']}ms")
            w = sum(1 for x in b if x["source"] == "web")
            e.add_field(name=f"순위 ({len(b)}명 · 🌐웹 {w} / 📱앱 {len(b)-w})",
                        value="\n".join(lines), inline=False)
            if len(b) > 15:
                e.set_footer(text=f"… 외 {len(b)-15}명")
        else:
            e.add_field(name="순위", value="아직 아무도 누르지 않았습니다.", inline=False)
        return e

    class VoteView(ui.View):
        def __init__(self):
            super().__init__(timeout=None)

        async def _vote(self, interaction, vtype):
            arrival = now_ms()
            with _lock:
                rid = _state["id"]
                lag = _state.get("lag", 0)
            ok, res = record_vote(interaction.user.display_name, rid, vtype, arrival, "discord")
            if lag > 0:
                await asyncio.sleep(lag)
            try:
                if not ok:
                    return await interaction.response.send_message(res["error"], ephemeral=True)
                if res["duplicated"]:
                    return await interaction.response.send_message(
                        f"이미 {VOTE_LABEL[vtype]}를 선택한 상태입니다. (현재 {res['rank']}등)", ephemeral=True)
                await interaction.response.send_message(
                    f"✅ **{res['rank']}등** · 도착 {res['deltaMs']}ms", ephemeral=True)
            except discord.NotFound:
                print(f"  [만료] {interaction.user.display_name} — 3초 초과, 응답 실패")

        @ui.button(label="참여", style=discord.ButtonStyle.primary, custom_id="arena_attend")
        async def attend(self, i: discord.Interaction, b: ui.Button):
            await self._vote(i, "attend")

        @ui.button(label="부속", style=discord.ButtonStyle.success, custom_id="arena_boarding")
        async def boarding(self, i: discord.Interaction, b: ui.Button):
            await self._vote(i, "boarding")

        @ui.button(label="미참", style=discord.ButtonStyle.secondary, custom_id="arena_non")
        async def non_attend(self, i: discord.Interaction, b: ui.Button):
            await self._vote(i, "non_attend")

        @ui.button(label="늦참", style=discord.ButtonStyle.danger, custom_id="arena_late")
        async def late(self, i: discord.Interaction, b: ui.Button):
            await self._vote(i, "late_attend")

    async def run_round(channel, rid, open_at, no):
        left = (open_at - now_ms()) / 1000
        try:
            await channel.send(f" **거점전 투표 신청 테스트** — {left:.0f}초 후 시작합니다. 준비하세요!")
        except discord.HTTPException:
            return
        for mark in (5, 3, 2, 1):
            wait = (open_at - now_ms()) / 1000 - mark
            if wait > 0:
                await asyncio.sleep(wait)
                try:
                    await channel.send(f"**{mark}**")
                except discord.HTTPException:
                    pass
        rest = (open_at - now_ms()) / 1000
        if rest > 0:
            await asyncio.sleep(rest)

        view = VoteView()
        try:
            msg = await channel.send("@everyone **거점전 투표 신청 시작**", embed=embed_for(), view=view)
        except discord.HTTPException:
            return

        for _ in range(15):
            await asyncio.sleep(2)
            with _lock:
                if _state["id"] != rid:
                    return
            try:
                await msg.edit(embed=embed_for())
            except discord.HTTPException:
                pass
        try:
            await msg.edit(embed=embed_for(closed=True), view=None)
        except discord.HTTPException:
            pass

    @tasks.loop(seconds=0.3)
    async def watcher():
        if not cfg["channel_id"]:
            return
        with _lock:
            rid, status, open_at, no = _state["id"], _state["status"], _state["openAt"], _state["round"]
        if status == "armed" and rid != cfg["announced"]:
            cfg["announced"] = rid
            ch = bot.get_channel(cfg["channel_id"])
            if ch:
                asyncio.create_task(run_round(ch, rid, open_at, no))

    @bot.tree.command(name="연습채널설정", description="현재 채널을 연습 채널로 지정합니다.")
    async def set_channel(interaction: discord.Interaction):
        cfg["channel_id"] = interaction.channel_id
        await interaction.response.send_message(
            "✅ 이 채널을 연습 채널로 지정했습니다. 웹에서 테스트를 열어도 여기로 알립니다.", ephemeral=True)

    @bot.tree.command(name="연습시작", description="선착순 테스트를 시작합니다. (웹과 순위표 공유)")
    @app_commands.describe(초="몇 초 뒤에 열지 (기본 10)", 지연="봇 응답을 늦춰 실전 병목 재현 (초)")
    async def start(interaction: discord.Interaction, 초: int = 10, 지연: float = 0.0):
        if not cfg["channel_id"]:
            cfg["channel_id"] = interaction.channel_id
        초 = max(5, min(초, 300))
        with _lock:
            _state["lag"] = max(0.0, min(지연, 5.0))
        arm_round(초, "디스코드")
        await interaction.response.send_message(
            f"테스트를 예약했습니다. 웹 접속자에게도 동시에 카운트다운이 표시됩니다.", ephemeral=True)

    @bot.tree.command(name="연습결과", description="마지막 테스트 순위표")
    async def result(interaction: discord.Interaction):
        await interaction.response.send_message(embed=embed_for(closed=True), ephemeral=True)

    @bot.tree.command(name="내기록", description="내 반응속도 통계")
    async def stats(interaction: discord.Interaction):
        rec = _history.get(interaction.user.display_name)
        if not rec:
            return await interaction.response.send_message(
                "기록이 없습니다. (웹 가문명과 디스코드 표시 이름이 같아야 합산됩니다)", ephemeral=True)
        e = discord.Embed(title=f"📊 {interaction.user.display_name}", color=discord.Color.blurple())
        e.add_field(name="참여", value=f"{len(rec)}회")
        e.add_field(name="최고", value=f"{min(rec)}ms")
        e.add_field(name="평균", value=f"{int(statistics.mean(rec))}ms")
        if len(rec) > 1:
            e.add_field(name="편차", value=f"±{int(statistics.pstdev(rec))}ms", inline=False)
        await interaction.response.send_message(embed=e, ephemeral=True)

    @bot.event
    async def on_ready():
        bot.add_view(VoteView())
        try:
            n = await bot.tree.sync()
            print(f"\n  디스코드 로그인: {bot.user} (명령 {len(n)}개)")
            print("  연습할 채널에서 /연습채널설정 을 1회 실행하세요.")
        except Exception as e:
            print(f"  명령 동기화 실패: {e}")
        if not watcher.is_running():
            watcher.start()

    bot.run(TOKEN)

if __name__ == "__main__":
    start_web()
    if TOKEN:
        print("\n  디스코드 봇 연결 중… (웹/앱 순위표 공유)")
        try:
            run_discord()
        except ImportError:
            print("\n  [알림] discord.py 가 없습니다.  pip install -U discord.py")
            print("  웹 전용으로 계속 실행합니다. 종료: Ctrl+C\n")
            threading.Event().wait()
        except Exception as e:
            # 토큰이 잘못됐거나 디스코드 연결이 실패해도
            # 웹 서버는 절대 같이 죽지 않아야 함
            print(f"\n  [경고] 디스코드 봇 연결 실패: {type(e).__name__}: {e}")
            print("  DISCORD_TOKEN 값을 확인하세요. 웹은 계속 정상 동작합니다.\n")
            threading.Event().wait()
    else:
        print("\n  DISCORD_TOKEN 이 없어 웹 전용으로 실행합니다.")
        print("  Render의 Environment 탭에 DISCORD_TOKEN 값을 넣어주세요.")
        print("\n  등수 기준: 요청이 서버에 도착한 순서 | 종료: Ctrl+C\n")
        try:
            threading.Event().wait()
        except KeyboardInterrupt:
            print("\n종료합니다.")
