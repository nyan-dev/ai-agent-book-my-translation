# AI Agent နက်နက်နဲနဲ လေ့လာခြင်း- ဒီဇိုင်းအခြေခံမူများနှင့် အင်ဂျင်နီယာ လက်တွေ့အသုံးချမှု

[![Stars](https://img.shields.io/github/stars/bojieli/ai-agent-book?style=social)](https://github.com/bojieli/ai-agent-book) [![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](../LICENSE) [![Languages](https://img.shields.io/badge/translations-16%2B%20languages-informational.svg)](#-အခန်းများ-အကျဉ်းချုပ်-အခန်း-၁၁၀)

**[中文](../README.md) · [English](../docs/en/README.md) · မြန်မာ (Burmese) ← လက်ရှိစာမျက်နှာ**

> 🇲🇲 **မြန်မာဘာသာပြန် မှတ်ချက် (Community Translation):** ဤဘာသာပြန်မူသည် မူရင်းစာရေးသူ Li Bojie ([@bojieli](https://github.com/bojieli)) ၏ *《深入理解AI Agent：设计原理与工程实践》 (AI Agents in Depth: Design Principles and Engineering Practice)* v3.0 စာအုပ်ကို မြန်မာဘာသာသို့ ပြန်ဆိုထားခြင်း ဖြစ်ပါသည်။ ဘာသာပြန် ဝေါဟာရများအတွက် [GLOSSARY.md](GLOSSARY.md) တွင် ကြည့်ရှုနိုင်ပါသည်။

> 🌐 မူရင်းစာအုပ်ကို [အွန်လိုင်းတွင် တိုက်ရိုက်ဖတ်ရှုနိုင်သလို](https://bojieli.github.io/ai-agent-book/astro/en/) (ဘာသာစကား ပြောင်းလဲနိုင်ခြင်း၊ အခန်းများ ခေါက်သိမ်းနိုင်ခြင်း၊ မှတ်စုရေးနိုင်ခြင်းတို့ ပါဝင်သည်) PDF / EPUB ဖိုင်များကိုလည်း [Releases](https://github.com/bojieli/ai-agent-book/releases) စာမျက်နှာမှ အခမဲ့ ဒေါင်းလုဒ်ရယူနိုင်ပါသည်။

**Agent = LLM + Context + Tools** — ဤစာအုပ်သည် အဆိုပါ အခြေခံဖော်မြူလာပေါ်တွင် အခြေခံ၍ အခန်း (၁၀) ခန်းဖြင့် AI Agent များ၏ ဒီဇိုင်းသဘောတရားများမှသည် လက်တွေ့ထုတ်လုပ်မှုဆိုင်ရာ အင်ဂျင်နီယာပညာ (Engineering Practice) အထိ အဆင့်ဆင့် ရှင်းလင်းတင်ပြထားပါသည်။ စာအုပ်စာသား အပြည့်အစုံ၊ သရုပ်ဖော်ပုံများနှင့် **တွဲဖက်လက်တွေ့စမ်းသပ်ခန်း (Experiments) ၁၁၁ ခု** အားလုံးကို Open Source အဖြစ် အခမဲ့ ဖွင့်လှစ်ပေးထားပါသည်။

> 📚 **တွဲဖက်စာအုပ်ဖြစ်သော _AI Infra in Depth: Quantitative Analysis and System Design_ ကိုလည်း Open Source အဖြစ် ထုတ်ဝေထားပါပြီ** — [github.com/bojieli/ai-infra-book](https://github.com/bojieli/ai-infra-book) တွင် ဖတ်ရှုနိုင်ပါသည်။
>
> မော်ဒယ်အခြေပြု အပလီကေးရှင်းကောင်းများ တည်ဆောက်နိုင်ရန် ၎င်းတို့ လည်ပတ်နေသည့် အခြေခံအဆောက်အအုံ (Infrastructure) ကိုလည်း နားလည်ရန် လိုအပ်ပါသည်။ ထိုတွဲဖက်စာအုပ်တွင် မော်ဒယ်လေ့ကျင့်ခြင်း (Training) နှင့် အဖြေထုတ်ခြင်း (Inference) နောက်ကွယ်ရှိ AI Infra များ (Parameter နှင့် Context အခြေအနေများ သိမ်းဆည်းပုံ၊ တွက်ချက်မှု လုပ်ဆောင်ပုံနှင့် Accelerator အများအပြား ပူးပေါင်းအလုပ်လုပ်ပုံ) ကို ဆွေးနွေးထားပါသည်။

> 📢 **ဗားရှင်း 2.0 နှင့် 3.0 ပြောင်းလဲမှုများ (1.4 နှင့် နှိုင်းယှဉ်ချက်):**
> * ဗားရှင်း 2.0 နှင့် 3.0 တွင် ယခင် အခန်း (၄) မှ "Asynchronous Interaction" အပိုင်းနှင့် ယခင် အခန်း (၉) မှ "Multimodal Agent" အကြောင်းအရာတို့ကို ပေါင်းစည်း၍ **အခန်း (၆) "အပြန်အလှန် တုံ့ပြန်မှု- Observation Space နှင့် Action Space ကို ချဲ့ထွင်ခြင်း"** အဖြစ် ပြန်လည်ဖွဲ့စည်းထားပါသည်။ ယခင် အခန်း (၆)၊ (၇)၊ (၈) တို့သည် ယခု အခန်း (၇)၊ (၈)၊ (၉) အဖြစ် တစ်ခန်းစီ နောက်သို့ ရွှေ့သွားပါသည်။
> * **ဗားရှင်း 3.0** တွင် အခန်း (၁၀) ခန်း ဖွဲ့စည်းပုံကို ဆက်လက်ထားရှိသော်လည်း အခန်းငယ်တိုင်းနီးပါးကို အသစ်ပြန်လည်ရေးသားထားပြီး နည်းပညာအချက်အလက်များ၊ စမ်းသပ်မှုမှတ်တမ်းများကို ပြန်လည်စစ်ဆေးထားကာ သရုပ်ဖော်ပုံ ၁၁၅ ပုံကို အသစ်ပြန်လည်ရေးဆွဲထားပါသည်။

| 📚 **အခန်း (၁၀) ခန်း** — အခြေခံမှ လက်တွေ့ထုတ်လုပ်မှုအဆင့်အထိ | 📂 **လက်တွေ့စမ်းသပ်ခန်း ၁၁၁ ခု** (Local ပရောဂျက်များ ပါဝင်သည်) | 🌐 **ဘာသာစကား ၁၆ မျိုးကျော်** ဖြင့် ဘာသာပြန်ဆိုထားသည် |
| :---: | :---: | :---: |

---

## 📑 အခန်းများ အကျဉ်းချုပ် (အခန်း ၁–၁၀)

ဤစာအုပ်သည် **Agent = LLM + Context + Tools** ဟူသော အဓိကဖော်မြူလာကို ဗဟိုပြု၍ အခန်း (၁၀) ခန်းဖြင့် အဆင့်ဆင့် တည်ဆောက်ထားပါသည်-

| အခန်း | ခေါင်းစဉ် | အဓိက အနှစ်ချုပ် | စာသား | ကုဒ် |
| :--: | --- | --- | :--: | :--: |
| - | 📖 **နိဒါန်း (Introduction)** | စာအုပ်၏ ရည်ရွယ်ချက်၊ ဖွဲ့စည်းပုံနှင့် AI Agent ခေတ်သစ် မိတ်ဆက် | [ဖတ်ရန်](introduction.md) | - |
| 1 | 🚀 **AI Agent အခြေခံသဘောတရားများ (Agent Fundamentals)** | **Agent = LLM + Context + Tools**; Harness Engineering သည်သာ အဓိက ယှဉ်ပြိုင်နိုင်စွမ်း ဖြစ်သည် | [ဖတ်ရန်](chapter1.md) | [4](../chapter1/README.en.md) |
| 2 | 🎯 **Context Engineering** | Context သည် Agent ၏ စွမ်းဆောင်ရည် အမြင့်ဆုံးအဆင့်ကို သတ်မှတ်ပေးသည်- KV Cache, Prompt Engineering, Agent Skills, Context Compression | [ဖတ်ရန်](chapter2.md) | [9](../chapter2/README.en.md) |
| 3 | 📚 **အသုံးပြုသူ မှတ်ဉာဏ်နှင့် အသိပညာဘဏ်များ (User Memory & Knowledge Bases)** | Session တစ်ခုနှင့်တစ်ခုကြား အသုံးပြုသူကို မှတ်မိစေခြင်းနှင့် ပြင်ပအသိပညာ ချိတ်ဆက်ခြင်း- User Memory, RAG, Structured Indexes, Knowledge Graphs | [ဖတ်ရန်](chapter3.md) | [12](../chapter3/README.en.md) |
| 4 | 🛠️ **ကိရိယာများ (Tools)** | Tools များသည် Agent ၏ လက်များဖြစ်သည်- MCP Protocol, Perception/Execution/Collaboration Tools, Event-driven Async Agents, Proactive Tool Discovery | [ဖတ်ရန်](chapter4.md) | [8](../chapter4/README.en.md) |
| 5 | 💻 **Coding Agent နှင့် ကုဒ်ထုတ်လုပ်ခြင်း (Coding Agent & Code Generation)** | ကုဒ်သည် "ကိရိယာအသစ်များကို ဖန်တီးနိုင်သော ကိရိယာ" ဖြစ်သည်- ထုတ်လုပ်မှုအဆင့် (Production-grade) Coding Agent တည်ဆောက်ပုံ အပြည့်အစုံ | [ဖတ်ရန်](chapter5.md) | [13](../chapter5/README.en.md) |
| 6 | 🎙️ **အပြန်အလှန် တုံ့ပြန်မှု- Observation နှင့် Action Space ကို ချဲ့ထွင်ခြင်း** | Modality နှင့် အချိန်ကာလ နှစ်ဖက်စလုံးမှ Agent ၏ လေ့လာနိုင်စွမ်းနှင့် လုပ်ဆောင်နိုင်စွမ်းကို ချဲ့ထွင်ခြင်း- Async & Event-driven စနစ်များ၊ အသံ (Voice)၊ Computer Use နှင့် Robotics | [ဖတ်ရန်](chapter6.md) | [14](../chapter6/README.en.md) |
| 7 | 🎯 **Agent များကို အကဲဖြတ်ခြင်း (Evaluating Agents)** | စွမ်းဆောင်ရည်ကို နှိုင်းယှဉ်နိုင်သော အချက်ပြမှုများအဖြစ် ပြောင်းလဲခြင်း- အကဲဖြတ်ပတ်ဝန်းကျင်များ၊ တိုင်းတာမှုစံနှုန်းများ (Metrics)၊ စာရင်းအင်းဆိုင်ရာ ထင်ရှားမှုနှင့် အကဲဖြတ်မှုအခြေပြု ရွေးချယ်ခြင်း | [ဖတ်ရန်](chapter7.md) | [13](../chapter7/README.en.md) |
| 8 | 🧠 **မော်ဒယ် ထပ်ဆင့်လေ့ကျင့်ပေးခြင်း (Model Post-Training)** | အဆင့် (၃) ဆင့် — Pre-training, SFT နှင့် RL- မည်သည့်အချိန်တွင် SFT သို့မဟုတ် RL ကို ရွေးချယ်မည်နည်း၊ Tool Call များကို မော်ဒယ်အတွင်း စွဲမြဲစေခြင်းနှင့် Sample Efficiency | [ဖတ်ရန်](chapter8.md) | [19](../chapter8/README.en.md) |
| 9 | 🔄 **Agent များ စဉ်ဆက်မပြတ် တိုးတက်ပြောင်းလဲခြင်း (Continual Evolution of Agents)** | လုပ်ဆောင်မှုလမ်းကြောင်း (Execution Trajectories) များမှ သင်ယူမှုအချက်ပြများ ရယူပြီး အသိပညာ၊ ညွှန်ကြားချက်၊ ပရိုဂရမ်နှင့် Parameter များကို အဆင့်မြှင့်တင်ခြင်း | [ဖတ်ရန်](chapter9.md) | [9](../chapter9/README.en.md) |
| 10 | 🤝 **Agent အများအပြား ပူးပေါင်းဆောင်ရွက်ခြင်း (Multi-Agent Collaboration)** | စုပေါင်းဉာဏ်ရည်သည် တစ်ဦးချင်းထက် သာလွန်သည်- ပူးပေါင်းဆောင်ရွက်မှု Framework များ၊ Context မျှဝေခြင်း/သီးခြားခွဲထားခြင်းနှင့် ပေါ်ထွက်လာသော "Agent Society" | [ဖတ်ရန်](chapter10.md) | [7](../chapter10/README.en.md) |
| - | 📝 **နိဂုံးချုပ် (Afterword)** | စာအုပ်နိဂုံးချုပ်နှင့် ဗားရှင်း 3.0 အဓိက ပြင်ဆင်ချက်များ | [ဖတ်ရန်](afterword.md) | - |

> 💡 **ဖတ်ရန်** = GitHub ပေါ်တွင် စာအုပ်အခန်းစာသား (Markdown) ကို တိုက်ရိုက်ဖတ်ရှုရန်။ **ကုဒ် (N)** = တွဲဖက်လက်တွေ့စမ်းသပ်ခန်း အရေအတွက် (ကလစ်နှိပ်၍ ကုဒ်များကို ကြည့်ရှုနိုင်သည်)။

---

## 💻 တွဲဖက်လက်တွေ့စမ်းသပ်ခန်းများ (Companion Experiments) လက်တွေ့စမ်းသပ်နည်း

စမ်းသပ်ခန်းအားလုံးအတွက် **Python 3.11–3.13** ကို အသုံးပြုနိုင်ပါသည်။ Repository ၏ အဓိကဖိုလ်ဒါ (Root Directory) မှနေ၍ အခန်းအလိုက် လိုအပ်သော Package များကို ထည့်သွင်းပါ (အခြားအခန်းများအတွက် `ch1` နေရာတွင် `ch2` မှ `ch10` အထိ အစားထိုးပါ)-

```bash
# အကြံပြုနည်းလမ်း- uv.lock ကို အသုံးပြု၍ တိကျသော ပတ်ဝန်းကျင် တည်ဆောက်ခြင်း
uv sync --locked --extra ch1

# uv မရှိပါက pip ဖြင့် ထည့်သွင်းခြင်း
python -m pip install -e ".[ch1]"

