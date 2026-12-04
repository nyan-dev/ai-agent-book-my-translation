# AI Agents in Depth: Design Principles and Engineering Practice
# AI Agent များကို နက်နက်နဲနဲ လေ့လာခြင်း- ဒီဇိုင်းအခြေခံမူများ နှင့် အင်ဂျင်နီယာပိုင်း လက်တွေ့အသုံးချမှု

[![PDF](https://img.shields.io/badge/PDF-download-success.svg)](#-e-book) [![Read online](https://img.shields.io/badge/🌐_Read_online-bojieli.github.io-success?style=flat-square)](https://bojieli.github.io/ai-agent-book/astro/en/) [![Stars](https://img.shields.io/github/stars/bojieli/ai-agent-book?style=social)](https://github.com/bojieli/ai-agent-book) [![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](../../LICENSE) [![Languages](https://img.shields.io/badge/translations-16%20languages-informational.svg)](#-e-book)
[![Trending GitHub Project of the Day](https://img.shields.io/badge/GitHub%20Trending-Project%20of%20the%20Day-orange?logo=github)](https://github.com/trending)

**[中文](../../README.md) · [English](../en/README.md) · မြန်မာ ← လက်ရှိစာမျက်နှာ · [Español](../es/README.md) · [Bahasa Indonesia](../id/README.md) · [العربية](../ar/README.md) · [繁體中文（台灣）](../zh-TW/README.md) · [Русский](../ru/README.md) · [Tiếng Việt](../vi/README.md) · [தமிழ்](../ta/README.md) · [日本語](../ja/README.md) · [Türkçe](../tr/README.md) · [한국어](../ko/README.md) · [Magyar](../hu/README.md) · [עברית](../../README.he.md) · [Português (Brasil)](../../README.ptbr.md) · [Монгол](../../book-mn/README.md)**

[မွန်ဂိုလီးယား ဘာသာပြန်မူ (အခန်းများနှင့် ရင်းမြစ်ကုဒ်များ)](https://github.com/bojieli/ai-agent-book/blob/main/book-mn/README.md)

> 📥 **[PDF / EPUB ဒေါင်းလုဒ်ရယူရန်](#-e-book)** (အကြံပြုထားသည်) — PDF / EPUB စာအုပ်မူများသည် အကောင်းဆုံး စာဖတ်ခြင်း အတွေ့အကြုံကို ပေးစွမ်းနိုင်ပါသည်၊ ထို့အပြင် [အွန်လိုင်းတွင် တိုက်ရိုက်ဖတ်ရှုနိုင်ပြီး](https://bojieli.github.io/ai-agent-book/astro/en/) (ဘာသာစကားမျိုးစုံ ပြောင်းလဲနိုင်ခြင်း၊ အခန်းများကို ခေါက်သိမ်းနိုင်ခြင်း၊ အရေးကြီးသည်များကို မှတ်သားခြင်းနှင့် မှတ်စုရေးခြင်းများ ပါဝင်ကာ main branch သို့ push လုပ်တိုင်း အလိုအလျောက် ပြန်လည်တည်ဆောက်ပေးပါသည်)။

**Agent = LLM + Context + Tools** — ဤစာအုပ်သည် အဆိုပါ အခြေခံဖော်မြူလာပေါ်တွင် အခြေခံ၍ အခန်း (၁၀) ခန်းဖြင့် AI Agent များ၏ သဘောတရားများမှသည် အင်ဂျင်နီယာ လက်တွေ့အသုံးချမှုအထိ အဆင့်ဆင့် တည်ဆောက်ရှင်းလင်းထားပါသည်။ စာအုပ်စာသား အပြည့်အစုံ၊ သရုပ်ဖော်ပုံများနှင့် **တွဲဖက်လက်တွေ့စမ်းသပ်ခန်း ၉၃ ခု** အားလုံးသည် Open Source ဖြစ်ပါသည်။ လက်တွေ့စမ်းသပ်ခန်းများကို ကိုယ်တိုင် မောင်းနှင်စမ်းသပ်ကြည့်ရန် ဖိတ်ခေါ်ပါသည်။

> 📚 **တွဲဖက်စာအုပ်ဖြစ်သော _AI Infra in Depth: Quantitative Analysis and System Design_ ကိုလည်း ယခုအခါ Open Source အဖြစ် ထုတ်ဝေထားပါပြီ** — [github.com/bojieli/ai-infra-book](https://github.com/bojieli/ai-infra-book) တွင် ဖတ်ရှုနိုင်ပါသည်။
>
> မော်ဒယ်အခြေပြု အပလီကေးရှင်းကောင်းများ တည်ဆောက်ခြင်း ဆိုသည်မှာ ၎င်းတို့ လည်ပတ်နေသည့် အခြေခံအဆောက်အအုံ (Infrastructure) ကိုလည်း နားလည်သဘောပေါက်ခြင်း ဖြစ်ပါသည်။ အဆိုပါ တွဲဖက်စာအုပ်တွင် မော်ဒယ်လေ့ကျင့်ခြင်း (Training) နှင့် အဖြေထုတ်ခြင်း (Inference) နောက်ကွယ်ရှိ AI Infra များ (Parameter များနှင့် Context အခြေအနေများ တည်ရှိရာနေရာ၊ တွက်ချက်မှု လုပ်ဆောင်ပုံနှင့် Accelerator အများအပြား အတူတကွ အလုပ်လုပ်ပုံ) ကို ရှင်းလင်းဖော်ပြထားပါသည်။

> 📢 **ဗားရှင်း 2.0 နှင့် 3.0 တွင် ပြောင်းလဲသွားသော အရာများ (1.4 နှင့် နှိုင်းယှဉ်ချက်)-** ဗားရှင်း 2.0 နှင့် 3.0 တို့တွင် ယခင် အခန်း (၄) မှ “asynchronous interaction” အပိုင်းနှင့် ယခင် အခန်း (၉) မှ “multimodal Agents” ဆိုင်ရာ အကြောင်းအရာများကို ပေါင်းစည်း၍ အခန်းသစ်ဖြစ်သော အခန်း (၆) “Interaction: Expanding the Observation and Action Spaces” အဖြစ် ပြန်လည်ဖွဲ့စည်းထားပါသည်။ ယခင် အခန်း (၆) (“Evaluating Agents”)၊ အခန်း (၇) (“Model Post-Training”) နှင့် အခန်း (၈) (“Continual Evolution of Agents”) တို့သည် တစ်ခန်းစီ နောက်သို့ ရွှေ့သွားပြီး ယခုအခါ အခန်း (၇)၊ (၈) နှင့် (၉) တို့ အသီးသီး ဖြစ်လာပါသည်။
>
> ယခင် PDF အဟောင်းကို ဖတ်ရှုနေပါက [နောက်ဆုံးထွက် PDF ကို ဒေါင်းလုဒ်ရယူရန်](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-en.pdf) အကြံပြုပါသည်။ စာအုပ်မူသစ်တွင် ပြင်ဆင်ချက်များနှင့် အကြောင်းအရာ ညှိနှိုင်းမှုများစွာ ပါဝင်သောကြောင့် နောက်ဆုံးထွက်ဗားရှင်းကို အသုံးပြုပေးပါ။

| 📚 အခြေခံမှ ထုတ်လုပ်မှုအဆင့်အထိ စာသား **အခန်း ၁၀ ခန်း** | 📂 တွဲဖက်ပရောဂျက် **၉၃ ခု** (သီးခြားရပ်တည်နိုင်သော ပရောဂျက် ၇၀ ကျော်) | 🌐 **ဘာသာစကား ၁၅ မျိုး**- CN / EN / ES / ID / AR / zh-TW / RU / TA / VI / JA / TR / KO / HU / HE / PT-BR |
| :---: | :---: | :---: |

## 📖 E-Book

> 📥 **ဒေါင်းလုဒ်ရယူရန်** (အကြံပြုထားသည်၊ စာသားအပြည့်အစုံ၊ အခမဲ့နှင့် Open Source ဖြစ်သည်)။ ဤလင့်ခ်များသည် `main` branch ၏ နောက်ဆုံးထွက် တည်ဆောက်မှု (latest build) သို့ အမြဲတမ်း ညွှန်ပြထားပြီး အတည်ပြုထားသော ထုတ်ဝေမှုများကို [Releases](https://github.com/bojieli/ai-agent-book/releases) စာမျက်နှာတွင် ကြည့်ရှုနိုင်ပါသည်-
> - **တရုတ်ဘာသာ (မူရင်း)**: [PDF](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-zh-CN.pdf) · [EPUB](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-zh-CN.epub)
> - **အင်္ဂလိပ်ဘာသာ** (ကွန်မြူနတီ ဘာသာပြန်ဆိုမှု၊ [@nsdevaraj](https://github.com/nsdevaraj) နှင့် [@whanyu1212](https://github.com/whanyu1212) တို့မှ): [PDF](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-en.pdf) · [EPUB](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-en.epub)
> - **စပိန်ဘာသာ** (ကွန်မြူနတီ ဘာသာပြန်ဆိုမှု၊ [@santhreal](https://github.com/santhreal) မှ): [PDF](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-es.pdf) · [EPUB](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-es.epub)
> - **ရိုးရာတရုတ်ဘာသာ (ထိုင်ဝမ်)** (ကွန်မြူနတီ ဘာသာပြန်ဆိုမှု၊ [@tigercosmos](https://github.com/tigercosmos) မှ): [PDF](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-zh-TW.pdf) · [EPUB](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-zh-TW.epub)
> - **ရုရှားဘာသာ** (ကွန်မြူနတီ ဘာသာပြန်ဆိုမှု၊ ဤမူကို [@ilkruglov](https://github.com/ilkruglov) မှ ထိန်းသိမ်းထားပြီး ယခင်ဘာသာပြန်သူ [@ui99ru](https://github.com/ui99ru) အား ကျေးဇူးတင်ရှိပါသည်): [PDF](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-ru.pdf) · [EPUB](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-ru.epub)
> - **တမီးလ်ဘာသာ** (ကွန်မြူနတီ ဘာသာပြန်ဆိုမှု၊ [@nsdevaraj](https://github.com/nsdevaraj) မှ): [PDF](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-ta.pdf) · [EPUB](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-ta.epub)
> - **ဗီယက်နမ်ဘာသာ** (ကွန်မြူနတီ ဘာသာပြန်ဆိုမှု၊ [@toanalien](https://github.com/toanalien) မှ): [PDF](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-vi.pdf) · [EPUB](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-vi.epub)
> - **ဂျပန်ဘာသာ** (ကွန်မြူနတီ ဘာသာပြန်ဆိုမှု၊ [@eltociear](https://github.com/eltociear) မှ): [PDF](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-ja.pdf) · [EPUB](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-ja.epub)
> - **အာရပ်ဘာသာ** (ကွန်မြူနတီ ဘာသာပြန်ဆိုမှု၊ [@TheSyBuilder](https://github.com/TheSyBuilder) မှ): [PDF](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-ar.pdf) · [EPUB](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-ar.epub)
> - **တူရကီဘာသာ** (ကွန်မြူနတီ ဘာသာပြန်ဆိုမှု၊ [@memisemre](https://github.com/memisemre) မှ): [PDF](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-tr.pdf) · [EPUB](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-tr.epub)
> - **ကိုရီးယားဘာသာ** (ကွန်မြူနတီ ဘာသာပြန်ဆိုမှု၊ [@JeongJaeSoon](https://github.com/JeongJaeSoon) မှ): [PDF](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-ko.pdf) · [EPUB](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-ko.epub)
> - **မွန်ဂိုလီးယားဘာသာ** ([@ZERO1zx1](https://github.com/ZERO1zx1) ၏ ကွန်မြူနတီ ဘာသာပြန်ဆိုမှု): [PDF](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-mn.pdf) · [EPUB](https://github.com/bojieli/ai-agent-book/releases/download/latest/AI-Agents-in-Depth-mn.epub)
>
> 🌐 [အွန်လိုင်းတွင်လည်း တိုက်ရိုက်ဖတ်ရှုနိုင်ပါသည်](https://bojieli.github.io/ai-agent-book/astro/en/) — ဘာသာစကားမျိုးစုံ ပြောင်းလဲနိုင်ခြင်း၊ အခန်းများကို ခေါက်သိမ်းနိုင်ခြင်း၊ အရေးကြီးသည်များကို မှတ်သားခြင်းနှင့် မှတ်စုရေးခြင်း၊ ထို့အပြင် တွဲဖက်လက်တွေ့စမ်းသပ်ခန်းများသို့ တိုက်ရိုက်ချိတ်ဆက်ထားသော လင့်ခ်များ ပါဝင်ပါသည်။ main branch သို့ push လုပ်တိုင်း အလိုအလျောက် ပြန်လည်တည်ဆောက်ပေးပါသည်။

တရုတ်စာသား ရင်းမြစ်သည် [`book/`](../../book/) တွင် ရှိပြီး၊ အင်္ဂလိပ်/စပိန်/အာရပ်/ရိုးရာတရုတ် (ထိုင်ဝမ်)/ရုရှား/တမီးလ်/ဗီယက်နမ်/ဂျပန်/တူရကီ/ကိုရီးယား ဗားရှင်းများသည် ကွန်မြူနတီ ပံ့ပိုးမှုများ ဖြစ်ကြပြီး (တရုတ်မူရင်းထက် အနည်းငယ် နောက်ကျနိုင်ပါသည်) [`book-en/`](../../book-en/)၊ [`book-es/`](../../book-es/)၊ [`book-ar/`](../../book-ar/)၊ [`book-zhtw/`](../../book-zhtw/)၊ [`book-ru/`](../../book-ru/)၊ [`book-ta/`](../../book-ta/)၊ [`book-vi/`](../../book-vi/)၊ [`book-ja/`](../../book-ja/)၊ [`book-tr/`](../../book-tr/)၊ [`book-ko/`](../../book-ko/) တို့တွင် အသီးသီး တည်ရှိပါသည်။

<details>
<summary><b>🔧 PDF / EPUB ကို ကိုယ်တိုင် တည်ဆောက်လိုပါသလား?</b> (PDF အတွက် pandoc / xelatex / ElegantBook လိုအပ်ပါသည်)</summary>

- **EPUB**: မျှဝေအသုံးပြုသော တည်ဆောက်ရေးကိရိယာ (shared builder) ကို အသုံးပြုပါ၊ [EPUB တည်ဆောက်ပုံ ညွှန်ကြားချက်များ](../../EPUB.md) တွင် ကြည့်ရှုပါ
- **စာသား ရင်းမြစ်**: `book/introduction.md` (နိဒါန်း)၊ `book/chapter1.md` ~ `book/chapter10.md` (အခန်း ၁–၁၀)၊ `book/afterword.md` (နိဂုံးချုပ်)
- **တည်ဆောက်ခြင်း**: pandoc၊ xelatex၊ ElegantBook document class နှင့် လိုအပ်သော ဖောင့်များကို ထည့်သွင်းပြီး အောက်ပါအတိုင်း run ပါ

  ```bash
  cd book && bash build_pdf.sh
  ```

  သရုပ်ဖော်ပုံများကို `book/images/` တွင် SVG ဖိုင်များအဖြစ် သိမ်းဆည်းထားပြီး တည်ဆောက်ရာတွင် တိုက်ရိုက်အသုံးပြုပါသည်၊ စာစီစာရိုက် အသေးစိတ်အချက်အလက်များအတွက် `book/preamble.tex` နှင့် `book/*.lua` တို့တွင် ကြည့်ရှုပါ။

</details>

## 📑 အကြောင်းအရာ အကျဉ်းချုပ် (အခန်း ၁–၁၀)

ဤစာအုပ်သည် **Agent = LLM + Context + Tools** ဟူသော အဓိကဖော်မြူလာကို ဗဟိုပြု၍ အခန်း (၁၀) ခန်းဖြင့် အဆင့်ဆင့် တည်ဆောက်ထားပါသည်-

| အခန်း | ခေါင်းစဉ် | တစ်ကြောင်းတည်း အကျဉ်းချုပ် | စာသား | ကုဒ် |
| :--: | --- | --- | :--: | :--: |
| 1 | 🚀 **Agent အခြေခံသဘောတရားများ** | **Agent = LLM + Context + Tools**; Harness engineering သည် စစ်မှန်သော ယှဉ်ပြိုင်နိုင်စွမ်း အားသာချက်ဖြစ်သည် | [ဖတ်ရန်](../../book-en/chapter1.md) | [4](../../chapter1/README.en.md) |
| 2 | 🎯 **Context Engineering** | Context သည် Agent ၏ စွမ်းဆောင်ရည် အမြင့်ဆုံးအဆင့်ကို ကန့်သတ်သတ်မှတ်ပေးသည်- KV Cache၊ prompt engineering၊ Agent Skills၊ context compression | [ဖတ်ရန်](../../book-en/chapter2.md) | [9](../../chapter2/README.en.md) |
| 3 | 📚 **အသုံးပြုသူ မှတ်ဉာဏ်နှင့် အသိပညာဘဏ်များ** | Session တစ်ခုနှင့်တစ်ခုကြား အသုံးပြုသူ မှတ်ဉာဏ် + ပြင်ပအသိပညာ- user memory၊ RAG၊ structured indexes၊ knowledge graphs | [ဖတ်ရန်](../../book-en/chapter3.md) | [12](../../chapter3/README.en.md) |
| 4 | 🛠️ **ကိရိယာများ (Tools)** | Tools များသည် Agent ၏ လက်များဖြစ်သည်- MCP protocol၊ perception/execution/collaboration tools၊ event-driven async Agents၊ proactive tool discovery | [ဖတ်ရန်](../../book-en/chapter4.md) | [8](../../chapter4/README.en.md) |
| 5 | 💻 **Coding Agent နှင့် ကုဒ်ထုတ်လုပ်ခြင်း** | ကုဒ်သည် “ကိရိယာအသစ်များကို ဖန်တီးပေးသော ကိရိယာ” ဖြစ်သည်၊ ထုတ်လုပ်မှုအဆင့် (production-grade) Coding Agent အပြည့်အစုံ | [ဖတ်ရန်](../../book-en/chapter5.md) | [13](../../chapter5/README.en.md) |
| 6 | 🎙️ **အပြန်အလှန် တုံ့ပြန်မှု- Observation နှင့် Action Space များကို ချဲ့ထွင်ခြင်း** | Modality နှင့် အချိန်ကာလ နှစ်ဖက်စလုံးမှ Agent ၏ observation နှင့် action space များကို ချဲ့ထွင်ခြင်း- asynchronous နှင့် event-driven စနစ်များ၊ အသံ (voice)၊ Computer Use နှင့် robotics | [ဖတ်ရန်](../../book-en/chapter6.md) | [14](../../chapter6/README.en.md) |
| 7 | 🎯 **Agent များကို အကဲဖြတ်ခြင်း** | စွမ်းဆောင်ရည်ကို နှိုင်းယှဉ်နိုင်သော အချက်ပြမှုများအဖြစ် ပြောင်းလဲခြင်း- အကဲဖြတ်ပတ်ဝန်းကျင်များ၊ တိုင်းတာမှုစံနှုန်းများ (metrics)၊ စာရင်းအင်းဆိုင်ရာ ထင်ရှားမှု (statistical significance) နှင့် အကဲဖြတ်မှုအခြေပြု ရွေးချယ်ခြင်း | [ဖတ်ရန်](../../book-en/chapter7.md) | [13](../../chapter7/README.en.md) |
| 8 | 🧠 **မော်ဒယ် ထပ်ဆင့်လေ့ကျင့်ပေးခြင်း (Model Post-Training)** | အဆင့်သုံးဆင့် — pre-training၊ SFT နှင့် RL- မည်သည့်အချိန်တွင် SFT သို့မဟုတ် RL ကို ရွေးချယ်မည်နည်း၊ tool call များကို မော်ဒယ်အတွင်း စွဲမြဲစေခြင်းနှင့် sample efficiency | [ဖတ်ရန်](../../book-en/chapter8.md) | [19](../../chapter8/README.en.md) |
| 9 | 🔄 **Agent များ စဉ်ဆက်မပြတ် တိုးတက်ပြောင်းလဲခြင်း** | လုပ်ဆောင်မှုလမ်းကြောင်း (execution trajectories) များမှ သင်ယူမှုအချက်ပြများ ရယူပြီး အသိပညာ၊ ညွှန်ကြားချက်များ၊ ပရိုဂရမ်များနှင့် parameter များကို အဆင့်မြှင့်တင်ခြင်း | [ဖတ်ရန်](../../book-en/chapter9.md) | [9](../../chapter9/README.en.md) |
| 10 | 🤝 **Agent အများအပြား ပူးပေါင်းဆောင်ရွက်ခြင်း** | စုပေါင်းဉာဏ်ရည် > တစ်ဦးချင်း- ပူးပေါင်းဆောင်ရွက်မှု framework များ၊ context မျှဝေခြင်း/သီးခြားခွဲထားခြင်း၊ ပေါ်ထွက်လာသော “Agent Society” | [ဖတ်ရန်](../../book-en/chapter10.md) | [7](../../chapter10/README.en.md) |

> 💡 **ဖတ်ရန်** = GitHub ပေါ်တွင် အခန်းစာသား (markdown) ကို ဖတ်ရှုရန်၊ **N** = တွဲဖက်ပရောဂျက် အရေအတွက်၊ ကုဒ်များအတွက် ကလစ်နှိပ်ပါ။ ပရောဂျက် အမျိုးအစားများ (✅ Standalone / 📖 Reproduction / 🚧 Design) ကို အခန်းတစ်ခုချင်းစီ၏ README တွင် ရှင်းပြထားပါသည်။
>
> 📚 ဤစာအုပ်ကို ထိထိရောက်ရောက် မည်သို့ဖတ်ရှုမည်နည်း? **[သင်ယူမှု အကြံပြုချက်များ (Learning Suggestions)](LEARNING.md)** (အဓိက အယူအဆများ၊ သင်ယူမှုလမ်းကြောင်း၊ ခက်ခဲမှုအဆင့်များ၊ လက်တွေ့လေ့ကျင့်ရန် အကြံပြုချက်များ) တွင် ကြည့်ရှုပါ။

## 💻 တွဲဖက်လက်တွေ့စမ်းသပ်ခန်းများ မောင်းနှင်ခြင်း

အတူတကွ ပံ့ပိုးပေးထားသော ဗားရှင်းအပိုင်းအခြားမှာ **Python 3.11–3.13** ဖြစ်ပါသည်။ Repository root မှနေ၍ အခန်းအလိုက် လိုအပ်သော dependency များကို ထည့်သွင်းပါ၊ အခြားအခန်းများအတွက် `ch1` နေရာတွင် `ch2` မှ `ch10` အထိ အစားထိုးပါ-

```bash
# အကြံပြုထားသည်- ပြန်လည်ထုတ်လုပ်နိုင်သော အခန်းပတ်ဝန်းကျင်တစ်ခုအတွက် commit လုပ်ထားသော uv.lock ကို အသုံးပြုပါ
uv sync --locked --extra ch1

# uv မပါဘဲ- pip ဖြင့် pyproject.toml မှ ဖြေရှင်းထည့်သွင်းပါ
python -m pip install -e ".[ch1]"
```

မော်ဒယ်တစ်ခုကို ခေါ်ယူသည့် စမ်းသပ်ခန်းတစ်ခုကို မမောင်းနှင်မီ အထောက်အထားများ (credentials) အတွက် ထိုစမ်းသပ်ခန်း၏ README အတိုင်း လိုက်နာဆောင်ရွက်ပါ။ Root-level configuration ကို ပံ့ပိုးသော စမ်းသပ်ခန်းများသည် provider key အနည်းဆုံးတစ်ခု ထည့်သွင်းထားသည့် `.env` အဖြစ် ကူးယူထားသော `.env.example` ကို အသုံးပြုနိုင်ပြီး အချို့စမ်းသပ်ခန်းများတွင်မူ ၎င်းနှင့်ကပ်လျက်ရှိသော `.env` သို့မဟုတ် export လုပ်ထားသော environment variable များ လိုအပ်ပါသည်။ ထိုစမ်းသပ်ခန်း၏ README သို့မဟုတ် CLI တွင် ဖော်ပြထားမှသာ `--provider ollama` ဖြင့် local Ollama ကို အသုံးပြုပါ။

ထို့နောက် repository root မှနေ၍ စမ်းသပ်ခန်းတစ်ခုကို မောင်းနှင်ပါ၊ ဥပမာ-

```bash
uv run python chapter1/context/main.py
# pip ဖြင့် ထည့်သွင်းပြီးနောက် python chapter1/context/main.py ဟုလည်း မောင်းနှင်နိုင်ပါသည်
```

- [uv ထည့်သွင်းခြင်း လမ်းညွှန်](https://docs.astral.sh/uv/getting-started/installation/) တွင် ကြည့်ရှုပါ။ `pip` ကို ဆက်လက်ပံ့ပိုးပေးထားသော်လည်း lockfile ကို အသုံးပြုမည့်အစား အသစ်ပြန်လည် ဖြေရှင်းထည့်သွင်းပါသည်။
- ရှိပြီးသား စမ်းသပ်ခန်းအဆင့် `requirements.txt` ဖိုင်များကို ပြောင်းရွှေ့နေစဉ် ကာလအတွင်း (အထူးသဖြင့် သီးခြားခွဲထုတ်ထားသော ပရောဂျက်များ သို့မဟုတ် အထူးဗားရှင်း ကန့်သတ်ချက်များအတွက်) ဆက်လက်ပံ့ပိုးပေးထားပါသည်။
- `all` သည် ကျယ်ပြန့်ပြီး CPU နှင့် အဆင်ပြေသော်လည်း စမ်းသပ်ခန်းတိုင်း အားလုံးကို မဆိုလိုပါ။ `uv sync` သည် အကြိမ်တိုင်းတွင် လက်ရှိရွေးချယ်ထားသည်များကို တိကျစွာ sync လုပ်ပေးသောကြောင့် `uv sync --locked --extra ch2 --extra vllm` သို့မဟုတ် `uv sync --locked --extra ch7 --extra unsloth` ကဲ့သို့သော အထူး extra များကို command တစ်ခုတည်းတွင် ပေါင်းစပ်ထည့်သွင်းပါ၊ pip နှင့် တူညီသော command မှာ `python -m pip install -e ".[ch2,vllm]"` ဖြစ်ပါသည်။
- Browser များ၊ CUDA၊ FFmpeg၊ Ollama၊ Playwright browser များနှင့် ပြင်ပ repository များကဲ့သို့သော စနစ်ဆိုင်ရာ dependency များအတွက် စမ်းသပ်ခန်းတစ်ခုချင်းစီ၏ README အတိုင်း လိုက်နာပါ။ Vendored လုပ်ထားသော အခန်း (၈) အစိတ်အပိုင်းအချို့အတွက် Python 3.12+ လိုအပ်ပါသည်။

## 🔑 API Keys

အဆင်ပြေချောမွေ့စွာ သင်ယူနိုင်ရန်အတွက် ပလက်ဖောင်းအများအပြားမှ API key များကို လျှောက်ထားရန် အကြံပြုပါသည်။ မော်ဒယ် ရွေးချယ်မှုအတွက် [ဤလမ်းညွှန်](https://01.me/2025/07/llm-api-setup/) တွင် ကြည့်ရှုပါ။

| ပလက်ဖောင်း | လင့်ခ် | မှတ်ချက်များ | အသုံးပြုနိုင်သော Endpoint များ |
| --- | --- | --- | --- |
| **Kimi** (Moonshot) | <https://platform.moonshot.cn/> | Kimi စီးရီး၊ long context နှင့် Agent စွမ်းဆောင်ရည်များတွင် အားကောင်းသည် | တရုတ်ပြည်မကြီး |
| **Zhipu GLM** | <https://open.bigmodel.cn/> | GLM-4.6 စသည်တို့၊ တရုတ်ဘာသာစကား စွမ်းဆောင်ရည် အားကောင်းပြီး ကုန်ကျစရိတ် သက်သာသည် | တရုတ်ပြည်မကြီး |
| **Siliconflow** | <https://siliconflow.cn/> | Open-source မော်ဒယ်အမျိုးမျိုး (DeepSeek၊ Qwen စသည်)၊ တရုတ်ပြည်မကြီးမှ မြန်ဆန်စွာ အသုံးပြုနိုင်သည် | တရုတ်ပြည်မကြီး |
| **DeepSeek** | <https://platform.deepseek.com/> | တရားဝင် DeepSeek API | ကမ္ဘာတစ်ဝှမ်း + တရုတ်ပြည်မကြီး |
| **API Route** | <https://www.api-route.com/> | OpenAI-compatible API မှတစ်ဆင့် မော်ဒယ်များစွာကို အသုံးပြုနိုင်သည်၊ [လက်ရှိစာရင်း](https://www.api-route.com/pricing) မှ တိကျသော ID များဖြင့် `--provider api_route` နှင့် `API_ROUTE_API_KEY` ကို အသုံးပြုပါ | ကမ္ဘာတစ်ဝှမ်း |
| **Atlas Cloud** | <https://www.atlascloud.ai/> | OpenAI-compatible API မှတစ်ဆင့် ထုတ်လုပ်သူအများအပြားထံမှ မော်ဒယ်များကို အသုံးပြုနိုင်သည် | ကမ္ဘာတစ်ဝှမ်း |
| **Runcrate** | <https://runcrate.ai/> | OpenAI-compatible API မှတစ်ဆင့် open-weight မော်ဒယ်များ (DeepSeek၊ Qwen၊ GLM၊ Kimi စသည်) ကို အသုံးပြုနိုင်သည် | ကမ္ဘာတစ်ဝှမ်း |
| **Opper** | <https://opper.ai/> | EU အခြေစိုက် AI gateway၊ OpenAI-compatible API တစ်ခုတည်းနောက်ကွယ်တွင် ပံ့ပိုးသူ ၅၀ ကျော်ထံမှ မော်ဒယ် ၇၀၀ ကျော် ပါဝင်သည် | ကမ္ဘာတစ်ဝှမ်း |
| **MartLLM** | <https://martllm.com/> | OpenAI-compatible API မှတစ်ဆင့် ထုတ်လုပ်သူအများအပြား (DeepSeek၊ Qwen၊ GPT၊ Claude၊ Gemini စသည်) ၏ မော်ဒယ်များအတွက် key တစ်ခုတည်း၊ ကြိုတင်ငွေဖြည့် သုံးသလောက်ပေးစနစ် | ကမ္ဘာတစ်ဝှမ်း |
| **Cheaper Inference** | <https://cheaperinference.com/> | OpenAI-compatible API မှတစ်ဆင့် GPT၊ Claude၊ Gemini၊ DeepSeek၊ GLM နှင့် အခြားမော်ဒယ်များကို အသုံးပြုနိုင်သည်။ | ကမ္ဘာတစ်ဝှမ်း |
| **WorldRouter** | <https://www.worldrouter.ai/> | OpenAI-compatible API မှတစ်ဆင့် Claude၊ GPT၊ Gemini၊ DeepSeek၊ Kimi၊ GLM နှင့် အခြားမော်ဒယ်များအတွက် key တစ်ခုတည်း၊ သုံးသလောက်ပေးစနစ် | ကမ္ဘာတစ်ဝှမ်း |
| **onomeo** | <https://onomeo.com/> | OpenAI-compatible API မှတစ်ဆင့် Claude၊ GPT၊ Gemini၊ DeepSeek နှင့် အခြားမော်ဒယ်များအတွက် key တစ်ခုတည်း၊ ထို့အပြင် အခမဲ့မော်ဒယ်များ ပါဝင်သည်၊ သုံးသလောက်ပေးစနစ် | ကမ္ဘာတစ်ဝှမ်း |
| **TeamoRouter** | <https://teamorouter.com/> | OpenAI-compatible API မှတစ်ဆင့် Claude၊ GPT၊ Gemini၊ DeepSeek၊ GLM၊ Kimi၊ Qwen နှင့် အခြားမော်ဒယ်များအတွက် key တစ်ခုတည်း၊ ကြိုတင်ငွေဖြည့် သုံးသလောက်ပေးစနစ်၊ ကတ်၊ WeChat Pay၊ Alipay သို့မဟုတ် USDT ဖြင့် ပေးချေနိုင်သည် | ကမ္ဘာတစ်ဝှမ်း |
| **Straitly** | <https://straitly.ai/> | Claude၊ GPT၊ Gemini၊ Grok နှင့် DeepSeek အပါအဝင် မော်ဒယ် ၁၀၀ ကျော်အတွက် OpenAI-compatible API key တစ်ခုတည်း၊ token အလိုက် ကြိုတင်ငွေဖြည့်ပေးချေစနစ်၊ လစဉ်ကြေး မရှိပါ | ကမ္ဘာတစ်ဝှမ်း |
| **LLMTR** | <https://llmtr.com/> | ထုတ်လုပ်သူအများအပြား (Qwen၊ Mistral နှင့် အခြားမော်ဒယ်များ) အတွက် OpenAI-compatible API key တစ်ခုတည်း၊ token အလိုက် ကြိုတင်ငွေဖြည့်ပေးချေစနစ် | ကမ္ဘာတစ်ဝှမ်း |
| **Krill AI** | [www.krill-code.com](https://www.krill-code.com/register?invite=Q8D3L35725) | ကမ္ဘာလုံးဆိုင်ရာနှင့် တရုတ်ပြည်တွင်း အဓိကမော်ဒယ်များ (OpenAI၊ Claude၊ Gemini၊ Grok၊ Kimi၊ GLM၊ DeepSeek၊ Qwen၊ Minimax) ကို တစ်နေရာတည်းတွင် အသုံးပြုနိုင်သည် | ကမ္ဘာတစ်ဝှမ်း + တရုတ်ပြည်မကြီး |
| **OpenRouter** | <https://openrouter.ai/> | ကမ္ဘာလုံးဆိုင်ရာနှင့် တရုတ်ပြည်တွင်း အဓိကမော်ဒယ်များ (GPT၊ Claude၊ Gemini၊ Kimi၊ GLM၊ DeepSeek၊ Qwen စသည်) ကို တစ်နေရာတည်းတွင် အသုံးပြုနိုင်သည် | ကမ္ဘာတစ်ဝှမ်း |

## ❓ မေးလေ့ရှိသော မေးခွန်းများ (FAQ)

**မေး- PDF / EPUB ရှိပါသလား? ကိုယ်တိုင် တည်ဆောက်ရန် လိုအပ်ပါသလား?**
မလိုအပ်ပါ။ [E-Book](#-e-book) အပိုင်းတွင် ဘာသာစကား ၁၅ မျိုးအတွက် PDF / EPUB ဒေါင်းလုဒ်လင့်ခ်များကို ဖော်ပြထားပြီး ၎င်းတို့သည် `main` branch ၏ နောက်ဆုံးထွက် တည်ဆောက်မှုသို့ အမြဲတမ်း ညွှန်ပြထားပါသည်၊ [အွန်လိုင်းတွင်လည်း တိုက်ရိုက်ဖတ်ရှုနိုင်ပါသည်](https://bojieli.github.io/ai-agent-book/)။ စာသားကို ပြင်ဆင်ပြီး စာစီစာရိုက် အသစ်ပြန်လုပ်လိုမှသာ ကိုယ်တိုင် တည်ဆောက်ရန် လိုအပ်ပါသည်။

**မေး- ဤစာအုပ်ကို ဖတ်ရှုရန် မည်သည့် နောက်ခံဗဟုသုတများ လိုအပ်ပါသနည်း?**
နိဒါန်း၏ “Prerequisites” အပိုင်းတွင် ဤအချက်ကို အတိအကျ ဖော်ပြထားပါသည်- အတော်အသင့် ရှုပ်ထွေးသော Python ကုဒ်များကို ဖတ်ရှုပြင်ဆင်နိုင်ရမည်၊ ChatGPT သို့မဟုတ် Claude ကဲ့သို့သော LLM ထုတ်ကုန်များကို အသုံးပြုဖူးရမည်၊ AI coding tool အနည်းဆုံးတစ်ခု (Claude Code၊ Codex၊ Cursor စသည်) နှင့် ရင်းနှီးကျွမ်းဝင်ရမည်၊ ထို့အပြင် command line၊ Git၊ JSON နှင့် REST APIs ကဲ့သို့သော software-engineering အခြေခံများကို သိရှိထားရမည်။ Post-training အကြောင်းဖြစ်သော အခန်း (၈) မှလွဲ၍ စာအုပ်တွင် သင်္ချာ သို့မဟုတ် machine learning အနည်းငယ်သာ လိုအပ်ပါသည်။

**မေး- လေ့လာမှတ်သားစရာတွေ များပြားပြီး ဖတ်ပြီးမကြာခင် ပြန်မေ့သွားတတ်ပါတယ်။ ဘယ်လို ကြေညက်အောင် လုပ်ရမလဲ?**
စာသားကိုချည်း သက်သက် မဖတ်ပါနှင့်။ အကြံပြုလိုသော နည်းလမ်းမှာ အခန်းတစ်ခုချင်းစီ၏ စမ်းသပ်ခန်းများကို ကိုယ်တိုင် လက်တွေ့လုပ်ဆောင်ကြည့်ရန် ဖြစ်သည် — တွဲဖက်ကုဒ်များကို ဖတ်ရှုခြင်းဖြင့် မဟုတ်ဘဲ စာအုပ်ထဲမှ ဒီဇိုင်းအခြေခံမူများကို နားလည်သဘောပေါက်ပြီးနောက် coding agent တစ်ခုဖြင့် အစမှ ပြန်လည်တည်ဆောက်ခြင်း၊ ထွက်ပေါ်လာသော ရလဒ်ကို စောင့်ကြည့်ခြင်းနှင့် မျှော်လင့်ထားသလို အလုပ်မလုပ်သည့် အရာများကို debug လုပ်ခြင်းတို့ ဖြစ်ပါသည်၊ အခန်းတစ်ခုချင်းစီ၏ အဆုံးတွင် ပါရှိသော အတွေးပွားစရာ မေးခွန်းများသည်လည်း မိမိကိုယ်ကို ပြန်လည်စစ်ဆေးရန် ကောင်းမွန်သော နည်းလမ်းဖြစ်ပါသည်။ ပိုမိုစနစ်ကျသော လမ်းကြောင်းအတွက် [သင်ယူမှု အကြံပြုချက်များ (Learning Suggestions)](LEARNING.md) တွင် ကြည့်ရှုပါ။ စာဖတ်သူတစ်ဦးက ဤသို့ ကောင်းစွာ အနှစ်ချုပ်ပြောပြခဲ့ဖူးပါသည်- ပထမဦးစွာ စာအုပ်ကို ပါးပါးလေး ဖတ်ပါ၊ ထို့နောက် ထူထူထဲထဲ ဖတ်ပါ၊ ထို့နောက် တစ်ဖန် ပါးပါးလေး ပြန်ဖတ်ပါ။

**မေး- စမ်းသပ်ခန်း ကုဒ်များကို တစ်ကြောင်းချင်းစီ နားလည်ရန် လိုအပ်ပါသလား?**
မလိုအပ်ပါ။ ဤစာအုပ်ထဲရှိ တွဲဖက်ကုဒ်များ အားလုံးကို စာမူမှနေ၍ coding agent များဖြင့် ထုတ်လုပ်ထားခြင်း ဖြစ်ပြီး စာရေးသူကိုယ်တိုင်ပင် ၎င်းတို့ကို တစ်ကြောင်းချင်းစီ မဖတ်ရှုပါ။ အရေးကြီးသည်မှာ ဗိသုကာပုံစံ (architecture)၊ အဓိက အစိတ်အပိုင်းများနှင့် ဒီဇိုင်းအခြေခံမူများကို သေချာစွာ စဉ်းစားပြီးနောက် AI အား ကုဒ်ရေးခိုင်းခြင်း၊ စမ်းသပ်မှုများ မောင်းနှင်ခိုင်းခြင်းနှင့် bug များကို ပြင်ဆင်ခိုင်းခြင်းတို့ ဖြစ်သည် — လူသားက ကနဦး ဒီဇိုင်းနှင့် နောက်ဆုံး အတည်ပြုလက်ခံမှုကို ပိုင်ဆိုင်ပါသည်။

**မေး- အတွေးပွားစရာ မေးခွန်းများအတွက် ကိုးကားအဖြေများ ရှိပါသလား?**
ရှိပါသည်- [`book/reference-answers.md`](../../book/reference-answers.md) ([အွန်လိုင်း ဗားရှင်း](https://bojieli.github.io/ai-agent-book/book/reference-answers/))။ ၎င်းတို့သည် ကိုးကားရန် အဖြေများသာ ဖြစ်ပြီး တစ်ခုတည်းသော အဖြေမှန် မဟုတ်ပါ၊ မတူညီသော အမြင်တစ်ခုရှိပါက Discussions တွင် လွတ်လပ်စွာ မျှဝေနိုင်ပါသည်။

**မေး- စာအုပ်ဖတ်ပြီးနောက် မည်သည့် လက်တွေ့ပရောဂျက်ကို တည်ဆောက်နိုင်ပါသနည်း?**
Claude Code သို့မဟုတ် Codex ကဲ့သို့သော coding agent တစ်ခုကို အစမှ ပြန်လည်တည်ဆောက်ရန် အကြံပြုပါသည်- အခန်း ၁–၅ သည် အသုံးပြုနိုင်သော coding agent တစ်ခုအတွက် လုံလောက်ပါသည်၊ အခန်း ၇ နှင့် ၉ တို့က ၎င်းအတွက် အကဲဖြတ်စုစည်းမှု (evaluation set) တစ်ခု တည်ဆောက်ရန်နှင့် မအောင်မြင်သော ဖြစ်ရပ်များ (failure cases) မှတစ်ဆင့် ဆက်လက်တိုးတက်အောင် ပြုလုပ်ရန် ကူညီပေးပါသည်၊ အခန်း ၈ သည် မော်ဒယ်ကိုယ်တိုင်၏ အတွင်းပိုင်းသို့ ဝင်ရောက်လေ့လာပါသည်၊ အခန်း ၆ နှင့် ၁၀ တို့က အသံနှင့် Computer Use ကဲ့သို့သော အပြန်အလှန် တုံ့ပြန်မှု ပုံစံများအပြင် Agent အများအပြား ပူးပေါင်းဆောင်ရွက်မှုကိုပါ ထပ်ပေါင်းထည့်ပေးပါသည်။ အင်ဂျင်နီယာပိုင်း — အကဲဖြတ်ခြင်း၊ စောင့်ကြည့်လေ့လာနိုင်စွမ်း (observability)၊ ယုံကြည်စိတ်ချရမှု (reliability) — အတွက်မူ အခန်း (၇) ရှိ အကဲဖြတ်ခြင်း စမ်းသပ်ခန်းများမှ စတင်ပါ- ပထမဦးစွာ သင့်ကိုယ်ပိုင် agent အတွက် လုပ်ငန်းတာဝန် တစ်ဒါဇင်ခန့် ပါဝင်သော အကဲဖြတ်စုစည်းမှု အသေးစားတစ်ခုကို တည်ဆောက်ပြီးနောက် မအောင်မြင်သော ဖြစ်ရပ်များအပေါ် အခြေခံ၍ အဆင့်ဆင့် ပြန်လည်ပြင်ဆင်ပါ။

**မေး- မေးခွန်းများ မေးမြန်းရန်နှင့် ဆွေးနွေးရန် မည်သည့်နေရာသို့ သွားရမည်နည်း?**
- စာသားပါ အမှားအယွင်းများ၊ စမ်းသပ်ခန်း bug များ၊ ဘာသာပြန် အမှားအယွင်းများ- အခန်း၊ အပိုင်းနှင့် မူရင်းဝါကျတို့ကို ဖော်ပြ၍ [Issue](https://github.com/bojieli/ai-agent-book/issues) တစ်ခု ဖွင့်ပါ။
- စာဖတ်ရှုမှုဆိုင်ရာ မေးခွန်းများ၊ အတွေးပွားစရာ မေးခွန်းများ ဆွေးနွေးခြင်း၊ အတွေ့အကြုံ မျှဝေခြင်း၊ အရင်းအမြစ် အကြံပြုခြင်း- ကျေးဇူးပြု၍ [GitHub Discussions](https://github.com/bojieli/ai-agent-book/discussions) ကို အသုံးပြုပါ။

**မေး- အမှားတစ်ခု တွေ့ရှိထားပြီး ပြင်ဆင်လိုပါသည်။ ဘာလုပ်သင့်ပါသလဲ?**
Pull Request များကို ကြိုဆိုပါသည်။ [`book/`](../../book/) ရှိ တရုတ်ဘာသာ မူရင်းသည် အဓိက ရင်းမြစ် (source of truth) ဖြစ်ပြီး အခြားဘာသာစကားများကို ၎င်းမှ ထပ်တူညှိယူပါသည်- စာသားကို ပြောင်းလဲသည့်အခါ တရုတ်ဘာသာ ဗားရှင်းကိုသာ ပြင်ဆင်ပြီး PR တွင် ထိုသို့ ဖော်ပြပေးပါ၊ merge လုပ်ပြီးနောက် ဘာသာပြန်များကို အတူတကွ ထပ်တူညှိပေးပါမည်။ အသေးစိတ်အတွက် [ပံ့ပိုးပါဝင်ခြင်း (Contributing)](#-contributing) တွင် ကြည့်ရှုပါ။

## 💎 ပံ့ပိုးကူညီသူများ (Sponsors)

ဤပရောဂျက်ကို ပံ့ပိုးကူညီပေးသော **Krill AI** အား ကျေးဇူးတင်ရှိပါသည်! Krill သည် GPT / Claude / Gemini နှင့် တရုတ်မော်ဒယ်များစွာအတွက် တရားဝင်၊ တည်ငြိမ်ပြီး အလွန်မြန်ဆန်သော API relay ကို ပေးဆောင်ထားကာ လုပ်ငန်းသုံးအဆင့် စိတ်ကြိုက်ပြင်ဆင်နိုင်မှု၊ ငွေတောင်းခံလွှာ ထုတ်ပေးမှုနှင့် ၇×၁၆ နာရီ သီးသန့်နည်းပညာ ပံ့ပိုးမှုတို့အပြင် ပထမဆုံး token ထွက်ပေါ်ချိန် (time to first token) အလွန်မြန်ဆန်စေရန် အထူးပြုပြင်ထားသော WebSocket ချိတ်ဆက်မှုကိုပါ ပေးစွမ်းပါသည်။

Krill သည် ဤစာအုပ်ကို ဖတ်ရှုသူများအတွက် အထူးအခွင့်အရေးတစ်ခု ပေးအပ်ထားပါသည်- [ဤလင့်ခ်](https://www.krill-code.com/register?invite=Q8D3L35725) မှတစ်ဆင့် စာရင်းသွင်းပြီး ငွေဖြည့်သွင်းသည့်အခါ ပရိုမိုကုဒ် "ai-agent-book" ကို ရိုက်ထည့်ပါက သင်၏ ပထမဆုံး Codex plan အတွက် ၂၃% လျှော့ဈေး ရရှိမည်ဖြစ်ပါသည်!

> 🧪 စမ်းသပ်ခန်း လုပ်ဆောင်မှု အခြေအနေ၊ အထောက်အထားနှင့် ကျန်ရှိနေသော အဆင့်များကို [`EXPERIMENT_STATUS.md`](../EXPERIMENT_STATUS.md) တွင် သီးခြား ခြေရာခံမှတ်တမ်းတင်ထားပါသည်၊ source code ကို clone လုပ်ခြင်း သို့မဟုတ် ထည့်သွင်းခြင်းသည် ပြီးမြောက်အောင်မြင်မှုကို အတည်ပြုခြင်း မဟုတ်ပါ။

## 📦 နောက်ဆက်တွဲ · ပြင်ပ Repository များ ရယူခြင်း

အခန်း (၆)၊ (၇)၊ (၉)၊ (၁၀) တို့ရှိ benchmark များ၊ လေ့ကျင့်ရေး framework များနှင့် စက်ရုပ်ပလက်ဖောင်းများအတွက် ပြင်ပ repo ၂၃ ခုကို (ဖိုင်အရွယ်အစားနှင့် လိုင်စင်ဆိုင်ရာ ကန့်သတ်ချက်များကြောင့်) **တစ်ပါတည်း ထည့်သွင်းထားခြင်း မရှိပါ** သဖြင့် သက်ဆိုင်ရာ directory များအတွင်းသို့ clone လုပ်၍ ထည့်သွင်းရပါမည်။

### တစ်ကြိမ်တည်းဖြင့် Clone လုပ်ရန် Script

<details>
<summary><b>🔧 Clone command များကို ချဲ့ကြည့်ရန်</b> (ပြင်ပ repo ၂၃ ခု)</summary>

```bash
# Chapter 6 · Evaluation Benchmarks
git clone https://github.com/google-research/android_world.git         chapter6/android_world
git clone https://huggingface.co/datasets/gaia-benchmark/GAIA          chapter6/GAIA
git clone https://github.com/xlang-ai/OSWorld.git                      chapter6/OSWorld
git clone https://github.com/SWE-bench/SWE-bench.git                   chapter6/SWE-bench
git clone https://github.com/sierra-research/tau2-bench.git            chapter6/tau2-bench
git clone https://github.com/laude-institute/terminal-bench.git        chapter6/terminal-bench

# Chapter 7 · Training Frameworks (bojieli/* are book-adapted forks)
git clone https://github.com/bojieli/minimind.git                      chapter7/MiniMind-pretrain/minimind      # Exp 7-3 train LLM from scratch
git clone https://github.com/bojieli/minimind-v.git                    chapter7/MiniMind-pretrain/minimind-v    # Exp 7-4 train VLM from scratch (projection layer)
git clone https://github.com/bojieli/AdaptThink.git                    chapter7/AdaptThink-original
git clone https://github.com/bojieli/AWorld.git                        chapter7/AWorld
git clone https://github.com/bojieli/SFTvsRL.git                       chapter7/SFTvsRL
git clone https://github.com/bojieli/verl.git                          chapter7/verl
git clone https://github.com/bojieli/SandboxFusion.git chapter7/SandboxFusion && git -C chapter7/SandboxFusion fetch origin 4a0d573ebd64c98234c190a9d1d49e4276199a0c && git -C chapter7/SandboxFusion checkout --detach 4a0d573ebd64c98234c190a9d1d49e4276199a0c && test "$(git -C chapter7/SandboxFusion rev-parse HEAD)" = "4a0d573ebd64c98234c190a9d1d49e4276199a0c"  # Exp 7-15 code sandbox
git clone https://github.com/thinking-machines-lab/tinker-cookbook.git chapter7/tinker-cookbook
git clone https://github.com/19PINE-AI/rlvp.git                        chapter7/RLVP/rlvp                       # Exp 7-14 RLVP paper code
git clone https://github.com/PRIME-RL/SimpleVLA-RL.git                 chapter7/SimpleVLA-RL/SimpleVLA-RL       # Exp 7-13 vision-language-action RL

# Chapter 9 · Browser Automation & Claude Examples
git clone https://github.com/browser-use/browser-use.git               chapter9/browser-use
git clone https://github.com/anthropics/claude-quickstarts.git         chapter9/claude-quickstarts
git clone https://github.com/Vector-Wangel/XLeRobot.git chapter9/XLeRobot && git -C chapter9/XLeRobot fetch origin 3d14695e40c9c68229c0aacffca6053c75cd3eb6 && git -C chapter9/XLeRobot checkout --detach 3d14695e40c9c68229c0aacffca6053c75cd3eb6 && test "$(git -C chapter9/XLeRobot rev-parse HEAD)" = "3d14695e40c9c68229c0aacffca6053c75cd3eb6"  # Exp 9-7/9-9 shared
git clone https://github.com/Grigorij-Dudnik/RoboCrew.git chapter9/RoboCrew && git -C chapter9/RoboCrew fetch origin c749148f29bd14e61347f9fc3530c343fff0d994 && git -C chapter9/RoboCrew checkout --detach c749148f29bd14e61347f9fc3530c343fff0d994 && test "$(git -C chapter9/RoboCrew rev-parse HEAD)" = "c749148f29bd14e61347f9fc3530c343fff0d994"  # Exp 9-8/9-9; RoboCrew v0.3.1
git clone https://github.com/StoneT2000/lerobot-sim2real.git chapter9/lerobot-sim2real && git -C chapter9/lerobot-sim2real fetch origin 87d6c1d969f6e0ca4dc5697940804e231118a63a && git -C chapter9/lerobot-sim2real checkout --detach 87d6c1d969f6e0ca4dc5697940804e231118a63a && test "$(git -C chapter9/lerobot-sim2real rev-parse HEAD)" = "87d6c1d969f6e0ca4dc5697940804e231118a63a"  # Exp 9-11

# Chapter 10 · Dual-Agent Architecture (now independent TalkAct project) + Stanford AI Town
git clone https://github.com/19PINE-AI/TalkAct.git                     chapter10/use-computer-while-calling
git clone https://github.com/joonspk-research/generative_agents.git    chapter10/generative_agents             # Exp 10-5 Stanford AI Town
```

> ပရောဂျက် README တစ်ခုတွင် သတ်မှတ်ထားသော commit တစ်ခုကို ဖော်ပြထားပါက ပြန်လည်ထုတ်လုပ်နိုင်မှု (reproducibility) အတွက် ထိုဗားရှင်းသို့ `git checkout` လုပ်ပါ။ အခန်း (၁၀) ၏ `use-computer-while-calling` သည် ယခုအခါ သီးခြားထိန်းသိမ်းထားသော [19PINE-AI/TalkAct](https://github.com/19PINE-AI/TalkAct) အဖြစ် ပြောင်းလဲတိုးတက်လာပြီ ဖြစ်သည်၊ ဤ repo တွင် ထို directory ကို တစ်ပါတည်း ထည့်သွင်းထားခြင်း မရှိပါ — ၎င်းကို ရယူရန် အထက်ပါ clone command ကို အသုံးပြုပါ။

</details>

## 🤝 ပံ့ပိုးပါဝင်ခြင်း (Contributing)

စာအုပ်နှင့် တွဲဖက်ကုဒ်များသည် အပြည့်အဝ Open Source ဖြစ်ပါသည်။ Pull Request များကို အထူးကြိုဆိုပါသည်-

| အမျိုးအစား | မှတ်ချက်များ |
| --- | --- |
| 📝 **စာအုပ် အကြောင်းအရာ** | အမှားပြင်ဆင်ချက်များ၊ ထပ်တိုးဖြည့်စွက်ချက်များ၊ ပိုမိုရှင်းလင်းသော အသုံးအနှုန်းများ သို့မဟုတ် တိုးတက်မှုအသစ်များ (`book/chapter*.md` ရှိ စာသားများ) |
| 🐛 **ကုဒ် တိုးတက်ကောင်းမွန်မှုများနှင့် bug ပြင်ဆင်ချက်များ** | တွဲဖက်ပရောဂျက်များကို ပိုမိုခိုင်မာစေခြင်း၊ အသုံးပြုရလွယ်ကူစေခြင်းနှင့် ထုတ်လုပ်မှုအဆင့် အသင့်ဖြစ်စေခြင်း |
| 🧪 **လက်တွေ့လေ့ကျင့်ခန်း ပရောဂျက်အသစ်များ** | စမ်းသပ်ခန်းများအတွက် ပိုမိုကောင်းမွန်သော အကောင်အထည်ဖော်မှုများ ထည့်သွင်းခြင်း/အစားထိုးခြင်း သို့မဟုတ် ဥပမာအသစ်များ ပံ့ပိုးပေးခြင်း |
| 🎨 **သရုပ်ဖော်ပုံ ဒီဇိုင်း** | `book/images/` အောက်တွင် စစ်ဆေးထည့်သွင်းထားသော SVG ဇယားပုံများကို တိုက်ရိုက် အဆင့်မြှင့်တင်ခြင်း |
| 🌐 **ဘာသာပြန်အသစ်များ** | အခြားဘာသာစကားများသို့ ဘာသာပြန်ဆိုခြင်းများကို ကြိုဆိုပါသည်၊ ကိုးကားရန်အတွက် အင်္ဂလိပ် (`book-en/`)၊ အာရပ် (`book-ar/`)၊ ရိုးရာတရုတ်/ထိုင်ဝမ် (`book-zhtw/`)၊ ရုရှား (`book-ru/`)၊ တမီးလ် (`book-ta/`)၊ ဗီယက်နမ် (`book-vi/`)၊ ဂျပန် (`book-ja/`)၊ တူရကီ (`book-tr/`) နှင့် ကိုရီးယား (`book-ko/`) တို့တွင် ကြည့်ရှုပါ |

တင်သွင်းခြင်း (submitting) မပြုလုပ်မီ ပြန်လည်ထုတ်လုပ်နိုင်မှုကို အတည်ပြုရန် သက်ဆိုင်ရာ စမ်းသပ်ခန်းများကို မောင်းနှင်စစ်ဆေးပေးပါ၊ အကြံဉာဏ်များကို ဦးစွာ ဆွေးနွေးရန် issue တစ်ခု လွတ်လပ်စွာ ဖွင့်နိုင်ပါသည်။

## 📄 လိုင်စင် (License)

ဤပရောဂျက်ကို [Apache License 2.0](../../LICENSE) အောက်တွင် လိုင်စင်ချထားပါသည်။ အသေးစိတ်အတွက် [`LICENSE`](../../LICENSE) ဖိုင်တွင် ကြည့်ရှုပါ။ အချို့သော ပရောဂျက်ခွဲ (sub-projects) များတွင် ၎င်းတို့၏ ကိုယ်ပိုင်လိုင်စင် အချက်အလက်များ ပါဝင်နိုင်ပါသည်၊ အသေးစိတ်အတွက် သက်ဆိုင်ရာ ပရောဂျက်ခွဲကို ကိုးကားပါ။

## ⭐ Star History

<a href="https://star-history.com/#bojieli/ai-agent-book&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/star-history-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/star-history-light.png" />
    <img alt="Star History Chart" src="../../assets/star-history-light.png" width="100%" />
  </picture>
</a>

<sub>[`scripts/gen_star_history.py`](../../scripts/gen_star_history.py) ဖြင့် ထုတ်လုပ်ထားပြီး [GitHub Actions](../../.github/workflows/star-history.yml) ဖြင့် နေ့စဉ် အဆင့်မြှင့်တင်ပါသည် · တိုက်ရိုက်ဒေတာများအတွက် ပုံကို ကလစ်နှိပ်ပါ</sub>