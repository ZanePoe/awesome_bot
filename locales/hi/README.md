🌐 [English](../../README.md) · [简体中文](../zh/README.md) · [Español](../es/README.md) · **हिन्दी** · [Français](../fr/README.md)

# awesome_bot

**प्रैएक्टिव Agent, पर्सनल Bot, Harness एक्सटेंशन और संबंधित शोध-पत्रों की चुनिंदा निर्देशिका (अंग्रेज़ी डिफ़ॉल्ट, साथ में चीनी, स्पेनिश, हिन्दी और फ़्रेंच संस्करण)।**

क्यूरेटेड प्रैएक्टिव एजेंट, व्यक्तिगत बॉट, harness एक्सटेंशन, computer-use घटक और शोध-पत्र — प्रमाण-लिंक वाले विवरण और दोबारा चलायी जा सकने वाली GitHub मेंटेनेंस रैंकिंग के साथ।

यहाँ वे Agent शामिल हैं जो उपयोगकर्ता की कोई नई संदेश न आने पर भी समय, वातावरण परिवर्तन, निरंतर लक्ष्य या स्मृति के आधार पर उपयोगी काम स्वयं आरंभ करते हैं, टूल्स से डिजिटल वातावरण से जुड़ते हैं और उचित समय पर मनुष्य को सूचना देते हैं। चुप रह पाना, रुकना या मनुष्य के निर्णय का इंतज़ार करना भी प्रैएक्टिवनेस का हिस्सा है।

यह सूची पूर्ण उत्पाद, मौजूदा Agent को प्रैएक्टिव असिस्टेंट बनाने वाले एक्सटेंशन और आवश्यक निष्पादन घटक तीनों एकत्र करती है। **शेड्यूल निष्पादन, कंटेक्स्ट-आधारित प्रैएक्टिव निर्णय और कंप्यूटर संचालन अलग-अलग क्षमताएँ हैं — एक-दूसरे का स्थान नहीं लेतीं।**

[श्रेणियाँ](#श्रेणियाँ) · [शोध-पत्र](#शोध-पत्र) · [रैंकिंग दृश्य](docs/rankings.md) · [एक्सटेंशन रास्ता](docs/harness-guide.md) · [खोज प्रक्रिया](docs/research.md) · [योगदान](CONTRIBUTING.md)

```mermaid
flowchart LR
    T[शेड्यूल / इवेंट / निरंतर लक्ष्य] --> D[स्मृति के साथ कदम उठाने का निर्णय]
    D --> A[टूल निष्पादन: कंप्यूटर / ब्राउज़र / API]
    A --> O[परिणाम देखना और स्थिति अपडेट]
    O --> D
    D --> H[सूचना / प्रश्न / मौन]
```

यह काम-परिभाषा इस निर्देशिका द्वारा अपनाई गई है, यह सभी परियोजनाओं की एक जैसी वास्तविक आर्किटेक्चर का दावा नहीं है। पहला संस्करण एक चुनी हुई शुरुआत है; छूटी चीज़ों की पूर्ति स्वागतयोग्य है, यह सभी परियोजनाओं की खोज-पूर्णता नहीं दाखल करता।



## श्रेणी पर जाएँ

[सदैव-चालू व्यक्तिगत असिस्टेंट और हल्के रनटाइम](#सदैव-चालू-व्यक्तिगत-असिस्टेंट-और-हल्के-रनटाइम) · [वर्कस्पेस और कंटेक्स्ट असिस्टेंट](#वर्कस्पेस-और-कंटेक्स्ट-असिस्टेंट) · [प्रैएक्टिव प्लगइन और शेड्यूलिंग एक्सटेंशन](#प्रैएक्टिव-प्लगइन-और-शेड्यूलिंग-एक्सटेंशन) · [एक्सटेंसिबल Harness और निरंतर संचालन आधार](#एक्सटेंसिबल-harness-और-निरंतर-संचालन-आधार) · [कंप्यूटर और ब्राउज़र कंट्रोल घटक](#कंप्यूटर-और-ब्राउज़र-कंट्रोल-घटक) · [रिसर्च इम्प्लीमेंटेशन और इवैल्यूएशन कोड](#रिसर्च-इम्प्लीमेंटेशन-और-इवैल्यूएशन-कोड) · [ऐतिहासिक और माइग्रेशन प्रोजेक्ट](#ऐतिहासिक-और-माइग्रेशन-प्रोजेक्ट)

**शोध-पत्र** · [परिभाषाएँ, तंत्र और बुनियादी शोध](#परिभाषाएँ-तंत्र-और-बुनियादी-शोध) · [पर्सनल Agent सिस्टम](#पर्सनल-agent-सिस्टम) · [दीर्घकालिक स्मृति और संभावित आवश्यकताएँ](#दीर्घकालिक-स्मृति-और-संभावित-आवश्यकताएँ) · [प्रैएक्टिवनेस इवैल्यूएशन बेंचमार्क](#प्रैएक्टिवनेस-इवैल्यूएशन-बेंचमार्क) · [कंप्यूटर संचालन और पर्सनलाइज़्ड एक्ज़ीक्यूशन](#कंप्यूटर-संचालन-और-पर्सनलाइज़्ड-एक्ज़ीक्यूशन) · [लंबे संचालन और रिलायबिलिटी शोध](#लंबे-संचालन-और-रिलायबिलिटी-शोध)


## वर्तमान स्नैपशॉट

संग्रह में **44 प्रोजेक्ट / रिसर्च कोडबेस और 17 शोध-पत्र**। मीट्रिक संग्रह: **2026-12-08T11:53:53+00:00 (UTC)**; फ़ंक्शन का मानवीय सत्यापन: 2026-11-11।

केवल सार्वजनिक डॉक्यूमेंटेशन और GitHub मेटाडेटा पर आधारित; अब तक कोई एकीकृत रन-मूल्यांकन नहीं किया गया है। श्रेणियाँ और फ़ंक्शन मानवीय पुनःसमीक्षा माँगते हैं, मीट्रिक स्क्रिप्ट से अपडेट होते हैं।


## सक्रिय प्रैएक्टिव प्रोजेक्ट की झलक

यहाँ केवल वे प्रोजेक्ट आते हैं जिनका खुला लाइसेंस सत्यापित है, प्रैएक्टिव तंत्र डॉक्यूमेंटेड है और वे संग्रहित नहीं हैं; क्रम मेंटेनेंस स्कोर के अनुसार। संलग्न घटक, असत्यापित लाइसेंस और ऐतिहासिक प्रोजेक्ट इस तालिका में नहीं आते।

| प्रोजेक्ट | प्रैएक्टिव तंत्र | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर |
| --- | --- | --- | --- | --- | --- |
| [OpenClaw](https://github.com/openclaw/openclaw) | शेड्यूल / heartbeat / इवेंट | 395,841 | 47,619 | 2026-12-08 | 100.0 |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | शेड्यूल / सेशन heartbeat | 269,154 | 50,894 | 2026-12-08 | 100.0 |
| [nanobot](https://github.com/HKUDS/nanobot) | शेड्यूल / लोकल ट्रिगर | 50,629 | 1,316 | 2026-12-08 | 97.6 |
| [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw) | cron / webhook / MQTT | 33,713 | 1,158 | 2026-12-08 | 96.2 |
| [OpenMausBot](https://github.com/milind-soni/OpenMausBot) | schedules / webhooks / app events | 31,349 | 14,648 | 2026-12-08 | 95.9 |
| [NanoClaw](https://github.com/nanocoai/nanoclaw) | शेड्यूल / script gates | 31,234 | 473 | 2026-12-03 | 94.4 |
| [OpenBot](https://github.com/CopilotKit/OpenBot) | शेड्यूल routines / मैन्युअल आरंभ | 14,890 | 1,953 | 2026-12-08 | 93.4 |
| [Rakazo](https://github.com/elie222/rakazo) | routines | 11,333 | 5,281 | 2026-12-08 | 92.4 |
| [Suparagent](https://github.com/Anil-matcha/suparagent) | scheduled / webhook / manual routines | 7,275 | 1,011 | 2026-12-07 | 90.6 |
| [Letta Code](https://github.com/letta-ai/letta-code) | remote environments / cron | 3,980 | 1,167 | 2026-12-08 | 88.8 |


## श्रेणियाँ

`★बीज` उपयोगकर्ता द्वारा दिए गए संदर्भ प्रोजेक्टों को दर्शाता है। सभी श्रेणियों में वही क्रम-नियम लागू होते हैं; संग्रहित प्रोजेक्ट स्वतः पीछे हो जाते हैं। लाइसेंस प्रदर्शन मानवीय सत्यापन और GitHub SPDX पहचान पर आधारित है; अज्ञात को शून्य या डिफ़ॉल्ट MIT नहीं माना जाता।


### सदैव-चालू व्यक्तिगत असिस्टेंट और हल्के रनटाइम


| प्रोजेक्ट | तंत्र / स्थिति | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [OpenClaw](https://github.com/openclaw/openclaw) | शेड्यूल / heartbeat / इवेंट | 395,841 | 47,619 | 2026-12-08 | 100.0 | MIT |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | शेड्यूल / सेशन heartbeat | 269,154 | 50,894 | 2026-12-08 | 100.0 | MIT |
| [nanobot](https://github.com/HKUDS/nanobot) | शेड्यूल / लोकल ट्रिगर | 50,629 | 1,316 | 2026-12-08 | 97.6 | MIT |
| [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw) | cron / webhook / MQTT | 33,713 | 1,158 | 2026-12-08 | 96.2 | Apache-2.0 |
| [OpenMausBot](https://github.com/milind-soni/OpenMausBot) | schedules / webhooks / app events | 31,349 | 14,648 | 2026-12-08 | 95.9 | Apache-2.0 (enterprise/ छोड़कर) |
| [NanoClaw](https://github.com/nanocoai/nanoclaw) | शेड्यूल / script gates | 31,234 | 473 | 2026-12-03 | 94.4 | MIT |
| [Rakazo](https://github.com/elie222/rakazo) · ★बीज | routines | 11,333 | 5,281 | 2026-12-08 | 92.4 | Apache-2.0 |
| [nanoMuse](https://github.com/nano-muse/nanoMuse) · ★बीज | लक्ष्य निरीक्षण / routines | 4,176 | 2,948 | 2026-12-07 | 88.7 | GPL-3.0 |
| [Moltis](https://github.com/moltis-org/moltis) | cron | 2,998 | 50 | 2026-12-08 | 74.9 | MIT |
| [Comma](https://github.com/AFK-surf/Comma) | routines / event loops | 821 | 25 | 2026-12-07 | 66.5 | AGPL-3.0 |
| [IronClaw](https://github.com/nearai/ironclaw) | शेड्यूल / इवेंट / heartbeat | 12,722 | 1 | 2026-09-10 | 46.1 | Apache-2.0 |
| [PicoClaw](https://github.com/sipeed/picoclaw) | शेड्यूल | 30,196 | 0 | 2026-08-19 | 43.1 | MIT |
| [Khoj](https://github.com/khoj-ai/khoj) | scheduled automations | 38,386 | 0 | 2026-08-02 | 42.7 | AGPL-3.0 |
| [rho](https://github.com/mikeyobrien/rho) | heartbeat | 378 | 0 | 2026-05-26 | 23.5 | MIT |
| [Mame](https://github.com/maikunari/mame) · लाइसेंस सीमा/असत्यापित | cron / heartbeat | 0 | 0 | 2026-08-21 | 7.4 | README में MIT घोषित |


### वर्कस्पेस और कंटेक्स्ट असिस्टेंट


| प्रोजेक्ट | तंत्र / स्थिति | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [OpenBot](https://github.com/CopilotKit/OpenBot) | शेड्यूल routines / मैन्युअल आरंभ | 14,890 | 1,953 | 2026-12-08 | 93.4 | MIT |
| [Suparagent](https://github.com/Anil-matcha/suparagent) | scheduled / webhook / manual routines | 7,275 | 1,011 | 2026-12-07 | 90.6 | Apache-2.0 |
| [PilotDeck](https://github.com/OpenBMB/PilotDeck) · ★बीज | always-on टास्क खोज | 5,059 | 826 | 2026-12-03 | 88.2 | AGPL-3.0 |
| [Agent Zero](https://github.com/agent0ai/agent-zero) | scheduled operations | 20,083 | 323 | 2026-11-20 | 87.5 | MIT |
| [OpenFuse](https://github.com/CopilotKit/openfuse) | बैकग्राउंड टास्क worker; स्वतः ट्रिगर असत्यापित | 6,671 | 147 | 2026-11-25 | 80.4 | MIT |
| [OpenDuet](https://github.com/CopilotKit/OpenDuet) | routines / बैकग्राउंड सुझाव | 2,202 | 92 | 2026-11-24 | 73.6 | MIT |
| [MineContext](https://github.com/volcengine/MineContext) | कंटेक्स्ट अवलोकन / प्रैएक्टिव पुश | 5,562 | 0 | 2026-05-07 | 32.3 | Apache-2.0 |


### प्रैएक्टिव प्लगइन और शेड्यूलिंग एक्सटेंशन


| प्रोजेक्ट | तंत्र / स्थिति | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [DS Bot](https://github.com/Fei-Craft/DS-Bot) · ★बीज | निरंतर Bot / ग्रुप चैट; स्वतः जागरण असत्यापित | 10,063 | 7,270 | 2026-12-04 | 91.0 | Apache-2.0 |
| [dsh-proactive](https://github.com/john-walks-slow/dsh-proactive) | होस्ट-स्तरीय once / interval / cron | 18 | 65 | 2026-10-26 | 49.3 | MIT |
| [murmur](https://github.com/t0dorakis/murmur) | cron / interval | 32 | 0 | 2026-02-10 | 13.0 | MIT |
| [Pulse](https://github.com/Hypostas/pulse) | सेंसिंग / आपातता-ट्रिगर | 5 | 0 | 2026-07-06 | 10.7 | MIT |
| [Hermes Bot Mode](https://github.com/NousResearch/Hermes-Bot-Mode) · संग्रहित | होस्ट cron routines | 675 | 0 | 2026-08-17 | 29.7 | MIT |


### एक्सटेंसिबल Harness और निरंतर संचालन आधार


| प्रोजेक्ट | तंत्र / स्थिति | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [Pi](https://github.com/earendil-works/pi) | ऊपरी शेड्यूलर / एक्सटेंशन चाहिए | 126,186 | 5,091 | 2026-12-08 | 100.0 | MIT |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) | प्रैएक्टिव तंत्र होस्ट प्लगइन से आना चाहिए | 292,202 | 13,938 | 2026-12-05 | 99.2 | MIT |
| [Letta Code](https://github.com/letta-ai/letta-code) | remote environments / cron | 3,980 | 1,167 | 2026-12-08 | 88.8 | Apache-2.0 |


### कंप्यूटर और ब्राउज़र कंट्रोल घटक


| प्रोजेक्ट | तंत्र / स्थिति | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [Browser Use](https://github.com/browser-use/browser-use) | मांग पर ब्राउज़र कार्य | 123,028 | 879 | 2026-12-07 | 99.6 | MIT |
| [Windows-MCP](https://github.com/CursorTouch/Windows-MCP) · ★बीज | होस्ट द्वारा कॉल | 12,615 | 203 | 2026-12-05 | 87.0 | MIT |
| [Page Agent](https://github.com/alibaba/page-agent) | वेबपेज या होस्ट द्वारा कॉल | 29,797 | 22 | 2026-11-18 | 73.5 | MIT |
| [UI-TARS Desktop / Agent TARS](https://github.com/bytedance/UI-TARS-desktop) · संग्रहित | मांग पर कंप्यूटर / ब्राउज़र कार्य | 39,610 | 8 | 2026-10-09 | 61.9 | Apache-2.0 |


### रिसर्च इम्प्लीमेंटेशन और इवैल्यूएशन कोड


| प्रोजेक्ट | तंत्र / स्थिति | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [OSWorld](https://github.com/xlang-ai/OSWorld) | असली कंप्यूटर-टास्क इवैल्यूएशन | 3,294 | 217 | 2026-11-29 | 81.0 | Apache-2.0 |
| [KnowU-Bench](https://github.com/ZJU-REAL/KnowU-Bench) | इंटरैक्टिव पर्सनलाइज़्ड मोबाइल इवैल्यूएशन | 81 | 1 | 2026-11-13 | 38.2 | Apache-2.0 |
| [MemoProAgent](https://github.com/facebookresearch/Memo-Pro-Agent) · लाइसेंस सीमा/असत्यापित | स्मृति-संचालित हस्तक्षेप इवैल्यूएशन | 19 | 6 | 2026-10-22 | 36.1 | CC-BY-NC-4.0 |
| [π-Bench](https://github.com/Simplified-Reasoning/Pi-Bench) | प्रैएक्टिवनेस इवैल्यूएशन | 80 | 1 | 2026-10-13 | 32.6 | Apache-2.0 |
| [ProactiveAgent](https://github.com/thunlp/ProactiveAgent) | इवेंट अवलोकन / टास्क पूर्वानुमान | 697 | 0 | 2026-05-12 | 25.2 | Apache-2.0 |
| [PASK](https://github.com/xzf-thu/Pask) | संभावित आवश्यकता पहचान / चुप रहना | 221 | 0 | 2026-04-17 | 20.6 | Apache-2.0 |
| [PARE](https://github.com/deepakn97/pare) | प्रैएक्टिव असिस्टेंट / उपयोगकर्ता सिमुलेशन इवैल्यूएशन | 50 | 0 | 2026-05-20 | 16.3 | MIT |
| [ProactiveBench (MLLM)](https://github.com/tdemin16/proactivebench) | मल्टीमोडल प्रैएक्टिवनेस इवैल्यूएशन | 31 | 0 | 2026-06-22 | 15.9 | MIT |
| [ContextAgent](https://github.com/openaiotlab/ContextAgent) · लाइसेंस सीमा/असत्यापित | सेंसिंग कंटेक्स्ट / सेवा पूर्वानुमान | 60 | 0 | 2025-12-07 | 14.7 | असत्यापित |


### ऐतिहासिक और माइग्रेशन प्रोजेक्ट


| प्रोजेक्ट | तंत्र / स्थिति | Stars | 90-दिन कमिट | नवीनतम कमिट UTC | मेंटेनेंस स्कोर | लाइसेंस |
| --- | --- | --- | --- | --- | --- | --- |
| [LettaBot](https://github.com/letta-ai/lettabot) · संग्रहित | heartbeat / cron | 328 | 0 | 2026-05-03 | 22.3 | Apache-2.0 |


पूरे विवरण, सीमाएँ और प्रमाण [प्रोजेक्ट विवरण तालिका](docs/projects.md) में हैं। star, गतिविधि और नवीनतम कमिट के अलग-अलग दृश्य [रैंकिंग तालिका](docs/rankings.md) में देखें।

## शोध-पत्र

शोध-पत्र प्रश्न के अनुसार वर्गीकृत हैं; एक ही श्रेणी में प्रथम सबमिशन तिथि के अवरोही क्रम में। पेपर का वर्ष, प्रोजेक्ट के star और सिस्टम की क्षमता अलग-अलग मूल्यांकन हैं — इन्हें मिलाकर नहीं गिना जाता।


### परिभाषाएँ, तंत्र और बुनियादी शोध

| प्रथम सबमिशन | शोध-पत्र | केंद्रीय प्रश्न |
| --- | --- | --- |
| 2026-09-29 | [Foundations of Proactive Agents: Principles, Technical Layers, and Proactivity-Gym](https://arxiv.org/abs/2609.37267) | प्रैएक्टिव Agent के तकनीकी लेयर और उपयोगकर्ता-लागत पर चर्चा, तथा Proactivity-Gym का प्रस्ताव। |
| 2025-05-20 | [ContextAgent: Context-Aware Proactive LLM Agents with Open-World Sensory Perceptions](https://arxiv.org/abs/2505.14668) | वियरेबल डिवाइस की सेंसिंग कंटेक्स्ट और ऐतिहासिक प्रोफ़ाइल से अनुमान लगाता है कि सेवा कब देनी है और कौन-से टूल बुलाए जाने हैं। |
| 2024-10-16 | [Proactive Agent: Shifting LLM Agents from Reactive Responses to Active Assistance](https://arxiv.org/abs/2410.12361) | डेस्कटॉप इवेंट्स से उपयोगकर्ता के कार्य का पूर्वानुमान और बिना स्पष्ट निर्देश के प्रैएक्टिव सहायता का शोध। |
| 2023-04-07 | [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442) | स्मृति, प्रतिबिम्बन और योजना से स्वतः जीवन-जीने वाले सिमुलेटेड Agent बनाने का शोध। |


### पर्सनल Agent सिस्टम

| प्रथम सबमिशन | शोध-पत्र | केंद्रीय प्रश्न |
| --- | --- | --- |
| 2026-10-06 | [nanoMuse: An Open-Source Personal Agent for Every Device You Own](https://arxiv.org/abs/2610.08699) | क्रॉस-डिवाइस पर्सनल Agent का सॉफ़्टवेयर आर्किटेक्चर, स्मृति और निरंतर इंटरैक्शन डिज़ाइन प्रस्तुत करता है। |


### दीर्घकालिक स्मृति और संभावित आवश्यकताएँ

| प्रथम सबमिशन | शोध-पत्र | केंद्रीय प्रश्न |
| --- | --- | --- |
| 2026-10-15 | [MemoProAgent: Toward Memory-Driven Proactive Assistance](https://arxiv.org/abs/2610.22671) | दीर्घकालिक व्यक्तिगत स्मृति से हस्तक्षेप-प्रमाण खोज का शोध, ताकि बोलने के निर्णय में स्मृति भाग ले। |
| 2026-04-09 | [PASK: Toward Intent-Aware Proactive Agents with Long-Term Memory](https://arxiv.org/abs/2604.08000) | दीर्घकालिक स्मृति, लाइव कंटेक्स्ट और latency बाधाओं को जोड़कर संभावित आवश्यकता पहचानती है, फिर सहायता या मौन चुनती है। |


### प्रैएक्टिवनेस इवैल्यूएशन बेंचमार्क

| प्रथम सबमिशन | शोध-पत्र | केंद्रीय प्रश्न |
| --- | --- | --- |
| 2026-05-14 | [π-Bench: Evaluating Proactive Personal Assistant Agents in Long-Horizon Workflows](https://arxiv.org/abs/2605.14678) | बहु-चरणीय दीर्घकालिक वर्कफ़्लो में छिपी आवश्यकता पहचान और प्रैएक्टिव सहायता का आकलन। |
| 2026-04-09 | [KnowU-Bench: Towards Interactive, Proactive, and Personalized Mobile Agent Evaluation](https://arxiv.org/abs/2604.08455) | मोबाइल Agent द्वारा इंटरैक्शन से पसंद हासिल करना, प्रैएक्टिव हस्तक्षेप, अनुमति माँगना या मौन रहना मापता है। |
| 2026-04-01 | [Proactive Agent Research Environment: Simulating Active Users to Evaluate Proactive Assistants](https://arxiv.org/abs/2604.00842) | stateful ऐप और सक्रिय उपयोगकर्ताओं के सिमुलेशन वातावरण से प्रैएक्टिव असिस्टेंट का शोध। |
| 2026-03-19 | [ProactiveBench: Benchmarking Proactiveness in Multimodal Large Language Models](https://arxiv.org/abs/2603.19466) | दृश्य कार्य पूरा करने के लिए मल्टीमोडल मॉडलों द्वारा अतिरिक्त सूचना का प्रैएक्टिव संग्रह मापता है। |
| 2026-03-09 | [PIRA-Bench: A Transition from Reactive GUI Agents to GUI-based Proactive Intent Recommendation Agents](https://arxiv.org/abs/2603.08013) | निरंतर GUI स्क्रीनशॉट और उपयोगकर्ता कंटेक्स्ट से संभावित इरादे का सुझाव। |
| 2026-02-04 | [ProAgentBench: Evaluating LLM Agents for Proactive Assistance with Real-World Data](https://arxiv.org/abs/2602.04482) | असली वर्कफ़्लो लॉग से प्रैएक्टिव सहायता के समय और सामग्री का आकलन। |


### कंप्यूटर संचालन और पर्सनलाइज़्ड एक्ज़ीक्यूशन

| प्रथम सबमिशन | शोध-पत्र | केंद्रीय प्रश्न |
| --- | --- | --- |
| 2026-06-15 | [MyPCBench: A Benchmark for Personally Intelligent Computer-Use Agents](https://arxiv.org/abs/2606.16748) | व्यक्तिगत डेटा और लॉगिन स्थिति वाले डिजिटल वातावरण में कंप्यूटर-संचालन असिस्टेंट का आकलन। |
| 2024-04-11 | [OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments](https://arxiv.org/abs/2404.07972) | असली कंप्यूटर वातावरण में खुले-समापन कार्यों के निष्पादन का benchmark देता है। |


### लंबे संचालन और रिलायबिलिटी शोध

| प्रथम सबमिशन | शोध-पत्र | केंद्रीय प्रश्न |
| --- | --- | --- |
| 2026-05-13 | [Sleeper Channels and Provenance Gates: Persistent Prompt Injection in Always-on Autonomous AI Agents](https://arxiv.org/abs/2605.13471) | स्मृति, स्किल, शेड्यूलिंग और फ़ाइल सिस्टम में टिके रहने वाली अप्रत्यक्ष prompt injection पथों का विश्लेषण। |
| 2026-03-24 | [Mind Your HEARTBEAT! Claw Background Execution Inherently Enables Silent Memory Pollution](https://arxiv.org/abs/2603.23064) | बैकग्राउंड heartbeat के अविश्वसनीय सामग्री से संपर्क के बाद होने वाली मौन स्मृति-दूषण का शोध। |


संस्करण, कोड-संबंध और प्रयोज्य सीमा [शोध-पत्र विवरण तालिका](docs/papers.md) में हैं।

## मेंटेनेंस और योगदान

- [परिभाषाएँ, समावेश मानदंड और श्रेणियाँ](docs/taxonomy.md)
- [रैंकिंग सूत्र और सीमाएँ](docs/methodology.md)
- [खोज कीवर्ड, स्रोत और कवरेज](docs/research.md)
- [मौजूदा Harness पर एक्सटेंशन का रास्ता](docs/harness-guide.md)
- [योगदान](CONTRIBUTING.md)

```sh
python scripts/refresh_metrics.py   # gh लॉगिन या GH_TOKEN चाहिए
python scripts/build.py
python -m unittest discover -s tests
python scripts/build.py --check
```

GitHub Actions रोज़ संग्रहीत प्रोजेक्टों के मीट्रिक और रैंकिंग अपडेट करता है। नए प्रोजेक्ट, पेपर और फ़ंक्शन वर्गीकरण मानवीय सत्यापन के बाद मर्ज होते हैं; स्वचालित मीट्रिक अपडेट का अर्थ फ़ंक्शन या लाइसेंस का पुनः-ऑडिट नहीं है।

## आभार और लाइसेंस

खोज के प्रवेश बिंदु के रूप में [Awesome Proactive Agents](https://github.com/LowEntropyAI/awesome-proactive-agent) और [Awesome Personal Agents](https://github.com/upgundecha/awesome-personal-agents) से संदर्भ लिया गया; हर प्रविष्टि की पुष्टि मूल रिपॉज़िटरी और पेपर पर की गई।

इस रिपॉज़िटरी के मूल लेख, व्यवस्थित डेटा और मेंटेनेंस स्क्रिप्ट [MIT](../../LICENSE) के अंतर्गत हैं। लिंक किए गए प्रोजेक्ट, पेपर, मॉडल और डेटा अपने-अपने लाइसेंस का पालन करते हैं।

[परिवर्तन रिकॉर्ड](../../record/) सत्यापन के समय का मूल पाठ (चीनी में) सुरक्षित रखता है, ताकि हर निर्णय के स्रोत और उस समय के शब्द-चयन का ऑडिट हो सके।
