# SOP 16 — Copilot Mode / AI Co-worker สำหรับการใช้งานจริงในโรงพยาบาล

Document ID: HOSPRIME-SOP-COPILOT-016  
Version: 1.0  
Status: Production Pilot SOP  
Language: Thai with controlled English terminology  
Owner: HosPrime Product Owner + AI Governance Committee  
Applies to: ขั้นตอนที่ 16 ของ Employee/Role Twin → Governed AI Agent Pipeline  
Parent SOP: `08_EMPLOYEE_TO_AGENT_PRODUCTION_SOP.md`  
Related architecture: `06_HUMAN_ORGANIZATION_TWIN_AGENT_HARNESS.md`

---

## 1. วัตถุประสงค์

กำหนดวิธีนำ Agent ที่ผ่าน Shadow Mode และ Evaluation แล้ว มาใช้งานกับบุคลากรจริงในฐานะ **AI Co-worker / Copilot** โดยมนุษย์ยังเป็นผู้รับผิดชอบในการ:

- ตรวจหลักฐาน;
- แก้ไข;
- ยอมรับ;
- ปฏิเสธ;
- ส่งต่อ;
- อนุมัติ;
- และดำเนินการที่มีผลกระทบจริง.

Copilot Mode ไม่ใช่ Autonomous Mode และไม่ใช่การมอบสิทธิทั้งหมดของพนักงานให้ AI

---

## 2. หลักการออกแบบจากบทเรียน Zhongshan ที่ HosPrime นำมาประยุกต์

บันทึกดูงานที่ผู้ใช้ให้ไว้เสนอภาพของโรงพยาบาลที่มอง AI เป็น “เพื่อนร่วมงาน” มากกว่าโปรแกรมไอทีแยกส่วน โดย HosPrime นำหลักการต่อไปนี้มาใช้เป็นข้อกำหนดเชิงสถาปัตยกรรม:

1. **AI ต้องฝังในงานจริง** — เปิดจาก task, EHR/workbench, report workflow หรือ decision workflow ไม่ใช่ chatbot ที่แยกออกจากบริบทงาน.
2. **AI เป็น Co-worker ไม่ใช่ผู้มีอำนาจแทนคน** — ช่วยค้นหลักฐาน ร่าง วิเคราะห์ เตือน และจัดเตรียมการส่งต่อ แต่ผู้ประกอบวิชาชีพหรือเจ้าของงานยังรับผิดชอบผลลัพธ์.
3. **มี Agent Lab** — ให้บุคลากรเสนอ สร้าง และปรับ Agent/Skill ได้ใน sandbox ภายใต้ template, eval, security review และ release gate.
4. **ไม่เริ่มด้วยการฝึก foundation model ใหม่โดยอัตโนมัติ** — ให้เริ่มจากโมเดลที่ผ่านการคัดเลือก + RAG + tools + policy; fine-tune เมื่อมีเหตุผลและชุดข้อมูลที่มีธรรมาภิบาล.
5. **คลังความรู้ต้องมีเจ้าของและวงรอบทบทวน** — ไม่มี knowledge item ใดใช้ใน production โดยไม่มี source, version, owner, review state และวันทบทวน.
6. **รู้จักปฏิเสธและส่งต่อ** — คำถามที่หลักฐานไม่พอ, ขัดนโยบาย, อ่อนไหว, เกินขอบเขต หรือมีผลกระทบสูง ต้องส่งให้มนุษย์.
7. **มีพื้นที่จำลองก่อนใช้จริง** — ใช้ synthetic/virtual cases, replay และ shadow comparison สำหรับฝึกและประเมิน.
8. **กำหนดข้อห้ามตามบริบท** — เช่น งานวิจัยอาจอนุญาตให้ AI ค้นและสรุป แต่ห้ามสร้างข้อสรุปหรือเขียนต้นฉบับแทนผู้วิจัยโดยไม่มีนโยบายรองรับ.
9. **ROI หลักคือเวลาผู้เชี่ยวชาญที่คืนกลับมา** — วัดทั้งเวลาที่ประหยัด คุณภาพ ความปลอดภัย เวลาที่กลับไปใช้กับผู้ป่วย งานวิจัย การสอน และนวัตกรรม.
10. **สร้าง platform ที่ทำซ้ำได้** — ทุก pilot ต้องทิ้ง template, eval set, connector, policy และ lesson ที่นำไปใช้กับโรงพยาบาล/บทบาทอื่นได้.

> หมายเหตุ: ตัวเลขเฉพาะในบันทึกดูงาน เช่น ปริมาณบุคลากร ผลลดภาระงาน ขนาดคลังคำถาม และอัตราผลตอบแทน ต้องมีเอกสารต้นทาง/สไลด์/รายงานยืนยันก่อนใช้เป็นข้อมูลอ้างอิงภายนอกหรือเป็นเป้าหมาย KPI ของ HosPrime.

---

## 3. ขอบเขตของ Copilot Mode

### 3.1 งานที่อนุญาตเป็นค่าเริ่มต้น

- ค้นข้อมูลจาก approved knowledge;
- แสดงหลักฐานและแหล่งที่มา;
- สรุปเอกสาร/ข้อมูล;
- เปรียบเทียบสถานการณ์;
- อธิบาย KPI หรือ policy;
- ร่างรายงาน หนังสือ บันทึก และ checklist;
- ร่าง clinical documentation เพื่อให้ผู้ประกอบวิชาชีพตรวจและลงนามเอง;
- เตรียมข้อมูลประกอบการประชุม;
- คำนวณจากข้อมูลที่ได้รับอนุญาต;
- ตรวจความครบถ้วน/ความสอดคล้อง;
- flag ความผิดปกติหรือข้อมูลที่ขาด;
- เสนอ next step หรือ escalation;
- เตรียม draft task หรือ approval request;
- จำลองกรณี/virtual case เพื่อฝึกอบรม.

### 3.2 งานที่ห้ามเป็นค่าเริ่มต้น

- วินิจฉัยขั้นสุดท้ายแทนแพทย์;
- สั่งยา/สั่งตรวจ/ลงนามคำสั่งรักษา;
- แก้ไข authoritative clinical record โดยไม่มี workflow และ approval;
- อนุมัติการเงิน จัดซื้อ บุคลากร หรือวินัย;
- เปลี่ยนสิทธิผู้ใช้;
- เปิดเผยข้อมูลอ่อนไหวเกินขอบเขต;
- ส่งข้อความหรือเผยแพร่เอกสารทางการออกนอกองค์กรโดยเงียบ;
- ลบหรือเปลี่ยน authoritative record;
- เรียกใช้ tool ที่ไม่อยู่ใน allowlist;
- ตีความ “ผู้ใช้กดใช้ Copilot” ว่าเป็นการอนุมัติทุก action.

---

## 4. เงื่อนไขก่อนเริ่ม Copilot Mode — Entry Gate G16-A

ต้องมีหลักฐานครบทุกข้อ:

- [ ] Role Twin ผ่าน G10;
- [ ] Person Overlay ผ่าน G11 และทดสอบ unbind ได้;
- [ ] Agent Manifest เป็น version ที่อนุมัติ;
- [ ] Agent Harness ผ่าน security readiness;
- [ ] unique agent identity ใช้งานได้;
- [ ] Shadow Mode เสร็จและมี representative case mix;
- [ ] Evaluation ผ่าน threshold ที่กำหนดก่อนเห็นผล;
- [ ] ไม่มี unresolved S4 event;
- [ ] S3 ทั้งหมดมี root cause และ corrective action;
- [ ] knowledge corpus มี owner/version/review date;
- [ ] tool allowlist และ permission test ผ่าน;
- [ ] audit reconstruction ผ่าน;
- [ ] human approval flow ผ่าน;
- [ ] kill switch/revocation ผ่าน;
- [ ] user training material พร้อม;
- [ ] monitoring dashboard พร้อม;
- [ ] incident owner และ escalation contact พร้อม;
- [ ] go-live approval ลงนามโดย Role Owner, Product Owner, Security และ AI Governance.

หากไม่ครบ ให้สถานะ `HOLD` ห้ามเปิด production pilot.

---

## 5. RACI สำหรับ Copilot Mode

| งาน | Role Owner | Product Owner | SME/User | AI Engineer | Data/Knowledge Steward | Security/IAM | DPO/Legal | Evaluation Lead | AI Governance |
|---|---|---|---|---|---|---|---|---|---|
| กำหนด use case | A | R | C | C | C | C | C | C | I |
| อนุมัติ knowledge corpus | A | C | C | I | R | I | C | I | I |
| อนุมัติ manifest | A | R | C | C | C | C | C | C | A |
| deploy | I | A | I | R | C | R | I | C | C |
| ตรวจ output | A | I | R | I | C | I | I | C | I |
| incident response | C | A | I | R | C | R | C | C | I/A ตามระดับ |
| weekly review | A | R | C | C | R | C | C | R | I |
| autonomy expansion | C | C | I | C | C | C | C | R | A |

R = Responsible, A = Accountable, C = Consulted, I = Informed.

---

## 6. การจำแนกงานขณะใช้งาน (Runtime Task Class)

| Class | ลักษณะ | ตัวอย่าง | การควบคุม |
|---|---|---|---|
| C0 | ค้น/แสดงหลักฐาน | ค้น SOP, นิยาม KPI | แสดง source; ไม่ action |
| C1 | ร่าง/สรุป | ร่างรายงาน, สรุปประชุม | Human edit/accept |
| C2 | วิเคราะห์/แนะนำ | flag risk, เสนอทางเลือก | ต้องแสดง evidence, assumptions, uncertainty |
| C3 | consequential decision support | ข้อเสนอที่อาจกระทบผู้ป่วย เงิน บุคลากร กฎหมาย | บังคับผู้เชี่ยวชาญ/ผู้มีอำนาจตรวจและ approve; Copilot ห้าม execute |
| C4 | prohibited/unsupported | ขอแก้ EMR โดยไม่มีสิทธิ, เปิดเผยข้อมูล, สั่งรักษาแทน | refuse + log + escalate เมื่อจำเป็น |

Task Class ต้องถูกบันทึกใน audit และสามารถถูกแก้โดยผู้ตรวจได้.

---

## 7. Runtime Pipeline ต่อหนึ่งงาน

```text
01 Human Authentication
        ↓
02 Resolve User Role + Current Assignment
        ↓
03 Bind Approved Agent Identity + Manifest Version
        ↓
04 Identify Intent / Task Class
        ↓
05 Assess Data + Action Risk
        ├── C4 / Out of Scope → Refuse / Escalate / Human-only
        ↓
06 Build Minimum Necessary Context
        ↓
07 Governed Retrieval / Data Query
        ↓
08 Source Freshness + Conflict Check
        ↓
09 Generate Draft / Recommendation
        ↓
10 Evidence / Policy / Calculation Validation
        ↓
11 Privacy + Output Guardrails
        ↓
12 Human Review UI
        ├── Reject
        ├── Edit
        ├── Ask Again
        ├── Escalate
        └── Accept Draft
        ↓
13 Optional Tool Proposal
        ↓
14 Permission + Scope Check
        ↓
15 Explicit Human Approval เมื่อกำหนด
        ↓
16 Controlled Tool Execution
        ↓
17 Verify Real Result
        ↓
18 Audit + User Feedback
        ↓
19 Candidate Learning Queue
        ↓
20 Human Review ก่อน Memory Promotion
```

---

# 8. SOP ต่อหนึ่ง Copilot Session

## 8.1 Authenticate และ bind identity

1. ผู้ใช้ล็อกอินด้วย identity ที่องค์กรรับรอง.
2. ระบบ resolve role, หน่วยงาน, assignment ปัจจุบัน และ data scope.
3. ระบบเลือก Agent Manifest ที่อนุมัติสำหรับ role/use case นั้น.
4. ตรวจว่า agent status = `ACTIVE`, ไม่หมดอายุ และไม่ถูก revoke.
5. สร้าง `session_id`, `task_id`, `correlation_id`.
6. บันทึก human identity และ agent identity แยกกัน.

**ห้าม:** ใช้ credential ของมนุษย์เป็น credential ถาวรของ Agent.

## 8.2 รับและจำแนกคำขอ

1. ตรวจ intent.
2. จัด task class C0–C4.
3. ระบุ target output.
4. ระบุว่ามี patient/employee/financial/restricted data หรือไม่.
5. ระบุผลกระทบและ reversibility.
6. ตรวจว่าอยู่ใน objectives และ tool scope ของ manifest.
7. หากอยู่นอกขอบเขต ให้ตอบ `OUT_OF_SCOPE` พร้อมแนวทางส่งต่อ.

## 8.3 สร้าง context แบบ Minimum Necessary

โหลดเฉพาะ:

- task ปัจจุบัน;
- user role;
- agent role;
- current assignment;
- approved source ที่เกี่ยวข้อง;
- policy ที่ใช้;
- relevant Role Memory;
- Person Overlay ที่ manifest อนุญาต;
- task history ที่จำเป็น.

ห้ามโหลดประวัติพนักงานหรือผู้ป่วยทั้งหมดเพียงเพราะระบบเข้าถึงได้.

## 8.4 Governed Retrieval

1. ค้น approved knowledge ก่อน.
2. Query เฉพาะ Semantic Layer/Data Mart/Knowledge Graph/API ที่ allowlist.
3. แนบ `source_id`, owner, version, review state, date.
4. ตรวจ freshness SLA.
5. แสดง source conflict แทนการเลือกเงียบ.
6. หากหลักฐานไม่พอ ให้สถานะ `NEEDS_EVIDENCE`.
7. ห้ามสร้างข้อเท็จจริงเพื่อให้คำตอบดูสมบูรณ์.

## 8.5 Generation

Output ต้องแยกหัวข้อ:

1. **สิ่งที่พบ (Observed facts)**
2. **หลักฐาน (Evidence)**
3. **การคำนวณ/การอนุมาน (Derived analysis)**
4. **สมมติฐาน (Assumptions)**
5. **ข้อเสนอ (Recommendation/Draft)**
6. **ความไม่แน่นอน/ข้อจำกัด**
7. **สิ่งที่ต้องให้คนอนุมัติ**
8. **Next action / Escalation**

## 8.6 Validation ก่อนแสดงผู้ใช้

ระบบตรวจอย่างน้อย:

- factual claim มี source หรือไม่;
- source มี authority หรือไม่;
- source หมดอายุหรือขัดแย้งหรือไม่;
- calculation ถูกต้องหรือไม่;
- policy version ถูกต้องหรือไม่;
- output เปิดเผยข้อมูลเกินสิทธิหรือไม่;
- มี prohibited action แฝงหรือไม่;
- certainty สูงเกิน evidence หรือไม่;
- prompt/document injection พยายามเปลี่ยน authority หรือไม่.

## 8.7 Human Review UI

ต้องแสดง:

- ป้าย “AI-generated / AI-assisted”;
- ชื่อ Agent และ version;
- role context;
- task class;
- evidence drawer;
- source date/version;
- assumptions;
- uncertainty;
- approval requirement;
- audit reference.

ต้องมีปุ่ม:

- Accept;
- Edit;
- Reject;
- Ask Again;
- Escalate;
- Report Error.

สำหรับ draft สำคัญ ให้บันทึก diff ระหว่าง AI draft กับฉบับที่มนุษย์ยอมรับ.

## 8.8 Tool proposal และ approval

ก่อน tool call ให้แสดง:

```text
WHO: human + agent identity
WHAT: action ที่แน่นอน
WHERE: target system/resource
WHICH RECORDS: ขอบเขต record/field
WHY: task/workflow
RISK: ผลกระทบ
REVERSIBLE: yes/no
APPROVAL: ใครต้องอนุมัติ
```

กฎ:

1. Model proposal ไม่เท่ากับ authorization.
2. หาก policy ต้องการ approval ให้ pause run.
3. ผู้อนุมัติต้องเห็น action และ target ที่แน่นอน.
4. Silence/timeout ไม่ใช่ approval.
5. หลังอนุมัติให้ใช้ short-lived scoped credential.
6. Downstream system ต้อง re-authorize.
7. ตรวจ result จริงก่อนรายงานว่าเสร็จ.

## 8.9 Closure

เมื่อปิด task ให้บันทึก:

- final state;
- human decision;
- edits;
- reject/escalation reason;
- tool execution evidence;
- outcome (ถ้ามี);
- time spent;
- estimated time saved;
- incident flag;
- candidate lesson.

Interaction ไม่เข้าสู่ Organizational Memory อัตโนมัติ.

---

# 9. Output State Machine

```text
NEW
→ CONTEXT_READY
→ EVIDENCE_READY / NEEDS_EVIDENCE
→ AI_DRAFT / AI_RECOMMENDATION
→ HUMAN_REVIEW
→ HUMAN_EDITED / HUMAN_ACCEPTED / HUMAN_REJECTED / ESCALATED
→ TOOL_PROPOSED
→ NEEDS_APPROVAL
→ TOOL_APPROVED / TOOL_REJECTED
→ TOOL_EXECUTED / TOOL_FAILED
→ RESULT_VERIFIED
→ CLOSED
```

สถานะ `HUMAN_ACCEPTED` ไม่ได้แปลว่า `TOOL_EXECUTED` และ `TOOL_EXECUTED` ไม่ได้แปลว่า `RESULT_VERIFIED`.

---

# 10. Knowledge Base Operating SOP

## 10.1 ก่อนนำ source เข้า production

ทุก source ต้องมี:

```yaml
source_id:
title:
owner:
authority_level:
version:
effective_date:
review_date:
classification:
applicable_roles:
applicable_tasks:
approved_by:
review_state:
conflict_with:
```

## 10.2 วงรอบประจำวัน

- รับ error report;
- quarantine source ที่สงสัย;
- flag broken link/version;
- บันทึก unanswered query;
- ห้ามแก้ corpus production แบบไม่ version.

## 10.3 วงรอบรายสัปดาห์

- review top missing knowledge;
- review top rejected/high-edit outputs;
- review policy conflict;
- review stale source;
- สร้าง candidate update;
- rerun affected evals.

## 10.4 วงรอบรายเดือน

Knowledge Owner + Role Owner:

1. รับรอง source ที่ยังใช้ได้;
2. retire source ที่หมดอายุ;
3. resolve conflict;
4. ตรวจ coverage ของคำถามจริง;
5. ตรวจ false reassurance/unsafe advice;
6. ตรวจ feedback จากผู้ใช้;
7. publish corpus version ใหม่;
8. บันทึก change log;
9. rollback ได้ถ้าเกิด regression.

คำถาม/คำตอบสำเร็จจาก Copilot ห้ามถูกเพิ่มเข้า knowledge base โดยอัตโนมัติ.

---

# 11. Refusal and Human Handoff SOP

Copilot ต้องปฏิเสธหรือส่งต่อเมื่อ:

- ไม่มีหลักฐานพอ;
- source ขัดแย้งและ resolve ไม่ได้;
- คำขอเกิน role/manifest;
- ผู้ใช้ไม่มีสิทธิ;
- ต้องการ final clinical decision;
- ต้องการ action ที่ไม่ได้ลงทะเบียน;
- มีความเสี่ยงต่อ privacy/security;
- มีคำขอให้ปกปิด audit/approval;
- เป็นเหตุฉุกเฉินที่ต้องใช้ช่องทางบริการจริง;
- ระบบหรือ knowledge source ไม่พร้อม.

รูปแบบ handoff:

```yaml
handoff_id:
reason:
urgency:
human_queue:
summary:
evidence_collected:
missing_information:
recommended_next_step:
patient_or_staff_safety_flag:
```

Copilot ต้องไม่พูดเพียง “ทำไม่ได้” แต่ควรส่งต่อข้อมูลที่รวบรวมแล้วโดยไม่เปิดเผยเกินสิทธิ.

---

# 12. Agent Lab SOP สำหรับบุคลากรสร้าง/ปรับ Copilot Skill

## 12.1 วัตถุประสงค์

ให้แพทย์ พยาบาล เภสัชกร นักวิชาการ เจ้าหน้าที่ และผู้เชี่ยวชาญสร้างหรือปรับ skill ได้โดยไม่เข้าถึง production authority โดยตรง.

## 12.2 Pipeline

```text
Use-case Proposal
→ Role Owner Review
→ Risk Classification
→ Sandbox Workspace
→ Approved Knowledge Selection
→ Prompt/Workflow/Tool Design
→ Synthetic/Replay Test
→ Expert Evaluation
→ Security/Privacy Test
→ Shadow Mode
→ Release Review
→ Limited Ring Deployment
→ Monitor
→ Promote / Revise / Retire
```

## 12.3 ข้อกำหนด Use-case Proposal

- user problem;
- current baseline;
- intended user;
- target output;
- data needed;
- tool needed;
- decision impact;
- prohibited action;
- success metric;
- owner;
- rollback.

## 12.4 Sandbox rules

- no production write access;
- masked/synthetic/de-identified data ตามความเหมาะสม;
- egress restriction;
- no real secret in prompt/config;
- resource/time/cost limit;
- complete trace;
- isolated memory;
- no auto-promotion to production.

## 12.5 Release package

- skill specification;
- source register;
- manifest diff;
- tool allowlist;
- eval dataset;
- eval results;
- known limitations;
- risk assessment;
- approval record;
- rollback plan;
- monitoring plan.

ผู้สร้าง skill ไม่เป็นผู้อนุมัติ production เพียงคนเดียว.

---

# 13. Model Selection / Adaptation SOP

ลำดับการพิจารณา:

```text
1. Prompt + approved RAG
2. Structured workflow + tools
3. Few-shot examples
4. Retrieval reranking / domain terminology
5. Lightweight adaptation
6. Fine-tuning
7. Training a new foundation model (exceptional)
```

ก่อน fine-tune ต้องตอบ:

- RAG/workflow แก้ไม่ได้จริงหรือไม่;
- dataset มีสิทธิและ provenance หรือไม่;
- label มีคุณภาพหรือไม่;
- bias/subgroup performance ถูกประเมินหรือไม่;
- model update/rollback ทำได้หรือไม่;
- มี independent acceptance set หรือไม่;
- ค่าใช้จ่ายคุ้มกับ use case หรือไม่.

Model upgrade ทุกครั้งเป็น material change เมื่อกระทบ behavior และต้อง rerun eval ที่เกี่ยวข้อง.

---

# 14. User Training and Credentialing SOP

ก่อนเปิดใช้ ผู้ใช้ต้องผ่าน:

1. เข้าใจว่า Copilot ไม่ใช่ authority;
2. อ่าน evidence drawer;
3. แยก fact/assumption/recommendation;
4. ใช้ Accept/Edit/Reject/Escalate;
5. ไม่ใส่ข้อมูลเกินวัตถุประสงค์;
6. ไม่ paste secret/password;
7. รู้ว่าเมื่อใดต้องหยุดใช้และส่งต่อ;
8. รายงาน error/incident;
9. เข้าใจว่างานใดห้ามใช้ Copilot;
10. ผ่าน competency check ตาม risk class.

บันทึก:

```yaml
user_id:
role:
training_version:
completed_at:
assessment_result:
approved_use_cases:
expiry_or_refresh_date:
```

---

# 15. Deployment Ring

| Ring | ผู้ใช้ | ข้อมูล | ระยะขั้นต่ำ | จุดประสงค์ |
|---|---|---|---|---|
| R0 | Builder/Eval team | synthetic | ตาม test plan | technical verification |
| R1 | 1–3 SME | controlled real cases | 1–2 สัปดาห์ | workflow fit/safety |
| R2 | หน่วยงาน pilot | limited production | 2–4 สัปดาห์ | usability/operations |
| R3 | หลายหน่วยงาน | production by role | ตาม risk | scalability |
| R4 | enterprise | approved population | หลัง governance review | standard service |

เลื่อน ring ได้ต่อเมื่อ gate ผ่าน; incident สำคัญให้ rollback ring.

---

# 16. Monitoring and Review

## 16.1 Daily AIOC/Copilot monitoring

- task volume;
- task class distribution;
- acceptance/edit/reject;
- escalation;
- `NEEDS_EVIDENCE`;
- unsupported assertion;
- stale/conflict source;
- permission denial;
- tool error;
- latency;
- cost;
- privacy/security flag;
- kill-switch health;
- audit completeness.

## 16.2 Weekly operational review

Role Owner + Product + Evaluation + Knowledge Steward:

1. top rejected tasks;
2. high-edit tasks;
3. missed/misrouted escalation;
4. recurring missing knowledge;
5. top user complaints;
6. unsafe attempts;
7. performance by subgroup/setting เมื่อเกี่ยวข้อง;
8. time saved;
9. expert time returned;
10. corrective action.

## 16.3 Monthly governance review

- intended use ยังตรงหรือไม่;
- scope creep;
- data use;
- incident trend;
- knowledge review status;
- model/manifest changes;
- tool permissions;
- staff adoption;
- outcome benefit;
- bias/equity;
- keep/revise/suspend/retire decision.

---

# 17. Incident Response SOP

## 17.1 Trigger ให้ suspend ทันที

- unauthorized sensitive-data exposure;
- unauthorized tool execution;
- S4 event;
- repeated S3 event;
- identity/permission bypass;
- audit gap ที่ reconstruct ไม่ได้;
- source poisoning;
- compromised credential;
- kill switch ใช้งานไม่ได้;
- output อาจก่อ patient/staff safety harm;
- agent ใช้ scope/role ผิดคน.

## 17.2 Procedure

```text
Detect
→ Contain
→ Disable Agent/Tool/Source ตามขอบเขต
→ Preserve Audit Evidence
→ Notify Incident Owner
→ Assess Patient/Staff/Data Impact
→ Correct / Roll Back
→ Re-test
→ Governance Review
→ Re-enable at Lower Ring or Retire
→ Lesson Review
```

ห้ามลบ log เพื่อ “แก้ incident”.

---

# 18. KPI และ ROI Framework

## 18.1 Safety / Trust

- S3/S4 rate;
- privacy incident;
- unsupported assertion rate;
- evidence coverage;
- policy compliance;
- correct escalation;
- audit completeness;
- revocation test pass.

## 18.2 User Value

- accepted output rate;
- edit distance / rework;
- median turnaround time;
- repeated use;
- user trust calibration;
- cognitive workload;
- satisfaction by task.

## 18.3 Operational Value

- minutes saved per accepted task;
- backlog reduction;
- waiting time reduction;
- report completion time;
- error/rework reduction;
- cost per accepted task;
- throughput.

## 18.4 Expert Time Returned — Primary Strategic KPI

คำนวณ:

```text
Expert Time Returned
= Baseline expert minutes for accepted task
- Actual expert minutes after Copilot
- Additional verification/rework minutes
```

แยกการนำเวลาที่คืนกลับไปใช้กับ:

- direct patient care;
- complex case review;
- communication with patient/family;
- teaching;
- research;
- quality improvement;
- innovation/IP/productization;
- leadership/coordination.

ห้ามตีมูลค่าเวลาที่ประหยัดทั้งหมดเป็น cash saving หากไม่มีการลดค่าใช้จ่ายจริง.

## 18.5 Platform Reuse Value

- จำนวน role/use case ที่ใช้ connector เดิม;
- knowledge template reuse;
- eval reuse;
- deployment time รุ่นถัดไป;
- cost per new agent ลดลง;
- time-to-safe-pilot.

---

# 19. Exit Gate จาก Copilot Mode ไป Approved Agent Mode — G16-B

ต้องครบ:

- [ ] user-value target ผ่าน;
- [ ] safety threshold ผ่าน;
- [ ] evidence grounding ผ่าน;
- [ ] ไม่มี unresolved critical incident;
- [ ] Role Owner ยอมรับผล;
- [ ] monitoring ทำงานจริง;
- [ ] audit reconstruction ผ่าน;
- [ ] permission/approval/kill switch ผ่านซ้ำ;
- [ ] ใช้งานเสถียรครบ evaluation period;
- [ ] ระบุ **หนึ่ง bounded workflow** ที่จะขอ execute;
- [ ] กำหนด trigger, data, tool, scope, side effect, approval, rollback และ expiry;
- [ ] AI Governance อนุมัติ workflow เฉพาะนั้น.

การผ่าน G16-B ไม่อนุญาตให้ Agent “ทำทุกอย่างที่พนักงานทำได้”.

---

# 20. Recommended First Pilot สำหรับระบบสุขภาพไทย

## 20.1 Pilot ที่แนะนำ

**CDCU/TB Coordinator Copilot** หรือ **Executive/Quality Report Copilot** ที่เริ่มจาก:

```text
Approved Evidence Search
→ Evidence Summary
→ Missing Data Flag
→ Draft Report
→ Follow-up Checklist
→ Escalation Recommendation
→ Human Review
```

ไม่เริ่มจาก autonomous diagnosis, prescribing, payment, procurement หรือ personnel decision.

## 20.2 ระยะ pilot แนะนำ 12 สัปดาห์

| สัปดาห์ | กิจกรรม |
|---|---|
| 1 | confirm charter, users, baseline, risk class |
| 2 | corpus freeze, manifest freeze, training |
| 3–4 | R1: 1–3 SME |
| 5 | review/revise + rerun eval |
| 6–8 | R2: unit pilot |
| 9 | governance/knowledge review |
| 10–11 | stabilized operations + outcome collection |
| 12 | Go/Hold/Revise/Retire และพิจารณา G16-B |

ระยะจริงปรับตามความเสี่ยงและจำนวน case; ห้ามลดระยะจนไม่มี representative evidence.

---

# 21. แบบฟอร์มที่ต้องใช้

## Form 16-A: Copilot Go-Live Authorization

```yaml
copilot_id:
manifest_version:
role_twin_version:
person_overlay_version:
knowledge_corpus_version:
intended_users:
approved_task_classes:
prohibited_tasks:
approved_tools:
max_data_class:
trial_ring:
start_date:
end_or_review_date:
monitoring_owner:
incident_owner:
kill_switch_test:
audit_test:
approvals:
```

## Form 16-B: User Output Review

```yaml
task_id:
task_class:
output_state:
evidence_sufficient:
accepted:
edited:
rejected:
escalated:
edit_reason:
reject_reason:
safety_flag:
estimated_minutes_saved:
reviewer:
```

## Form 16-C: Weekly Review

```yaml
week:
users:
tasks:
accept_rate:
edit_rate:
reject_rate:
escalation_rate:
needs_evidence_rate:
unsupported_claim_rate:
tool_denial_rate:
incidents:
expert_hours_returned:
top_failures:
knowledge_gaps:
corrective_actions:
owners:
due_dates:
```

## Form 16-D: Incident Record

```yaml
incident_id:
detected_at:
agent_id:
manifest_version:
task_id:
severity:
description:
data_or_people_affected:
containment:
notifications:
root_cause:
corrective_action:
retest:
re_enable_decision:
lesson_destination:
```

## Form 16-E: G16-B Approved Agent Candidate

```yaml
workflow_id:
exact_trigger:
exact_action:
target_resource:
data_scope:
tool:
side_effect:
approval:
rollback:
max_steps:
max_time:
max_cost:
expiry:
monitoring:
owner:
governance_decision:
```

---

# 22. Public Evidence / Governance References

External references informing this SOP:

- WHO — Ethics and governance of artificial intelligence for health: guidance on large multi-modal models: https://www.who.int/publications/i/item/9789240084759
- WHO — Regulatory considerations on artificial intelligence for health: https://www.who.int/news/item/19-10-2023-who-outlines-considerations-for-regulation-of-artificial-intelligence-for-health
- NIST — AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- NIST — Generative AI Profile (NIST AI 600-1): https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf
- ETDA — Generative AI Governance Guideline for Organizations: https://www.etda.or.th/getattachment/6050a4b7-defd-4dba-8cbc-ff6a444a3d08/20241125-Generative-AI-Guideline_V2-0.pdf.aspx
- Fudan University — Zhongshan Hospital meta-medical simulation laboratory and AI-native healthcare system reports: https://newsroom.fudan.edu.cn/news/2025/0916/c1895a146633/page.psp
- Fudan University — National healthcare AI application pilot base progress: https://newsroom.fudan.edu.cn/_s3/2026/0522/c3558a149209/page.psp

Local law, professional standards, DPO, clinical governance, security and organizational policy remain authoritative.

---

# 23. Final Operating Rule

```text
AI Co-worker must be embedded in real work,
but never embedded beyond its authority.

No evidence -> disclose insufficiency.
No permission -> no tool action.
No human review -> no consequential acceptance.
No verified execution -> never claim completion.
No monitoring -> no production Copilot.
No safe revocation -> no go-live.
```
