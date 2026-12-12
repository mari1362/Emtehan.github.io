<!doctype html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#176b58">
<title>آزمون هدیه‌های آسمان ششم | درس‌های ۴ تا ۶</title>
<style>
:root{--green:#176b58;--mint:#eaf6ef;--gold:#e4b64b;--ink:#20312b;--muted:#66756e;--line:#dce8e1;--red:#b83232}
*{box-sizing:border-box}body{margin:0;background:#f3f7f4;color:var(--ink);font-family:Tahoma,Arial,sans-serif;line-height:1.9}
.wrap{max-width:850px;margin:22px auto;padding:14px}.card{background:#fff;border:1px solid var(--line);border-radius:20px;padding:24px;box-shadow:0 8px 26px #173c2810}
h1,h2{color:var(--green);margin:0 0 12px}.sub{color:var(--muted);font-size:14px}
.badges{display:flex;flex-wrap:wrap;gap:8px;margin:16px 0}.badge{background:var(--mint);border-radius:30px;padding:6px 12px;font-size:13px}
label{display:block;margin:12px 0 5px;font-weight:bold}input{width:100%;padding:13px;border:1px solid var(--line);border-radius:10px;font:inherit}
button{border:0;border-radius:12px;padding:12px 20px;font:inherit;font-weight:bold;cursor:pointer;background:var(--green);color:white}
button:disabled{opacity:.45;cursor:not-allowed}.secondary{background:#e8f1ec;color:var(--green)}.danger{background:#a82d2d}
.notice{background:#fff8e6;border:1px solid #f1dfaa;border-radius:12px;padding:12px;margin:14px 0;font-size:14px}
.top{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;margin-bottom:12px}
.timer{font-size:20px;font-weight:bold;color:var(--red);background:#fff0ef;padding:7px 14px;border-radius:12px}
.progress{height:9px;background:#e8eee9;border-radius:20px;overflow:hidden;margin:12px 0 20px}.bar{height:100%;width:0;background:var(--gold);transition:width .2s}
.qnum{font-size:13px;color:var(--muted)}.question{font-size:19px;font-weight:bold;margin:8px 0 18px}
.opt{display:flex;align-items:flex-start;gap:10px;padding:12px;border:1px solid var(--line);border-radius:12px;margin:9px 0;cursor:pointer}
.opt input{width:auto;margin-top:8px;accent-color:var(--green)}.opt:has(input:checked){background:var(--mint);border-color:var(--green)}
.actions{display:flex;justify-content:flex-end;margin-top:20px;gap:10px}
.hidden{display:none!important}.result{margin-top:16px}.score{font-size:28px;color:var(--green);font-weight:bold}
.review{border:1px solid var(--line);border-radius:12px;padding:14px;margin:12px 0}.correct{border-right:5px solid #23945e}.wrong{border-right:5px solid var(--red)}
.small{font-size:13px;color:var(--muted)}.footer{text-align:center;color:var(--muted);font-size:12px;margin:18px}
</style>
</head>
<body>
<div class="wrap">
<section class="card" id="intro">
<h1>آزمون هدیه‌های آسمان ـ پایه ششم</h1>
<div class="sub">ارزشیابی درس‌های چهارم، پنجم و ششم</div>
<div class="badges"><span class="badge">۴۰ سؤال چهارگزینه‌ای</span><span class="badge">۴۵ دقیقه فرصت پاسخ‌گویی</span><span class="badge">نمره از ۲۰</span><span class="badge">بدون امکان بازگشت به سؤال قبل</span></div>
<div class="notice">زمان ورود: دوشنبه ۲۳ آذر ۱۴۰۵، از ساعت ۸:۱۵ تا قبل از ۸:۳۰ صبح به وقت ایران. با ورود به آزمون، زمان ۴۵ دقیقه‌ای شما آغاز می‌شود.</div>
<label for="student">نام و نام خانوادگی</label><input id="student" autocomplete="name" maxlength="80" placeholder="نام و نام خانوادگی خود را وارد کنید">
<label for="classroom">کلاس</label><input id="classroom" maxlength="30" placeholder="مثلاً ششم ب">
<div class="notice">پس از زدن دکمه «شروع آزمون»، زمان‌سنج فعال می‌شود. با رفتن به سؤال بعدی، بازگشت به سؤال قبلی ممکن نیست. در پایان، نمره و پاسخ درست هر سؤال نمایش داده می‌شود.</div>
<button id="startBtn">شروع آزمون</button>
<p id="gateMsg" class="small" role="status"></p>
</section>

<section class="card hidden" id="exam">
<div class="top"><div><strong id="studentLabel"></strong><div class="qnum" id="counter"></div></div><div class="timer" id="timer">۴۵:۰۰</div></div>
<div class="progress"><div class="bar" id="bar"></div></div>
<div class="question" id="question"></div>
<div id="options"></div>
<div class="actions"><button id="nextBtn">ثبت پاسخ و سؤال بعدی</button></div>
<p class="small">توجه: پس از رفتن به سؤال بعدی، امکان برگشت وجود ندارد. اگر پاسخی انتخاب نکنید، آن سؤال بدون پاسخ ثبت می‌شود.</p>
</section>

<section class="card hidden result" id="result">
<h2>کارنامه آزمون</h2><div id="studentResult"></div><div class="score" id="score"></div><p id="summary"></p>
<h2>بررسی پاسخ‌ها</h2><div class="small">پاسخ شما، پاسخ صحیح و وضعیت هر سؤال در زیر آمده است.</div>
<div id="review"></div>
<button onclick="window.print()" class="secondary">چاپ کارنامه</button>
</section>
<div class="footer">آزمون آموزشی کلاس ششم ب</div>
</div>
<script>
const questions = [
{q:"هدف از امر به معروف و نهی از منکر چیست؟",o:["دعوت دیگران به کارهای خوب و بازداشتن از کارهای بد","سرزنش کردن افراد در جمع","وادار کردن دیگران به انجام سلیقه شخصی","بی‌تفاوت بودن نسبت به رفتار دیگران"],a:0},
{q:"«معروف» به چه معناست؟",o:["کار ناپسند","کار خوب و پسندیده","کار دشوار","کاری که دیگران انجام می‌دهند"],a:1},
{q:"«منکر» به چه معناست؟",o:["کار خوب","کار آسان","کار بد و ناپسند","کار گروهی"],a:2},
{q:"در درس چهارم، هنگام تذکر دادن به کسی که اشتباه کرده، کدام روش مناسب‌تر است؟",o:["با فریاد و در حضور همه","با تمسخر","با عصبانیت","با مهربانی و آرامش، بدون آبروریزی"],a:3},
{q:"تشویق دیگران به انجام کارهای خوب چه اثری دارد؟",o:["باعث گسترش کارهای خوب می‌شود","باعث اختلاف می‌شود","باعث پنهان شدن خوبی‌ها می‌شود","هیچ اثری ندارد"],a:0},
{q:"اگر خودمان خطا کنیم، معمولاً دوست داریم دیگران چگونه ما را متوجه اشتباه کنند؟",o:["با تحقیر","با مهربانی و احترام","با فریاد در جمع","با تمسخر"],a:1},
{q:"تشبیه امر به معروف به آینه در متن درس، بر کدام ویژگی تأکید دارد؟",o:["بلند صحبت کردن","سرزنش کردن","آرام و بی‌سروصدا نشان دادن عیب","بی‌توجهی به اشتباه"],a:2},
{q:"کدام مورد نمونه‌ای از امر به معروف است؟",o:["دعوت دوست به کمک کردن به نیازمند","تشویق دوست به دروغ گفتن","نادیده گرفتن حق دیگران","مسخره کردن همکلاسی"],a:0},
{q:"کدام رفتار نمونه‌ای از نهی از منکر است؟",o:["دعوت به نماز","کمک به سالمند","تشویق به راست‌گویی","با احترام، بازداشتن دوست از غیبت"],a:3},
{q:"کدام گزینه درباره شیوه تذکر دادن درست‌تر است؟",o:["هدف، رسوا کردن فرد است","باید همراه احترام و دلسوزی باشد","باید همیشه در جمع انجام شود","باید با خشم همراه باشد"],a:1},
{q:"صفوان در درس پنجم چه شغلی داشت؟",o:["کشاورزی","بازرگانی پارچه","کرایه دادن شتر به مسافران","ساختن کشتی"],a:2},
{q:"صفوان از یاران کدام امام بود؟",o:["امام رضا(ع)","امام حسن(ع)","امام هادی(ع)","امام کاظم(ع)"],a:3},
{q:"صفوان در زمان کدام خلیفه زندگی می‌کرد؟",o:["هارون عباسی","مأمون عباسی","معاویه","یزید"],a:0},
{q:"هارون شترهای صفوان را برای چه کاری می‌خواست؟",o:["جنگ","سفر حج","کشاورزی","ساخت‌وساز"],a:1},
{q:"چرا صفوان در ابتدا به کرایه دادن شترها به هارون تمایل داشت؟",o:["می‌خواست به هارون خدمت کند","از امام اجازه گرفته بود","معامله سود زیادی داشت و سفر حج به نظرش عبادت می‌آمد","شترهایش را نمی‌خواست نگه دارد"],a:2},
{q:"امام کاظم(ع) درباره کرایه دادن شترها به هارون چه فرمودند؟",o:["کار پسندیده‌ای نکردی","کار بسیار خوبی کردی","باید شترهای بیشتری می‌دادی","این کار هیچ اهمیتی ندارد"],a:0},
{q:"امام کاظم(ع) از صفوان پرسیدند آیا دوست دارد هارون زنده بماند تا چه اتفاقی بیفتد؟",o:["برای او دعا کند","شترهای بیشتری کرایه کند","به زیارت برود","کرایه شترها را بپردازد"],a:3},
{q:"طبق سخن امام کاظم(ع)، دوست داشتن زنده ماندن ستمگران چه پیامدی دارد؟",o:["نشانه شجاعت است","انسان را در شمار آنان قرار می‌دهد","نشانه مهربانی است","هیچ پیامدی ندارد"],a:1},
{q:"صفوان برای نجات از یاری کردن ستمگر چه تصمیمی گرفت؟",o:["به سفر حج رفت","از امام دور شد","همه شترهایش را فروخت","شترهای بیشتری خرید"],a:2},
{q:"هارون عباسی در درس چگونه توصیف شده است؟",o:["ستمگر و کینه‌توز و زراندوز","مهربان و بخشنده","دانشمند و عادل","فقیر و نیازمند"],a:0},
{q:"در درس پنجم، «تولّی» به چه معناست؟",o:["دوری از همه مردم","دوست داشتن مؤمنان و دوستان خدا","دوست داشتن ستمگران","بی‌تفاوتی نسبت به دیگران"],a:1},
{q:"«تبری» در درس پنجم به چه معناست؟",o:["دوستی با مؤمنان","کمک به نیازمندان","بیزاری از دشمنان خدا و دوری از آنان","شرکت در سفر حج"],a:2},
{q:"بر اساس آیه سوره فتح، مؤمنان در برابر یکدیگر چگونه‌اند؟",o:["مهربان و نیک‌رفتار","ستمگر و خشن","بی‌تفاوت","دشمن یکدیگر"],a:0},
{q:"کدام مورد نمونه تولّی است؟",o:["حمایت از ستمگران","دشمنی با نیکوکاران","آزار دادن دیگران","دوستی با اهل‌بیت پیامبر(ص)"],a:3},
{q:"کدام مورد نمونه تبری است؟",o:["دوستی با مؤمنان","اعلام بیزاری از دولت‌های زورگو و ستمگر","اطاعت از دستورهای خدا","مهربانی با دوستان"],a:1},
{q:"در درس، روز ۱۳ آبان چه نامی دارد؟",o:["روز معلم","روز درختکاری","روز ملی مبارزه با استکبار جهانی","روز کتاب‌خوانی"],a:2},
{q:"طبق درس، تبری و اعلام بیزاری چه اثری بر جامعه مسلمانان دارد؟",o:["اتحاد و یکرنگی و مقاومت بیشتر در برابر دشمنان","افزایش اختلاف","کاهش همبستگی","بی‌تفاوتی مردم"],a:0},
{q:"در درس ششم، مسیر پیاده‌روی اربعین از کدام شهر تا کدام شهر توصیف شده است؟",o:["مکه تا مدینه","تهران تا قم","کاظمین تا سامرا","نجف تا کربلا"],a:3},
{q:"ستون شماره ۱ در مسیر پیاده‌روی اربعین در کدام شهر قرار دارد؟",o:["کربلا","نجف","کاظمین","سامرا"],a:1},
{q:"ستون ۱۴۵۲ در نزدیکی کدام مکان قرار دارد؟",o:["حرم امام رضا(ع)","مسجد کوفه","حرم حضرت عباس(ع) در کربلا","مسجدالنبی"],a:2},
{q:"عنوان درس ششم «مثل فرات و کارون» به چه چیزی اشاره دارد؟",o:["پیوند و همراهی رودها؛ نمادی از پیوند و همدلی","رقابت دو شهر","خشک شدن رودخانه‌ها","سفر با کشتی"],a:0},
{q:"در درس ششم، مردم برای شرکت در چه مراسمی به سوی کربلا حرکت می‌کنند؟",o:["حج","عید فطر","نیمه شعبان","پیاده‌روی اربعین"],a:3},
{q:"اربعین چندمین روز پس از واقعه عاشوراست؟",o:["دهم","چهلم","بیستم","پنجاهم"],a:1},
{q:"در درس، موکب‌ها در مسیر پیاده‌روی اربعین چه نقشی دارند؟",o:["فروش بلیت سفر","برگزاری مسابقه","خدمت‌رسانی و پذیرایی از زائران","بستن مسیر زائران"],a:2},
{q:"کدام گزینه نمونه‌ای از خدمت در موکب اربعین است؟",o:["پذیرایی از زائران","ایجاد مزاحمت برای رهگذران","ریختن زباله در مسیر","جلوگیری از کمک دیگران"],a:0},
{q:"کدام رفتار در موکب اربعین با مسئولیت‌پذیری سازگارتر است؟",o:["بی‌توجهی به نظافت","اسراف در مصرف آب","رها کردن کار نیمه‌تمام","حفظ بهداشت و کمک به زائران"],a:3},
{q:"طبق پیام درس ششم، پیاده‌روی اربعین چه پیوندی با قیام عاشورا دارد؟",o:["هیچ ارتباطی ندارد","امتداد و زنده نگه داشتن پیام قیام عاشوراست","فقط یک سفر تفریحی است","جایگزین همه عبادت‌هاست"],a:1},
{q:"چرا جمعیت زیادی از سراسر جهان در مراسم اربعین حضور پیدا می‌کنند؟",o:["برای خرید و تجارت","برای مسابقه ورزشی","به دلیل عشق و ارادت به امام حسین(ع) و پیام عاشورا","برای دیدن ساختمان‌ها"],a:2},
{q:"کدام گزینه نمونه‌ای از فعالیت مسئولانه در موکب مدرسه است؟",o:["تقسیم وظایف و همکاری برای خدمت به دیگران","سپردن همه کارها به یک نفر","بی‌نظمی و اسراف","نادیده گرفتن نیاز زائران"],a:0},
{q:"پیام مشترک درس‌های ۴ تا ۶ کدام است؟",o:["بی‌تفاوتی نسبت به جامعه","توجه فقط به سود شخصی","دوری از همکاری","مسئولیت‌پذیری، محبت، دوری از بدی و خدمت به دیگران"],a:3}
];

const tehranOpen = Date.parse("2026-12-14T04:45:00Z"); // 08:15 Asia/Tehran
const tehranClose = Date.parse("2026-12-14T05:00:00Z"); // 08:30 Asia/Tehran
const durationMs = 45*60*1000;
let idx=0, answers=Array(questions.length).fill(null), startedAt=null, deadline=null, ticker=null, studentName="", classroom="";
const $=id=>document.getElementById(id);
const fa=n=>String(n).replace(/\d/g,d=>"۰۱۲۳۴۵۶۷۸۹"[d]);
function gate(){
 const now=Date.now();
 if(now<tehranOpen) return {ok:false,msg:"هنوز زمان ورود شروع نشده است. آزمون از ساعت ۸:۱۵ صبح روز دوشنبه ۲۳ آذر باز می‌شود."};
 if(now>=tehranClose) return {ok:false,msg:"مهلت ورود به آزمون به پایان رسیده است."};
 return {ok:true,msg:""};
}
function render(){
 $("counter").textContent=`سؤال ${fa(idx+1)} از ${fa(questions.length)}`;
 $("bar").style.width=((idx)/questions.length*100)+"%";
 $("question").textContent=questions[idx].q;
 $("options").innerHTML="";
 questions[idx].o.forEach((op,j)=>{
  const lab=document.createElement("label"); lab.className="opt";
  const inp=document.createElement("input"); inp.type="radio"; inp.name="answer"; inp.value=j; inp.checked=answers[idx]===j;
  inp.addEventListener("change",()=>answers[idx]=j);
  const span=document.createElement("span"); span.textContent=`${["الف","ب","ج","د"][j]} ـ ${op}`;
  lab.append(inp,span); $("options").append(lab);
 });
 $("nextBtn").textContent=idx===questions.length-1?"پایان و ثبت آزمون":"ثبت پاسخ و سؤال بعدی";
}
function start(){
 const g=gate(); if(!g.ok){$("gateMsg").textContent=g.msg;return;}
 studentName=$("student").value.trim(); classroom=$("classroom").value.trim();
 if(!studentName){$("gateMsg").textContent="لطفاً نام و نام خانوادگی را وارد کنید.";return;}
 startedAt=Date.now(); deadline=startedAt+durationMs;
 
 $("studentLabel").textContent=studentName+(classroom?" ـ "+classroom:"");
 $("intro").classList.add("hidden"); $("exam").classList.remove("hidden");
 render(); tick(); ticker=setInterval(tick,500);
}
function tick(){
 const left=Math.max(0,deadline-Date.now()), s=Math.ceil(left/1000);
 $("timer").textContent=fa(String(Math.floor(s/60)).padStart(2,"0"))+":"+fa(String(s%60).padStart(2,"0"));
 if(left<=0){clearInterval(ticker);finish(true);}
}
function finish(auto=false){
 if($("exam").classList.contains("hidden"))return;
 clearInterval(ticker);
 $("exam").classList.add("hidden"); $("result").classList.remove("hidden");
 let correct=0, unanswered=0;
 questions.forEach((q,i)=>{if(answers[i]===q.a)correct++;if(answers[i]===null)unanswered++;});
 const score=correct/40*20;
 $("studentResult").textContent=studentName+(classroom?" ـ "+classroom:"");
 $("score").textContent=`نمره: ${fa(score.toFixed(2))} از ۲۰`;
 $("summary").textContent=`پاسخ درست: ${fa(correct)} | پاسخ نادرست: ${fa(40-correct-unanswered)} | بی‌پاسخ: ${fa(unanswered)}${auto?" | زمان آزمون به پایان رسید.":""}`;
 $("review").innerHTML="";
 questions.forEach((q,i)=>{
  const ok=answers[i]===q.a, box=document.createElement("div");box.className="review "+(ok?"correct":"wrong");
  const yours=answers[i]===null?"بدون پاسخ":q.o[answers[i]];
  box.innerHTML=`<strong>سؤال ${fa(i+1)} ـ ${ok?"درست":"نادرست"}</strong><div>${q.q}</div><div class="small">پاسخ شما: ${yours}</div><div><strong>پاسخ صحیح: ${q.o[q.a]}</strong></div>`;
  $("review").append(box);
 });

}
$("startBtn").addEventListener("click",start);
$("nextBtn").addEventListener("click",()=>{
 const selected=document.querySelector('input[name="answer"]:checked');
 if(selected)answers[idx]=Number(selected.value);
 if(idx===questions.length-1){finish(false);return;}
 idx++;render();
});
window.addEventListener("beforeunload",e=>{if(!$("exam").classList.contains("hidden")){e.preventDefault();e.returnValue="";}});
</script>
</body></html>
