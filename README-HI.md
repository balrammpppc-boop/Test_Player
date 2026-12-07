# Channel Soundboard v20.1 — GitHub / Android APK package

## ZIP में क्या है
- `index.html` — संशोधित ऐप
- `package.json` — Capacitor dependencies और cross-platform build script
- `capacitor.config.json` — Android app ID और web directory
- `manifest.webmanifest` — PWA manifest
- `sw.js` — offline cache / service worker
- `android.yml` — GitHub Actions APK workflow (इसे `.github/workflows/android.yml` में रखना है)
- `.github/workflows/android.yml` — वही workflow सही GitHub Actions path पर
- `reference-designs/` — आपके दिए चार JPEG केवल design reference के लिए; ऐप चलाने के लिए आवश्यक नहीं

## GitHub पर अपलोड करने का तरीका
1. ZIP extract करें।
2. ऊपर की छह मुख्य फाइलें repository के root में upload करके पुरानी फाइलें replace करें।
3. ZIP के `.github/workflows/android.yml` को repository में इसी path पर रखें: `.github/workflows/android.yml`।
4. GitHub repository की branch `main` पर commit/push करें। Workflow अपने-आप चलेगा। चाहें तो Actions tab से `Build Android APK` को manually भी चलाएँ।
5. Workflow सफल होने पर Actions run खोलें और `ChannelSoundboard-v20.1-APK` artifact डाउनलोड करें। उसमें `app-debug.apk` होगा।

## लागू किए गए मुख्य बदलाव
- एक logical `AudioEngine` facade से Android NativeAudio और Web Audio playback को नियंत्रित किया गया है। Multiplay और crossfade के लिए engine के भीतर कई managed tracks बने रहते हैं; एक ही physical player से crossfade/multiplay संभव नहीं होता।
- Background/lockscreen में Fade In/Out और Crossfade चलने के लिए hidden-tab fade-in रोक हटाई और native heartbeat में fade/timer checks रखे।
- Clip UI को Songs में बदला; Add Songs, Clear Songs, Apply और प्रति song play/pause, duration, minute timer तथा remove control जोड़े।
- Silence Timer में असीमित timer entries जोड़े। प्रत्येक entry का Stop और Start मिनट वर्तमान गीत के शुरू होने से गिना जाता है। उदाहरण: Stop 3 min, Start 6 min — तीसरे मिनट पर fade-out और छठे मिनट पर fade-in।
- Page और Song Timer में घंटे/मिनट और `When timer ends` के Start playback / Stop playback विकल्प हैं। ये Start दबाने के बाद elapsed countdown हैं, दिन के किसी clock-time पर आधारित नहीं।
- Page और Song settings में Timer controls और requested Save / Move to page व्यवहार लागू किया।
- `Start Song After Playing End`, remove-after-play control, Add Folder, waveform selection/seek, per-page played-time display और H:M:S duration format जोड़े।
- चार JPEG को UI reference के रूप में देखा गया; वे app assets नहीं हैं और runtime में load नहीं होते।
- IndexedDB database का पुराना नाम जानबूझकर रखा गया है, ताकि पहले से सेव audio blobs उसी storage database में मिल सकें।

## जरूरी परीक्षण
यह package JavaScript syntax, JSON parsing और `npm run build` के स्तर पर जाँचा गया है। GitHub Actions / Android SDK पर वास्तविक APK build और फोन पर lockscreen/background audio का अंतिम परीक्षण आपके GitHub build और device पर करना होगा।

## भाषा व्यवस्था — v20.1
- Settings में सभी 12 भाषाएँ उपलब्ध हैं: English, Nepali, Hindi, Urdu, Mandarin Chinese, Spanish, Modern Standard Arabic, French, Bengali, Portuguese, Indonesian और Russian।
- ऐप के अपने labels, controls, settings, timer dialogs, status badges, confirmation text, toast messages और About विवरण के लिए प्रत्येक भाषा का शब्द-संग्रह दिया गया है।
- Urdu और Modern Standard Arabic में RTL दिशा लागू होती है।
- भाषा बदलते ही मुख्य स्क्रीन, पेज सूची और फेडर सूची फिर से चुनी गई भाषा में render होती हैं।
- उपयोगकर्ता द्वारा स्वयं दिए गए गीतों और पेजों के नाम अनुवादित नहीं किए जाते, ताकि उनके मूल नाम न बदलें। भाषा सूची में भाषाओं के नाम उनकी अपनी लिपि में रखे गए हैं।
- dB, H:M:S, EQ preset names, audio formats और IndexedDB जैसे तकनीकी मानक/नाम आवश्यकतानुसार मूल रूप में रखे गए हैं।

## जाँच की सीमा
JavaScript syntax, JSON configuration और `npm run build` जाँचे गए हैं। हर भाषा में वास्तविक Android स्क्रीन पर दृश्य परीक्षण अभी बाकी है; विशेषकर Urdu/Arabic RTL layout और लंबे अनुवाद वाले छोटे बटनों को फोन पर देखना चाहिए।
