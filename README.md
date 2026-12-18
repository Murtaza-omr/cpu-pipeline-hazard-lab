# مختبر خط أنابيب المعالج ومخاطر البيانات | CPU Pipeline Hazard Lab

**المبرمج مرتضى · Programmer Mortada** — هندسة كمبيوتر | Computer Engineering

▶ **المعاينة الحية | Live preview:** https://murtaza-omr.github.io/cpu-pipeline-hazard-lab/

## الوصف (عربي)
محاكاة حقيقية دورةً بدورة لخط أنابيب معالج RISC كلاسيكي من خمس مراحل (IF/ID/EX/MEM/WB)، بقواعد كتب معمارية الحاسوب: مخاطر RAW، التمرير Forwarding، توقّف Load-Use الإلزامي، حسم الفروع في EX مع ثلاثة متوقّعات (غير مأخوذ دائماً / مأخوذ دائماً / عدّاد 2-bit)، وmul/div متعددة الدورات في EX. لوحة تحكم حية بارزة: إجمالي الدورات، CPI، IPC، كفاءة الخط، دورات التوقّف والإلغاء، مخاطر RAW، أخطاء التوقّع، زمن التنفيذ وMIPS عند تردد ساعتك، تفكيك دورات ملوّن، ومقارنة فورية مع أساس «بلا تمرير + توقّع غير مأخوذ دائماً». مخطط خط أنابيب دورة بدورة قابل للتشغيل خطوة بخطوة، تحليل مخاطر لكل تعليمة، سجل أحداث، 5 أمثلة جاهزة، حفظ سيناريوهات، تصدير JSON/CSV، ومساعد صابونة AI داخل المشروع. مختبرات كهذه قياسية في جامعات أمريكا وأوروبا ونادرة جداً بالعربية التفاعلية.

حدود صادقة: التعليمات المدخلة هي مسار التنفيذ الفعلي (trace)؛ لا كاش تعليمات/بيانات ولا تنفيذ خارج الترتيب — نموذج الخط الكلاسيكي التعليمي بدقة.

## طريقة الاستخدام (عربي)
1. اختر مثالاً جاهزاً (حلقة جمع مصفوفة، سلسلة تمرير، Load-Use، حلقة 2-bit، ضرب وقسمة) أو اكتب تعليماتك: سطر لكل تعليمة مثل `add r1, r2, r3` و`lw r1, 0(r2)` و`beq r1, r2, taken`.
2. بدّل التمرير Forwarding ومتوقّع الفروع وتردد الساعة وزمن mul/div — تتحدث لوحة التحكم والمخطط لحظياً.
3. شغّل الدورات بزر التشغيل أو تقدّم دورة دورة لرؤية التوقفات والإلغاءات.
4. راجع جدول المخاطر وسجل الأحداث، ثم صدّر JSON/CSV أو احفظ سيناريو للمقارنة.

## Description (English)
A real cycle-by-cycle simulator of the classic 5-stage RISC pipeline (IF/ID/EX/MEM/WB) using textbook computer-architecture rules: RAW hazards, forwarding, the mandatory load-use stall, branches resolving in EX with three predictors (always not-taken / always taken / 2-bit saturating counter), and multi-cycle mul/div in EX. A prominent live dashboard shows total cycles, CPI, IPC, pipeline efficiency, stall and flush cycles, RAW hazards, mispredicts, execution time and MIPS at your clock rate, a colour cycle breakdown, and an instant comparison against a no-forwarding + always-not-taken baseline. Includes a step-through pipeline diagram, per-instruction hazard analysis, event log, 5 presets, saved scenarios, JSON/CSV export, and the in-project Sabouna AI assistant. Labs like this are standard in US and European universities and very rare as interactive Arabic tools.

Honest limits: your instructions are the actual executed trace; no instruction/data cache and no out-of-order execution — the classic educational pipeline modelled exactly.

## How to use (English)
1. Pick a preset (array-sum loop, forwarding chain, load-use, 2-bit loop, multiply & divide) or write your own instructions, one per line, e.g. `add r1, r2, r3`, `lw r1, 0(r2)`, `beq r1, r2, taken`.
2. Toggle forwarding, branch predictor, clock rate and mul/div latency — the dashboard and diagram update live.
3. Play the cycles or step one by one to see stalls and flushes.
4. Review the hazard table and event log, then export JSON/CSV or save a scenario to compare.

## التواصل | Contact
- 📸 Instagram: [@hd34](https://instagram.com/hd34)
- 📞 [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المبرمج مرتضى · Programmer Mortada**
