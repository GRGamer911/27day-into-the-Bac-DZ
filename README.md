<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>برنامج باكالوريا 2026 — علوم تجريبية</title>
<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700;900&family=Cairo:wght@300;400;600;700;900&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #060b14;
  --surface: #0d1520;
  --card: #111d2e;
  --card-hover: #152337;
  --border: #1c2e45;
  --border-bright: #2a4060;
  --gold: #f0a500;
  --gold-dim: rgba(240,165,0,0.12);
  --text: #dce8f5;
  --muted: #5a7a9a;
  --dim: #2a4060;

  /* Subject colors */
  --math: #3b82f6;
  --phys: #ef4444;
  --sci:  #10b981;
  --hist: #f59e0b;
  --geo:  #84cc16;
  --isl:  #8b5cf6;
  --phil: #ec4899;
  --fr:   #06b6d4;
  --en:   #f97316;
  --ar:   #a78bfa;
  --amz:  #14b8a6;

  /* Session colors */
  --s1: #6d28d9;
  --s2: #0369a1;
  --s3: #065f46;
}

* { margin:0; padding:0; box-sizing:border-box; }

body {
  background: var(--bg);
  color: var(--text);
  font-family: 'Cairo', sans-serif;
  min-height: 100vh;
  padding-bottom: 40px;
}

/* ── HEADER ── */
.header {
  background: linear-gradient(180deg, #0d1a2e 0%, var(--bg) 100%);
  border-bottom: 1px solid var(--border);
  padding: 28px 16px 20px;
  text-align: center;
  position: relative;
  overflow: hidden;
}
.header::before {
  content:'';
  position:absolute; top:-80px; left:50%; transform:translateX(-50%);
  width:500px; height:300px;
  background: radial-gradient(ellipse, rgba(240,165,0,0.08), transparent 65%);
  pointer-events:none;
}
.header-badge {
  display:inline-block;
  background: var(--gold-dim);
  border: 1px solid rgba(240,165,0,0.3);
  color: var(--gold);
  font-size:10px; font-weight:700;
  letter-spacing:2px;
  padding:3px 12px;
  border-radius:20px;
  margin-bottom:10px;
}
.header h1 {
  font-family:'Tajawal',sans-serif;
  font-size: clamp(20px,5vw,34px);
  font-weight:900;
  color: #fff;
  line-height:1.2;
  margin-bottom:4px;
}
.header h1 span { color: var(--gold); }
.header p { color:var(--muted); font-size:12px; }

/* ── STATS ── */
.stats {
  display:flex; justify-content:center; flex-wrap:wrap;
  gap:8px; padding:16px;
}
.stat {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius:10px;
  padding:10px 18px;
  text-align:center;
  min-width:70px;
}
.stat-n {
  font-family:'Tajawal',sans-serif;
  font-size:24px; font-weight:900;
  color: var(--gold); line-height:1;
}
.stat-l { font-size:10px; color:var(--muted); margin-top:3px; }

/* ── LEGEND ── */
.legend {
  display:flex; flex-wrap:wrap; gap:6px;
  justify-content:center; padding:0 16px 16px;
}
.leg {
  display:flex; align-items:center; gap:5px;
  background:var(--card); border:1px solid var(--border);
  border-radius:20px; padding:3px 10px;
  font-size:10px; color:var(--muted);
}
.leg-dot { width:7px;height:7px;border-radius:50%;flex-shrink:0; }

/* ── WEEK LABEL ── */
.week-label {
  margin: 20px 16px 8px;
  display:flex; align-items:center; gap:10px;
}
.week-label span {
  font-family:'Tajawal',sans-serif;
  font-size:11px; font-weight:800;
  color: var(--gold); letter-spacing:2px;
  white-space:nowrap;
}
.week-label::after {
  content:''; flex:1; height:1px;
  background: linear-gradient(90deg, var(--border), transparent);
}

/* ── DAY CARD ── */
.day {
  margin: 0 10px 6px;
  background: var(--card);
  border: 1px solid var(--border);
  border-radius:12px;
  overflow:hidden;
  transition: border-color .2s, background .2s;
}
.day:hover { border-color: var(--border-bright); background: var(--card-hover); }
.day.open { border-color: var(--gold); }

.day-head {
  display:flex; align-items:center;
  padding:11px 13px; cursor:pointer;
  user-select:none; gap:10px;
}
.day-num {
  font-family:'Tajawal',sans-serif;
  font-size:10px; font-weight:800;
  color: var(--gold);
  background: var(--gold-dim);
  border: 1px solid rgba(240,165,0,0.2);
  border-radius:6px;
  padding:3px 7px;
  min-width:52px; text-align:center;
  flex-shrink:0;
}
.badges { display:flex;flex-wrap:wrap;gap:3px;flex:1; }
.badge {
  font-size:9px; font-weight:700;
  padding:2px 7px; border-radius:10px;
  color:#fff; white-space:nowrap;
}
.phys-badge {
  position:relative;
  box-shadow: 0 0 0 1.5px #ef4444, 0 0 8px rgba(239,68,68,0.4);
}
.chevron { color:var(--muted); font-size:11px; transition:transform .25s; flex-shrink:0; }
.day.open .chevron { transform:rotate(180deg); }

/* ── DAY BODY ── */
.day-body {
  display:none;
  padding:0 13px 13px;
  border-top:1px solid var(--border);
}
.day.open .day-body { display:block; }

.session {
  display:flex; gap:9px; margin-top:10px; align-items:flex-start;
}
.ses-time {
  font-size:9px; font-weight:800;
  color:#fff;
  padding:4px 8px;
  border-radius:7px;
  white-space:nowrap;
  min-width:88px; text-align:center;
  flex-shrink:0; line-height:1.4;
}
.ses-info { flex:1; }
.ses-subj {
  display:flex;align-items:center;gap:6px;margin-bottom:3px;
}
.ses-subj-name {
  font-size:11px;font-weight:700;color:var(--text);
}
.ses-content {
  font-size:10px; color:var(--muted); line-height:1.6;
}
.ses-content ul { padding-right:14px; }
.ses-content li { margin-bottom:1px; }

.phys-alert {
  background: rgba(239,68,68,0.07);
  border: 1px solid rgba(239,68,68,0.25);
  border-radius:8px;
  padding:7px 10px;
  margin-top:9px;
  font-size:10px; color:#f87171;
  display:flex; gap:6px; align-items:flex-start;
  line-height:1.5;
}

/* ── TIPS ── */
.tips {
  margin:20px 10px 0;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius:14px;
  padding:16px;
}
.tips-title {
  font-family:'Tajawal',sans-serif;
  font-weight:800; color:var(--gold);
  font-size:13px; margin-bottom:12px;
}
.tip {
  display:flex;gap:8px;margin-bottom:9px;
  font-size:10px;color:var(--muted);line-height:1.7;
}
.tip-i {flex-shrink:0;font-size:13px;margin-top:0px;}

/* ── SUBJECT GUIDE ── */
.guide {
  margin:16px 10px 0;
  background: var(--surface);
  border:1px solid var(--border);
  border-radius:14px;
  padding:16px;
}
.guide-title {
  font-family:'Tajawal',sans-serif;
  font-weight:800;color:var(--gold);
  font-size:13px;margin-bottom:12px;
}
.guide-grid {
  display:grid;
  grid-template-columns: 1fr 1fr;
  gap:8px;
}
.guide-item {
  background:var(--card);
  border:1px solid var(--border);
  border-radius:9px;
  padding:9px 10px;
}
.guide-subj {
  font-size:11px;font-weight:700;
  margin-bottom:4px;
}
.guide-units {
  font-size:9px;color:var(--muted);line-height:1.7;
}
</style>
</head>
<body>

<!-- HEADER -->
<div class="header">
  <div class="header-badge">🇩🇿 الجزائر · 2026</div>
  <h1>برنامج <span>باكالوريا</span><br>علوم تجريبية</h1>
  <p>27 يوماً · 11 مادة · المنهاج الرسمي الكامل</p>
</div>

<!-- STATS -->
<div class="stats">
  <div class="stat"><div class="stat-n">27</div><div class="stat-l">يوم</div></div>
  <div class="stat"><div class="stat-n">81</div><div class="stat-l">جلسة</div></div>
  <div class="stat"><div class="stat-n">11</div><div class="stat-l">مادة</div></div>
  <div class="stat"><div class="stat-n">3×</div><div class="stat-l">فيزياء</div></div>
  <div class="stat"><div class="stat-n">6</div><div class="stat-l">وحدات فيزياء</div></div>
</div>

<!-- LEGEND -->
<div class="legend">
  <div class="leg"><div class="leg-dot" style="background:#6d28d9"></div>09:00→13:00 حفظ</div>
  <div class="leg"><div class="leg-dot" style="background:#0369a1"></div>13:30→18:00 فهم</div>
  <div class="leg"><div class="leg-dot" style="background:#065f46"></div>18:30→23:00 تطبيق</div>
</div>

<!-- SUBJECT GUIDE -->
<div class="guide">
  <div class="guide-title">📋 وحدات المنهاج الرسمي</div>
  <div class="guide-grid" id="guide-grid"></div>
</div>

<!-- SCHEDULE -->
<div id="schedule"></div>

<!-- TIPS -->
<div class="tips">
  <div class="tips-title">⚡ استراتيجية النجاح</div>
  <div class="tip"><span class="tip-i">🌅</span><span><b style="color:var(--text)">الصباح للحفظ فقط:</b> التاريخ، الجغرافيا، الإسلامية، الفلسفة، اللغات — دماغك يحفظ أفضل من 9 إلى 13</span></div>
  <div class="tip"><span class="tip-i">🧮</span><span><b style="color:var(--text)">الظهر والمساء للمواد التحليلية:</b> الرياضيات، الفيزياء والكيمياء، العلوم الطبيعية — تحتاج تركيزاً عميقاً</span></div>
  <div class="tip"><span class="tip-i">🔁</span><span><b style="color:var(--text)">الفيزياء 3 جولات:</b> جولة 1 = فهم المفاهيم | جولة 2 = حل التمارين | جولة 3 = مواضيع بكالوريا قديمة كاملة</span></div>
  <div class="tip"><span class="tip-i">📝</span><span><b style="color:var(--text)">ملخص بيدك:</b> بعد كل جلسة، اكتب ملخصاً من صفحة واحدة — الكتابة تُثبّت 70% أكثر من القراءة</span></div>
  <div class="tip"><span class="tip-i">😴</span><span><b style="color:var(--text)">النوم من 23:00 إلى 06:00:</b> النوم يُثبّت الحفظ في الذاكرة طويلة المدى — لا تتنازل عنه</span></div>
  <div class="tip"><span class="tip-i">🎯</span><span><b style="color:var(--text)">الأسبوع الرابع:</b> لا دروس جديدة — فقط مراجعة نقاط الضعف ومواضيع البكالوريا القديمة</span></div>
  <div class="tip"><span class="tip-i">⚖️</span><span><b style="color:var(--text)">معاملات الباك:</b> الفيزياء ×6، الرياضيات ×5، العلوم ×5 — أعط الأولوية لهذه المواد الثلاث دائماً</span></div>
</div>

<script>
/* ═══════════════════════════════════════════════
   DATA — Official Algerian curriculum 3AS SE 2026
   ═══════════════════════════════════════════════ */

const COLORS = {
  'رياضيات':   '#3b82f6',
  'فيزياء':    '#ef4444',
  'علوم ط':    '#10b981',
  'تاريخ':     '#f59e0b',
  'جغرافيا':  '#84cc16',
  'إسلامية':  '#8b5cf6',
  'فلسفة':    '#ec4899',
  'فرنسية':   '#06b6d4',
  'إنجليزية': '#f97316',
  'عربية':    '#a78bfa',
  'أمازيغية': '#14b8a6',
};

/* Official curriculum units per subject */
const CURRICULUM = {
  'رياضيات': {
    color:'#3b82f6',
    units:[
      'الدوال العددية (الاشتقاق، الدراسة الكاملة)',
      'الحساب التفاضلي والتكاملي',
      'الأعداد المركبة',
      'الاحتمالات والإحصاء',
      'التسلسلات العددية (الحسابية والهندسية)',
      'المتتاليات — الاستمرارية والنهايات',
      'الهندسة في الفضاء (معادلات المستوى)',
      'الأعداد العقدية في الهندسة',
    ]
  },
  'فيزياء': {
    color:'#ef4444',
    units:[
      'الوحدة 1: المتابعة الزمنية لتحول كيميائي (سرعة التفاعل، العوامل الحركية)',
      'الوحدة 2: التحولات النووية (الانشطار، التفاعلات، الأشعة، التأريخ)',
      'الوحدة 3: تطور جملة ميكانيكية (قوانين نيوتن، الطاقة، حركة القذائف)',
      'الوحدة 4: دراسة ظواهر كهربائية (RLC، الاهتزازات، التذبذب)',
      'الوحدة 5: تطور جملة كيميائية نحو التوازن (Kéq، الأحماض والأسس، pH)',
      'الوحدة 6: ظواهر الانتشار الضوئي (الانكسار، الأقاليم، الألياف الضوئية)',
    ]
  },
  'علوم ط': {
    color:'#10b981',
    units:[
      'المجال 1: آليات الوراثة — التعبير الجيني (DNA→RNA→بروتين)',
      'المجال 1: الوراثة والبيئة، الطفرات، الهندسة الوراثية',
      'المجال 2: التخصص الوظيفي للبروتينات — الجهاز العصبي والمناعي',
      'المجال 2: آليات الاتصال العصبي والمناعة المكتسبة',
      'المجال 3: الانقسام الخلوي والتوالد — التكاثر الجنسي',
      'المجال 3: الديناميكية البيولوجية — النظم البيئية والتطور',
    ]
  },
  'تاريخ': {
    color:'#f59e0b',
    units:[
      'المحور 1: العالم بعد الحرب العالمية الثانية (نظام القطبين)',
      'المحور 2: حرب التحرير الجزائرية (1954-1962)',
      'المحور 3: العالم في ظل الهيمنة الأمريكية بعد 1989',
      'المحور 4: العالم العربي والإسلامي في القرن 20',
    ]
  },
  'جغرافيا': {
    color:'#84cc16',
    units:[
      'المحور 1: العولمة وتحولاتها الاقتصادية والجيوسياسية',
      'المحور 2: الشراكات والتكتلات الاقتصادية الإقليمية',
      'المحور 3: الجزائر في إطار التنمية المستدامة',
      'المحور 4: قضايا بيئية والموارد الطبيعية في العالم',
    ]
  },
  'إسلامية': {
    color:'#8b5cf6',
    units:[
      'القرآن الكريم — التجويد والحفظ',
      'التوحيد — العقيدة الإسلامية',
      'الفقه — أحكام العبادات والمعاملات',
      'السيرة النبوية والحضارة الإسلامية',
      'الأخلاق والقيم الإسلامية',
    ]
  },
  'فلسفة': {
    color:'#ec4899',
    units:[
      'الإشكالية الأولى: المعرفة الإنسانية (العقل، التجربة، اليقين)',
      'الإشكالية الثانية: الإنسان والقيم (الأخلاق، الجمال، القانون)',
      'الإشكالية الثالثة: الفلسفة والعلم (منهجية، الفلسفة الغربية والعربية)',
      'منهجية المقالة الفلسفية',
    ]
  },
  'فرنسية': {
    color:'#06b6d4',
    units:[
      'التعبير الكتابي — تقنيات الكتابة (الحجاج، السرد، الوصف)',
      'فهم المكتوب — تحليل النصوص',
      'القواعد (النحو، الإملاء، الصرف)',
      'الأدب — النصوص الأدبية المقررة',
    ]
  },
  'إنجليزية': {
    color:'#f97316',
    units:[
      'Reading Comprehension — Text analysis',
      'Writing Skills (Essay, Letter, Report)',
      'Grammar & Language Functions',
      'Vocabulary & Thematic Topics (Science, Society, Environment)',
    ]
  },
  'عربية': {
    color:'#a78bfa',
    units:[
      'الأدب والنصوص — قراءة وتحليل النصوص الأدبية',
      'النقد الأدبي — الشعر والنثر',
      'القواعد النحوية والصرفية',
      'التعبير والإنشاء — المقال الأدبي والنقدي',
    ]
  },
  'أمازيغية': {
    color:'#14b8a6',
    units:[
      'القراءة والتعبير الكتابي',
      'النحو والمفردات',
      'الأدب والتراث الأمازيغي',
    ]
  },
};

/* ═══════════════════════════════════
   27-DAY SCHEDULE — 3 sessions/day
   Morning = memorization subjects
   Noon & Evening = analytical subjects
   Physics appears 3× (weeks 1,2,3 — covering all 6 units)
   ═══════════════════════════════════ */

const DAYS = [
// ─────── WEEK 1: DÉCOUVERTE ───────
{
  d:1, w:1,
  sessions:[
    { subj:'تاريخ', time:'09:00→13:00', type:'s1',
      content:['المحور 1: العالم بعد الحرب العالمية الثانية','نظام القطبين — الأيديولوجيتان','الحرب الباردة ومحطاتها الكبرى','اصنع خريطة مفاهيمية'] },
    { subj:'رياضيات', time:'13:30→18:00', type:'s2',
      content:['الدوال: الاشتقاق واستعمالاته','قواعد الاشتقاق كاملة','دراسة دالة: اتجاه التغيّر، نقاط التطرف','تمارين صفحات الكتاب'] },
    { subj:'علوم ط', time:'18:30→23:00', type:'s3',
      content:['المجال 1: التعبير الجيني','من DNA إلى RNA إلى البروتين','مراحل الاستنساخ والترجمة','رسومات توضيحية + ملخص'] },
  ]
},
{
  d:2, w:1,
  sessions:[
    { subj:'جغرافيا', time:'09:00→13:00', type:'s1',
      content:['المحور 1: العولمة وتحولاتها','تعريف العولمة وأبعادها الاقتصادية','الشركات العابرة للقارات','خرائط توضيحية + حفظ المفاهيم'] },
    { subj:'فيزياء', time:'13:30→18:00', type:'s2', phys:1,
      content:['🔁 جولة 1 — الوحدة 1: المتابعة الزمنية','سرعة التفاعل الكيميائي — تعريف ومعادلات','العوامل الحركية (درجة الحرارة، التركيز، المحفزات)','منحنيات تطور التراكيز'] },
    { subj:'فيزياء', time:'18:30→23:00', type:'s3', phys:1,
      content:['🔁 جولة 1 — الوحدة 2: التحولات النووية','أنواع الإشعاعات (α, β, γ)','قانون التحلل الإشعاعي النصف، التأريخ','تمارين: حساب الزمن ونسبة المادة المتبقية'] },
  ]
},
{
  d:3, w:1,
  sessions:[
    { subj:'إسلامية', time:'09:00→13:00', type:'s1',
      content:['حفظ الآيات المقررة وتجويدها','التوحيد: صفات الله، أركان الإيمان','مراجعة أحكام الفقه الأساسية'] },
    { subj:'رياضيات', time:'13:30→18:00', type:'s2',
      content:['التكامل: مفهوم وقواعد','مساحة السطح بالتكامل','تمارين من مواضيع بكالوريا سابقة (الجزء الأول)'] },
    { subj:'علوم ط', time:'18:30→23:00', type:'s3',
      content:['الطفرات الجينية — أنواعها وأسبابها','الهندسة الوراثية: أدواتها وتطبيقاتها','PCR والبصمة الجينية — ملخص مفاهيم'] },
  ]
},
{
  d:4, w:1,
  sessions:[
    { subj:'فلسفة', time:'09:00→13:00', type:'s1',
      content:['الإشكالية الأولى: المعرفة الإنسانية','أطروحة العقلانيين (ديكارت، كانط)','أطروحة التجريبيين (هيوم، لوك)','منهجية طرح الإشكالية'] },
    { subj:'فيزياء', time:'13:30→18:00', type:'s2', phys:1,
      content:['🔁 جولة 1 — الوحدة 3: الجملة الميكانيكية','قوانين نيوتن الثلاثة','حركة رأسية / أفقية / مستوى مائل','الطاقة الحركية والكامنة والميكانيكية'] },
    { subj:'رياضيات', time:'18:30→23:00', type:'s3',
      content:['الأعداد المركبة: شكل مثلثي وأسي','مبرهنة موافرا، الجذور n','تطبيقات في الهندسة + تمارين مستوى الباك'] },
  ]
},
{
  d:5, w:1,
  sessions:[
    { subj:'عربية', time:'09:00→13:00', type:'s1',
      content:['النصوص الأدبية المقررة — تحليل النص الأول','التعبير الاصطلاحي والصور البيانية','قواعد: الجملة الاسمية والفعلية'] },
    { subj:'علوم ط', time:'13:30→18:00', type:'s2',
      content:['المجال 2: الجهاز العصبي','آليات الاتصال العصبي (العقلة الكيميائية)','الاستجابة المناعية غير النوعية'] },
    { subj:'فيزياء', time:'18:30→23:00', type:'s3', phys:1,
      content:['🔁 جولة 1 — الوحدة 4: الظواهر الكهربائية','دوائر RLC: الاهتزازات الحرة والمخمودة','الرنين الكهربائي — شرط وتطبيقات','تمارين اشتقاق المعادلة التفاضلية'] },
  ]
},
{
  d:6, w:1,
  sessions:[
    { subj:'فرنسية', time:'09:00→13:00', type:'s1',
      content:['النص الحجاجي — أدوات الإقناع والتفسير','روابط المنطق: cependant, donc, or…','تعبير كتابي: تطوير فكرة رئيسية'] },
    { subj:'رياضيات', time:'13:30→18:00', type:'s2',
      content:['الاحتمالات: خصائص الاحتمال الشرطي','تحليل حوادث: قانون بايز','الإحصاء: الوسط والانحراف المعياري — تمارين'] },
    { subj:'علوم ط', time:'18:30→23:00', type:'s3',
      content:['المناعة المكتسبة النوعية','الأجسام المضادة والخلايا اللمفاوية T و B','التلقيح والعلاج المناعي'] },
  ]
},
{
  d:7, w:1,
  sessions:[
    { subj:'إنجليزية', time:'09:00→13:00', type:'s1',
      content:['Grammar: Conditional sentences (all types)','Modal verbs — use and context','Vocabulary: Science & Technology'] },
    { subj:'أمازيغية', time:'13:30→18:00', type:'s2',
      content:['النصوص المقررة — قراءة وتحليل','القواعد الأساسية في اللغة الأمازيغية','التعبير الكتابي: موضوع حر'] },
    { subj:'رياضيات', time:'18:30→23:00', type:'s3',
      content:['التسلسلات العددية الحسابية والهندسية','المتتاليات المعرّفة بالتكرار','تمارين من مواضيع بكالوريا — المتتاليات'] },
  ]
},

// ─────── WEEK 2: APPROFONDISSEMENT ───────
{
  d:8, w:2,
  sessions:[
    { subj:'تاريخ', time:'09:00→13:00', type:'s1',
      content:['المحور 2: ثورة التحرير الجزائرية','مرحلة الاندلاع 1954 — الأسباب','مراحل الثورة: الداخل والخارج','مفاوضات إيفيان 1962 — النتائج'] },
    { subj:'فيزياء', time:'13:30→18:00', type:'s2', phys:2,
      content:['🔁 جولة 2 — الوحدة 1: حل تمارين شاملة','تمارين متدرجة الصعوبة في المتابعة الزمنية','حساب زمن نصف التفاعل t½','قراءة المنحنيات وتفسيرها'] },
    { subj:'علوم ط', time:'18:30→23:00', type:'s3',
      content:['المجال 3: الانقسام الخلوي','الانقسام المتساوي (الميتوز) — مراحله','الانقسام الاختزالي (الميوز) — دوره','الفرق بين الميتوز والميوز'] },
  ]
},
{
  d:9, w:2,
  sessions:[
    { subj:'جغرافيا', time:'09:00→13:00', type:'s1',
      content:['المحور 2: التكتلات الاقتصادية الإقليمية','الاتحاد الأوروبي — هياكله ودوره','آسيان، نافتا، الاتحاد الأفريقي','الجزائر والشراكة الأوروبية'] },
    { subj:'رياضيات', time:'13:30→18:00', type:'s2',
      content:['الهندسة في الفضاء: المستوى والمستقيم','معادلة المستوى، الموضع النسبي','المسقط العمودي، المسافة','تمارين هندسية مستوى عالٍ'] },
    { subj:'فيزياء', time:'18:30→23:00', type:'s3', phys:2,
      content:['🔁 جولة 2 — الوحدة 2: تمارين نووية','حسابات الطاقة المحررة في التفاعلات النووية','تمارين تأريخ الأحجار والكربون 14','موضوع بكالوريا كامل في النووي'] },
  ]
},
{
  d:10, w:2,
  sessions:[
    { subj:'فلسفة', time:'09:00→13:00', type:'s1',
      content:['الإشكالية الثانية: الإنسان والقيم','الأخلاق: أطروحة كانط الواجب الأخلاقي','النفعية — جون ستيوارت ميل','طريقة بناء المقال الفلسفي خطوة بخطوة'] },
    { subj:'علوم ط', time:'13:30→18:00', type:'s2',
      content:['التكاثر الجنسي — الدورة البيولوجية للزهرة','التلقيح والإخصاب عند النباتات والحيوانات','اضطرابات الإخصاب والتوالد المساعد'] },
    { subj:'رياضيات', time:'18:30→23:00', type:'s3',
      content:['الدوال الأسية واللوغاريتمية','حل معادلات e^x و ln(x)','تطبيق في التكامل + دراسة دالة أسية','تمارين متنوعة من الباك'] },
  ]
},
{
  d:11, w:2,
  sessions:[
    { subj:'عربية', time:'09:00→13:00', type:'s1',
      content:['النقد الأدبي: الشعر الحديث والمعاصر','تحليل نص شعري: الوزن والقافية والصور','قواعد: الحال والتمييز والاستثناء'] },
    { subj:'فيزياء', time:'13:30→18:00', type:'s2', phys:2,
      content:['🔁 جولة 2 — الوحدة 3: ميكانيك متقدم','حركة القذيفة — المعادلة الزمنية','قوة الاحتكاك — مستوى مائل','موضوع بكالوريا كامل في الميكانيك'] },
    { subj:'علوم ط', time:'18:30→23:00', type:'s3',
      content:['الديناميكية البيولوجية والنظم البيئية','العلاقات بين الكائنات: التكافل، التطفل، التنافس','التطور — نظرية داروين والأدلة'] },
  ]
},
{
  d:12, w:2,
  sessions:[
    { subj:'إسلامية', time:'09:00→13:00', type:'s1',
      content:['مراجعة السيرة النبوية المحطات الكبرى','الحضارة الإسلامية — مجالاتها وعلماؤها','الأخلاق الإسلامية في الحياة المعاصرة'] },
    { subj:'رياضيات', time:'13:30→18:00', type:'s2',
      content:['موضوع بكالوريا 2023 كامل — الرياضيات','تصحيح ذاتي + تحديد نقاط الضعف','إعادة حل التمارين الصعبة'] },
    { subj:'فيزياء', time:'18:30→23:00', type:'s3', phys:2,
      content:['🔁 جولة 2 — الوحدة 5: التوازن الكيميائي','ثابت التوازن Kéq — حساب وتفسير','الأحماض والأسس، حساب pH','موضوع بكالوريا في الكيمياء'] },
  ]
},
{
  d:13, w:2,
  sessions:[
    { subj:'فرنسية', time:'09:00→13:00', type:'s1',
      content:['النص السردي — التحليل الروائي','الشخصيات، الراوي، نقطة النظر','تعبير كتابي: رسالة حجاجية'] },
    { subj:'علوم ط', time:'13:30→18:00', type:'s2',
      content:['مراجعة شاملة: المجالات 1، 2، 3','جداول مقارنة بين الميتوز والميوز','ملخص الجهاز العصبي والمناعي'] },
    { subj:'فيزياء', time:'18:30→23:00', type:'s3', phys:2,
      content:['🔁 جولة 2 — الوحدة 6: الضوء وانتشاره','قوانين الانعكاس والانكسار','الأقاليم الضوئية، الانعكاس الكلي الداخلي','الألياف الضوئية — مبدأ وتطبيق'] },
  ]
},
{
  d:14, w:2,
  sessions:[
    { subj:'إنجليزية', time:'09:00→13:00', type:'s1',
      content:['Reading: Cause and Effect texts','Essay writing: Argumentative plan','Vocabulary: Environment & Global Issues'] },
    { subj:'أمازيغية', time:'13:30→18:00', type:'s2',
      content:['التراث الأمازيغي — الأشعار والأمثال','مراجعة القواعد والمفردات','تدريب على الكتابة الخاضعة للتوقيت'] },
    { subj:'رياضيات', time:'18:30→23:00', type:'s3',
      content:['موضوع بكالوريا 2022 — الرياضيات','التركيز على الهندسة والتكامل','مراجعة الأخطاء الشائعة في الباك'] },
  ]
},

// ─────── WEEK 3: APPLICATION ───────
{
  d:15, w:3,
  sessions:[
    { subj:'تاريخ', time:'09:00→13:00', type:'s1',
      content:['المحور 3: العالم بعد سقوط جدار برلين 1989','النظام العالمي الجديد والهيمنة الأمريكية','الصراعات الإقليمية: البوسنة، الشيشان، أفغانستان','مقال تاريخي: خطة نقدية'] },
    { subj:'فيزياء', time:'13:30→18:00', type:'s2', phys:3,
      content:['🔁 جولة 3 — موضوع باك 2022 كامل (ميكانيك + نووي)','قراءة التعليمة بدقة: تحديد المطلوب','استراتيجية توزيع الوقت في الامتحان','تصحيح ذاتي ومقارنة بالنموذج الرسمي'] },
    { subj:'علوم ط', time:'18:30→23:00', type:'s3',
      content:['موضوع بكالوريا في العلوم الطبيعية 2022','المجالات الثلاثة — أسئلة متكاملة','التدريب على الصياغة العلمية للإجابات'] },
  ]
},
{
  d:16, w:3,
  sessions:[
    { subj:'جغرافيا', time:'09:00→13:00', type:'s1',
      content:['المحور 3: الجزائر والتنمية المستدامة','الموارد الطبيعية في الجزائر (المحروقات، الفلاحة)','سياسات التنويع الاقتصادي','مقال جغرافي: الإطار المنهجي'] },
    { subj:'رياضيات', time:'13:30→18:00', type:'s2',
      content:['موضوع بكالوريا 2021 — الرياضيات','معالجة الموضوع بالكامل تحت الوقت المحدد','3 ساعات فعلية — تدريب حقيقي'] },
    { subj:'فيزياء', time:'18:30→23:00', type:'s3', phys:3,
      content:['🔁 جولة 3 — موضوع باك 2023 (كهرباء + كيمياء)','مراجعة الوحدتين 4 و 5 قبل الحل','حل الموضوع + مراجعة الأخطاء','ملاحظة الأجزاء الأكثر تكراراً في الباك'] },
  ]
},
{
  d:17, w:3,
  sessions:[
    { subj:'فلسفة', time:'09:00→13:00', type:'s1',
      content:['الإشكالية الثالثة: الفلسفة والعلم','مناهج العلوم: الاستنباط والاستقراء','الفلسفة العربية الإسلامية — ابن سينا، ابن رشد','كتابة مقال فلسفي كامل تحت الوقت'] },
    { subj:'علوم ط', time:'13:30→18:00', type:'s2',
      content:['موضوع بكالوريا 2023 — العلوم الطبيعية','معالجة الموضوع بالكامل (3 ساعات)','الرسومات البيولوجية الدقيقة والكاملة'] },
    { subj:'فيزياء', time:'18:30→23:00', type:'s3', phys:3,
      content:['🔁 جولة 3 — موضوع باك 2021 (ضوء + ميكانيك)','الوحدتان 3 و 6 مركّزة','تأريخ بالوحدة 2 — تمارين خاصة','قائمة الصيغ الأساسية التي يجب حفظها'] },
  ]
},
{
  d:18, w:3,
  sessions:[
    { subj:'عربية', time:'09:00→13:00', type:'s1',
      content:['المقال الأدبي والنقدي — الخطة الكاملة','النصوص المقررة الثانية والثالثة — تحليل معمق','التعبير الكتابي: تطور أسلوبي'] },
    { subj:'رياضيات', time:'13:30→18:00', type:'s2',
      content:['مراجعة نقاط الضعف المحددة','الدوال، التكامل، الهندسة — تمارين مُختارة','أسئلة صعبة من امتحانات ولائية 2024-2025'] },
    { subj:'علوم ط', time:'18:30→23:00', type:'s3',
      content:['مراجعة المجال 1 — التعبير الجيني','ملخص الجداول المقارنة','تمارين رسم مخطط الانقسامات'] },
  ]
},
{
  d:19, w:3,
  sessions:[
    { subj:'إسلامية', time:'09:00→13:00', type:'s1',
      content:['مراجعة شاملة: عقيدة، فقه، سيرة','الحفظ النهائي للآيات المقررة','أسئلة امتحانات الباك في الإسلامية'] },
    { subj:'فيزياء', time:'13:30→18:00', type:'s2', phys:3,
      content:['🔁 جولة 3 — موضوع باك 2019 كامل','أصعب الأسئلة في الوحدات 1-6','ملاحظة الاستجابة الزمنية لكل سؤال'] },
    { subj:'رياضيات', time:'18:30→23:00', type:'s3',
      content:['موضوع بكالوريا 2020 — تحت الوقت الفعلي','مراجعة: الأعداد المركبة والاحتمالات','ملخص الصيغ الرياضية الأساسية'] },
  ]
},
{
  d:20, w:3,
  sessions:[
    { subj:'فرنسية', time:'09:00→13:00', type:'s1',
      content:['موضوع باك في الفرنسية — تحت الوقت','تحليل نص + أسئلة فهم + تعبير كتابي','مراجعة المصطلحات الأدبية'] },
    { subj:'علوم ط', time:'13:30→18:00', type:'s2',
      content:['موضوع بكالوريا ولائي 2025 — العلوم','مراجعة المجال 2: المناعة والجهاز العصبي','صياغة إجابات الرسوم البيانية المعقدة'] },
    { subj:'إنجليزية', time:'18:30→23:00', type:'s3',
      content:['Bac English paper — full practice exam','Reading + Grammar + Writing (timed)','Review: Passive voice, Reported speech, Articles'] },
  ]
},
{
  d:21, w:3,
  sessions:[
    { subj:'تاريخ', time:'09:00→13:00', type:'s1',
      content:['المحور 4: العالم العربي والإسلامي','القضية الفلسطينية — المراحل الكبرى','حركات الاستقلال والبناء الوطني','مراجعة شاملة: المحاور الأربعة للتاريخ'] },
    { subj:'رياضيات', time:'13:30→18:00', type:'s2',
      content:['موضوع بكالوريا 2024 — تحت الوقت','التركيز على الدرجات التي تُضيَّع بالسهو','مراجعة قواعد الكتابة الرياضية الصحيحة'] },
    { subj:'أمازيغية', time:'18:30→23:00', type:'s3',
      content:['مراجعة شاملة للأمازيغية','تعبير كتابي تحت الوقت (ساعتان)','مراجعة الأخطاء الشائعة في الإملاء'] },
  ]
},

// ─────── WEEK 4: RÉVISION FINALE ───────
{
  d:22, w:4,
  sessions:[
    { subj:'جغرافيا', time:'09:00→13:00', type:'s1',
      content:['المحور 4: قضايا بيئية عالمية','التغير المناخي، الماء، التصحر','موضوع بكالوريا في الجغرافيا — تحت الوقت'] },
    { subj:'فيزياء', time:'13:30→18:00', type:'s2',
      content:['ملخص الوحدات الست في ورقة واحدة','الصيغ الرياضية لكل وحدة — حفظ نهائي','أخطاء الباك الشائعة في الفيزياء'] },
    { subj:'علوم ط', time:'18:30→23:00', type:'s3',
      content:['ملخص نهائي: المجالات 1+2+3','الجداول المقارنة النهائية','مراجعة الرسوم البيانية البيولوجية'] },
  ]
},
{
  d:23, w:4,
  sessions:[
    { subj:'عربية', time:'09:00→13:00', type:'s1',
      content:['مراجعة نهائية: الأدب والنقد','المصطلحات النقدية المهمة','قراءة مقالات نموذجية من الباك'] },
    { subj:'رياضيات', time:'13:30→18:00', type:'s2',
      content:['مراجعة نقاط الضعف الأخيرة فقط','أسئلة من فروض الفصل الثالث','ملخص الصيغ + ورقة مرجعية'] },
    { subj:'إسلامية', time:'18:30→23:00', type:'s3',
      content:['مراجعة خفيفة ومراجعة الآيات','مشاهدة نماذج إجابات في الإسلامية','استرخاء ذهني: لا مواد ثقيلة'] },
  ]
},
{
  d:24, w:4,
  sessions:[
    { subj:'فلسفة', time:'09:00→13:00', type:'s1',
      content:['قراءة مقالات فلسفية نموذجية من الباك','تثبيت: الإشكاليات الثلاث + فلاسفتها','مراجعة المصطلحات الفلسفية المهمة'] },
    { subj:'علوم ط', time:'13:30→18:00', type:'s2',
      content:['موضوع ولائي 2024 — العلوم الطبيعية','تصحيح ذاتي + مقارنة بالنموذج','إعادة رسم الأشكال البيولوجية الصعبة'] },
    { subj:'فرنسية', time:'18:30→23:00', type:'s3',
      content:['مراجعة قواعد الفرنسية النهائية','تعبير كتابي أخير — تصحيح ذاتي','قراءة النصوص الأدبية المقررة مرة أخيرة'] },
  ]
},
{
  d:25, w:4,
  sessions:[
    { subj:'تاريخ', time:'09:00→13:00', type:'s1',
      content:['المراجعة الأخيرة: التواريخ والأحداث الكبرى','خريطة مفاهيمية لكل محور تاريخي','قراءة مقالات تاريخية نموذجية'] },
    { subj:'رياضيات', time:'13:30→18:00', type:'s2',
      content:['مراجعة خفيفة جداً — لا تمارين جديدة','قراءة الملخصات والصيغ فقط','راحة ذهنية نسبية — الثقة بالنفس'] },
    { subj:'أمازيغية', time:'18:30→23:00', type:'s3',
      content:['مراجعة نهائية خفيفة','قراءة النصوص المحفوظة','استعداد للامتحان: تنظيم الأدوات'] },
  ]
},
{
  d:26, w:4,
  sessions:[
    { subj:'جغرافيا', time:'09:00→13:00', type:'s1',
      content:['قراءة الخرائط وتأويلها — آخر مراجعة','المصطلحات الجغرافية الجوهرية','خطة المقال الجغرافي المضمونة'] },
    { subj:'فيزياء', time:'13:30→18:00', type:'s2',
      content:['قراءة الصيغ فقط — لا تمارين جديدة','الوحدات الأصعب: ميكانيك + كيمياء','راحة تدريجية للدماغ قبل الامتحان'] },
    { subj:'إنجليزية', time:'18:30→23:00', type:'s3',
      content:['Final vocabulary review','Grammar checklist: Top 10 rules','Reading a model Bac answer for English'] },
  ]
},
{
  d:27, w:4,
  sessions:[
    { subj:'إسلامية', time:'09:00→13:00', type:'s1',
      content:['قراءة الآيات المحفوظة بهدوء','مراجعة إجابات نموذجية في الإسلامية','ثق بنفسك — أنت جاهز'] },
    { subj:'عربية', time:'13:30→18:00', type:'s2',
      content:['قراءة النصوص النهائية للمادة','مراجعة قواعد الإنشاء والتعبير','استعد بهدوء — أدواتك وهويتك'] },
    { subj:'فلسفة', time:'18:30→23:00', type:'s3',
      content:['قراءة مقال فلسفي نموذجي واحد فقط','تذكر الهيكل: طرح / تطوير / حل','نم مبكراً الليلة — الباك غداً!'] },
  ]
},
];

/* ═══════════════════════════════════
   RENDER CURRICULUM GUIDE
   ═══════════════════════════════════ */
const guideGrid = document.getElementById('guide-grid');
Object.entries(CURRICULUM).forEach(([name, data]) => {
  const item = document.createElement('div');
  item.className = 'guide-item';
  item.innerHTML = `
    <div class="guide-subj" style="color:${data.color}">${name}</div>
    <div class="guide-units">${data.units.map(u=>`• ${u}`).join('<br>')}</div>
  `;
  guideGrid.appendChild(item);
});

/* ═══════════════════════════════════
   RENDER SCHEDULE
   ═══════════════════════════════════ */
const schedule = document.getElementById('schedule');

const WEEK_META = [
  {w:1, label:'الأسبوع الأول — الاستكشاف والبناء', icon:'🏗️'},
  {w:2, label:'الأسبوع الثاني — التعمق والتدريب', icon:'📖'},
  {w:3, label:'الأسبوع الثالث — التطبيق ومواضيع الباك', icon:'📝'},
  {w:4, label:'الأسبوع الرابع — المراجعة النهائية والاستعداد', icon:'🎯'},
];

let currentWeek = 0;

DAYS.forEach(day => {
  if (day.w !== currentWeek) {
    currentWeek = day.w;
    const meta = WEEK_META[currentWeek - 1];
    const wl = document.createElement('div');
    wl.className = 'week-label';
    wl.innerHTML = `<span>${meta.icon} ${meta.label}</span>`;
    schedule.appendChild(wl);
  }

  // Check if physics is in any session
  const hasPhys = day.sessions.some(s => s.subj === 'فيزياء');
  const physRound = day.sessions.find(s => s.phys)?.phys;

  const card = document.createElement('div');
  card.className = 'day';

  const badges = [...new Set(day.sessions.map(s=>s.subj))].map(s => {
    const isP = s === 'فيزياء';
    return `<span class="badge ${isP?'phys-badge':''}" style="background:${COLORS[s]}">${s}</span>`;
  }).join('');

  const sesColors = {s1:'#6d28d9', s2:'#0369a1', s3:'#065f46'};
  const sesLabels = {s1:'09:00→13:00', s2:'13:30→18:00', s3:'18:30→23:00'};

  const sessionsHtml = day.sessions.map(s => `
    <div class="session">
      <div class="ses-time" style="background:${sesColors[s.type]}">${s.time}</div>
      <div class="ses-info">
        <div class="ses-subj">
          <span class="badge" style="background:${COLORS[s.subj]};font-size:9px">${s.subj}</span>
          <span class="ses-subj-name">${s.subj === 'فيزياء' ? '⚡ فيزياء وكيمياء' : ''}</span>
        </div>
        <div class="ses-content">
          <ul>${s.content.map(c=>`<li>${c}</li>`).join('')}</ul>
        </div>
      </div>
    </div>
  `).join('');

  const physAlert = hasPhys ? `
    <div class="phys-alert">
      🔁 <span>الفيزياء اليوم — جولة ${physRound} من 3: 
      ${physRound===1?'التركيز على فهم المفاهيم والمبادئ النظرية':
        physRound===2?'حل تمارين مُتدرجة + مواضيع فصلية':
        'مواضيع بكالوريا كاملة تحت ظروف الامتحان الحقيقية'}</span>
    </div>
  ` : '';

  card.innerHTML = `
    <div class="day-head" onclick="this.parentElement.classList.toggle('open')">
      <div class="day-num">يوم ${day.d}</div>
      <div class="badges">${badges}</div>
      <div class="chevron">▼</div>
    </div>
    <div class="day-body">
      ${sessionsHtml}
      ${physAlert}
    </div>
  `;

  schedule.appendChild(card);
});
</script>
</body>
</html>
