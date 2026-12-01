# Case Study Field Note — Zhongshan Hospital, Fudan University: AI Co-worker / AI-native Hospital

Document ID: HOSPRIME-CASE-ZHONGSHAN-001  
Version: 1.0  
Status: Field Learning + Partial Public Corroboration  
Language: Thai  
Purpose: บันทึกบทเรียนเพื่อออกแบบ HosPrime; ไม่ใช่เอกสารรับรองตัวเลขอย่างเป็นทางการของโรงพยาบาล

---

## 1. Source Classification

### 1.1 Primary input for this note

บันทึกการดูงาน/แลกเปลี่ยนที่ผู้ใช้ส่งให้ จากการประชุมกับคณะผู้บริหาร Zhongshan Hospital, Fudan University โดยคณะผู้แทนและแพทย์จากประเทศไทยในนาม LogHealth มหาวิทยาลัยมหิดล.

### 1.2 Public corroboration located

แหล่งสาธารณะของ Fudan University และหน่วยงานที่เกี่ยวข้องสนับสนุนทิศทางสำคัญดังนี้:

- Zhongshan กำลังพัฒนาระบบธุรกิจยุคใหม่แบบ AI-native;
- มี national pilot base / simulation-validation environment สำหรับ AI ทางการแพทย์;
- มี vertical medical models และ intelligent-agent applications;
- มีงานด้าน medical-record assistant, intelligent customer service, imaging/quality-control/surgery agents;
- มี CardioMind ซึ่งเป็นโมเดล/AI doctor เฉพาะโรคหัวใจ;
- มี MedBench4.0 และโครงสร้างสำหรับทดสอบ/ประเมิน AI ทางการแพทย์;
- มีแนวคิดใช้ AI เพื่อสนับสนุน ไม่ใช่แทนคณะกรรมการจริยธรรม.

### 1.3 Claims requiring source confirmation before external publication

ข้อมูลต่อไปนี้มาจาก field note และยังไม่ควรถูกใช้เป็นข้อเท็จจริงภายนอกหรือ KPI benchmark โดยไม่มีสไลด์ รายงานประจำปี เอกสารประชุม หรือแหล่งทางการยืนยัน:

- แพทย์ประมาณ 2,000 คน และพยาบาลน้อยกว่า 3,000 คน;
- OPD 6.2 ล้าน, IPD 280,000 และผ่าตัด 210,000 ต่อปีในปีที่กล่าวถึง;
- knowledge items 50,000–100,000 และทบทวนทุกเดือน;
- ความสามารถรองรับสำเนียงท้องถิ่นตามขอบเขตที่ระบุ;
- งบวิจัยมากกว่า 100 ล้านดอลลาร์สหรัฐต่อปี;
- ชื่อ/ขอบเขตแพลตฟอร์ม ET และ Galaxy ตามที่เล่า;
- นโยบายห้ามใช้ AI เขียน paper โดยตรง;
- ICD coding ลดแรงงาน 50%;
- CT screening 73 โรค และลดภาระรายงานอย่างน้อย 70%;
- social/medical return 20–30 เท่า;
- data-platform development 4 ปี และการนำไปใช้ซ้ำ 6 เดือน.

การเก็บรายการนี้ไว้ไม่ใช่การปฏิเสธข้อมูล แต่เป็นการรักษา provenance และระดับความเชื่อมั่น.

---

## 2. Field Learning Summary

### 2.1 Scale pressure drives AI-native transformation

กรณีศึกษาสื่อว่าองค์กรมีปริมาณผู้ป่วยและงานสูงมากเมื่อเทียบกับกำลังคน จึงไม่สามารถแก้ปัญหาด้วย dashboard หรือการเพิ่มระบบไอทีแบบแยกส่วนเท่านั้น แต่ต้องเปลี่ยนวิธีทำงานให้ AI เข้าร่วมใน workflow.

### 2.2 From IT system to AI Co-worker

AI ถูกมองเป็นเพื่อนร่วมงานที่ช่วย:

- ร่างเวชระเบียน;
- เตรียมข้อเสนอการรักษาเพื่อให้แพทย์พิจารณา;
- ควบคุมคุณภาพ;
- ค้นองค์ความรู้และสัญญาณใหม่;
- ลดงานซ้ำ;
- จัดเตรียมข้อมูลให้บุคลากรตัดสินใจ.

บทเรียนสำคัญคือ Agent ต้องผูกกับ role, evidence, policy, approval และ outcome ไม่ใช่เพียงมีหน้าต่างสนทนา.

### 2.3 Agent Lab

แนวคิด Agent Lab เปิดโอกาสให้ผู้เชี่ยวชาญสร้าง/ปรับ agent skill จากความรู้จริงของตนเอง.

สำหรับ HosPrime ต้องเพิ่ม governance boundary:

```text
Clinical/Operational Idea
→ Sandbox
→ Approved Knowledge
→ Eval Dataset
→ Expert Review
→ Security/Privacy Review
→ Shadow Mode
→ Limited Ring
→ Production Review
```

แพทย์หรือเจ้าของ use case ไม่ควร deploy production ด้วยตนเองโดยไม่มี independent review.

### 2.4 Use existing/open models and adapt at the system level

บทเรียนเสนอว่าไม่จำเป็นต้องสร้าง foundation model ใหม่เสมอไป. การประยุกต์ใช้ควรเริ่มจาก:

```text
Model selection
+ Governed RAG
+ Role/Task Context
+ Tools
+ Policy
+ Evaluation
+ Human Oversight
```

Fine-tuning ใช้เมื่อมีเหตุผลที่ตรวจสอบได้และมี dataset ที่มีสิทธิ/คุณภาพเพียงพอ.

### 2.5 Bedside robots and patient-facing interaction

Patient-facing AI/robot ต้องออกแบบเพื่อ accessibility เช่น voice-first, elderly-friendly interaction และช่องทางให้ญาติช่วยเหลือ.

อย่างไรก็ตาม patient-facing assistant ต้องมี:

- verified knowledge;
- privacy filtering;
- emergency handoff;
- refusal boundary;
- human support queue;
- clear AI disclosure;
- language/dialect validation in target population.

### 2.6 Virtual patients

Virtual patients สามารถใช้เป็น:

- training environment;
- assessment environment;
- evaluation dataset;
- rare-case simulation;
- communication-skill practice;
- regression test for agent changes.

Virtual patient score ต้องไม่ถูกถือเป็น competency certification เพียงตัวเดียวโดยไม่มีผู้ประเมิน/เกณฑ์ที่เหมาะสม.

### 2.7 AI for research and ethics review

AI มีประโยชน์ในการ:

- ตรวจความครบถ้วน;
- ค้นเอกสาร;
- จัดโครงสร้างข้อเสนอ;
- flag ethics/privacy risk;
- match policy/rule;
- สรุปเพื่อให้ reviewer ตรวจ.

แต่การตัดสินใจด้านจริยธรรมและความรับผิดชอบทางวิชาการต้องอยู่กับมนุษย์. ขอบเขตการใช้ AI เขียน manuscript ต้องกำหนดโดยนโยบายสถาบันและมาตรฐานวารสาร ไม่ควรสรุปจากกรณีเดียวเป็นกฎสากล.

### 2.8 ROI beyond headcount reduction

คุณค่าที่สำคัญกว่า “ลดคน” คือการคืนเวลาของผู้เชี่ยวชาญให้กับ:

- complex case;
- patient/family communication;
- teaching;
- research;
- quality improvement;
- innovation;
- IP/productization;
- leadership.

HosPrime จึงใช้ `Expert Time Returned` เป็น KPI เชิงกลยุทธ์ แต่แยกออกจาก cash saving อย่างชัดเจน.

---

## 3. Transferable Design Principles for HosPrime

1. AI Co-worker is a workflow actor, not a standalone chatbot.
2. Every agent is bound to a Role Twin and Agent Manifest.
3. Every answer is evidence-aware.
4. Every consequential action is approval-aware.
5. Every agent must refuse and hand off safely.
6. Knowledge has owner/version/review lifecycle.
7. Agent Lab uses sandbox and independent release gates.
8. Evaluation includes technical, clinical/operational, privacy, security and human-factor dimensions.
9. Patient-facing AI requires accessibility and population validation.
10. Virtual patients are part of training/evaluation infrastructure.
11. Platform components should be reusable across roles and hospitals.
12. ROI includes expert time returned and outcome value, not only cost cutting.

---

## 4. What HosPrime Should Not Copy Blindly

- Do not copy a model or KPI without local validation.
- Do not assume Chinese workflow, law, language or patient behavior transfers directly to Thailand.
- Do not assume large knowledge-base size equals quality.
- Do not use fine-tuning as the first answer.
- Do not automate high-impact clinical decisions because another hospital demonstrated a prototype.
- Do not equate AI recommendation with clinical order.
- Do not claim labor reduction without measuring verification/rework burden.
- Do not use unverified ROI multiples in proposals.
- Do not deploy patient-facing voice AI without Thai language, dialect, accessibility and emergency testing.

---

## 5. Immediate Actions for HosPrime

1. Adopt `09_COPILOT_MODE_AI_COWORKER_PRODUCTION_SOP_TH.md`.
2. Select one bounded coordinator/analyst pilot.
3. Build an Agent Lab sandbox with no production write access.
4. Establish Knowledge Owner and monthly review cycle.
5. Create refusal/handoff test suite.
6. Create virtual/replay case set.
7. Measure Expert Time Returned.
8. Record every field-note claim with confidence/provenance.
9. Request original slides, meeting notes or annual-report evidence for benchmark figures.
10. Build reusable pilot package for replication across hospitals.

---

## 6. Public References

- Fudan University, Zhongshan Hospital meta-medical simulation laboratory and AI-native systems: https://newsroom.fudan.edu.cn/news/2025/0916/c1895a146633/page.psp
- Fudan University, National healthcare AI application pilot base progress and MedBench4.0: https://newsroom.fudan.edu.cn/_s3/2026/0522/c3558a149209/page.psp
- Fudan University, CardioMind cardiovascular AI doctor: https://news.fudan.edu.cn/2025/0313/c3231a144486/page.htm
- Fudan University, Mirror 2.0 ethics review agent: https://cgaig.fudan.edu.cn/01/06/c54659a786694/page.htm
- Shanghai Government, Zhongshan digital transformation and hospital robotics: https://english.shanghai.gov.cn/en-Latest-WhatsNew/20240828/e717e5e421954c1a9723a4b619450e09.html
- WHO, regulatory considerations for AI for health: https://www.who.int/news/item/19-10-2023-who-outlines-considerations-for-regulation-of-artificial-intelligence-for-health

---

## 7. Confidence Labels

```text
FIELD_NOTE          = reported in user-provided visit note
PUBLIC_CORROBORATED = supported by public institutional source
PARTIAL              = direction supported, exact number/detail unconfirmed
UNVERIFIED           = retain as lead; do not publish as fact
LOCAL_PROPOSAL       = HosPrime design inference/recommendation
```

All future citations to this case study should carry one of these labels.
