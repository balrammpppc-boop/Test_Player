# FIX_NOTES v25 — चार सुधार

## Debug Log का विश्लेषण (ईमानदारी से)
साथ में आया लॉग (15:07–15:19) में केवल `Visibility hidden/visible`, `Resync` और `TimerWake keepAwake=false at=0 fgs=false` हैं।
उसमें कोई Timer नहीं लगा था (`at=0`, `keepAwake=false`), कोई गीत नहीं बजा, कोई `PlayCommand`/`ChainStart`/`FocusGranted` नहीं।
इसलिए **इस लॉग से दूसरे गीत के मौन रहने का कारण निकालना संभव नहीं**। कारण "पक्का" नहीं बताया जा सकता।
(इसी लॉग से इतना पता चला: ऐप खुलने पर Resync सही चल रहा है और Timer न होने पर Service/WakeLock नहीं रहता।)

## 1. Timer के बाद Continue में आगे के गीत
जाँच में मिला अंतर: सामान्य `play()` में Foreground Service + Audio Focus + Volume + जाँच थी, पर Native का
**अगला-गीत (chain) `startFromBeginning()` इनमें से कुछ नहीं करता था** और JS "adopt" पथ में आवाज़ की कोई पुष्टि नहीं थी।
Timer से शुरू हुआ गीत सामान्य `play()` से चलता था, जबकि बाद के गीत सिर्फ़ chain से — इसलिए अंतर यहीं संभव है।
बदलाव: chain-start में Foreground Service + Audio Focus + `setVolume` + 1.2s बाद `verifyPlaying()` + विस्तृत Log (`ChainStart`);
नया `ensureAudible(pid)` जिसे JS हर adopt पर बुलाता है (Log: `AdoptNative`, `EnsureAudible vol=... playing=... focus=...`)।
परीक्षण (Mock Engine): Timer के बाद 5 गीत क्रम से बजे, adopt पर `ensureAudible` चला।
**यह कारण-पुष्टि नहीं, एहतियाती सुधार है।** असली फ़ोन पर फिर भी मौन रहे तो Help → Debug Log की पंक्तियाँ
(`ChainStart`, `EnsureAudible vol=`, `VerifyOutput musicActive= streamVol=`) भेजें — उन्हीं से कारण तय होगा।

## 2. Timer Countdown का रंग
`.tm-ind` अब `--accent` पर निर्भर नहीं: गहरे नीले-काले पिल (#0b1220) पर पीला (#fde047), कंट्रास्ट 14.2:1।
Dark/Light/Blue/Green × तीन अलग Selected Color = 12 संयोजन परीक्षित।

## 3. "Lower song during clip"
पहले: `keep=(1-pct/100)²` (वर्ग) — इसलिए अपेक्षा से अलग घटाव। अब: Setting = Clip के समय गीत का स्तर
(0% = शांत, 100% = बिना बदलाव), सीधा Gain पर। Clip खत्म होने पर पुराना स्तर बहाल। पुराने सेव मान एक बार नए अर्थ में बदलते हैं
(50 → 25) ताकि पुराना वास्तविक व्यवहार बना रहे। Slider के नीचे अर्थ-टिप्पणी (12 भाषाएँ)।
परीक्षण: Fader/Gain 0/30/50/100% पर 0.00/0.24/0.40/0.80 (आधार 0.80) और बहाली।

## 4. Current Version
एक ही स्रोत: `package.json "version"` → CI में Gradle `versionName/versionCode` → Native `getVersion()` → Settings में
`Current Version: v25` (समाप्त होने वाले `.0` हटाकर; 24.1.0 → v24.1)। वेब में केवल fallback स्थिरांक।
APK artifact का नाम अब Version-रहित (`ChannelSoundboard-APK`)।

## परीक्षण परिणाम (Mock Engine/Playwright; NativeAudio javac+stubs)
t27 27/27 (नए चार सुधार), t26 9/9, t25 13/13, t24 18/18, t23 54/54, t21 7/7, t20 39/39, t22 A/B/C, t7, t9 — सब पास।

## जो नहीं हुआ / असली फ़ोन पर बाकी
* **APK यहाँ नहीं बनी** (यहाँ Android SDK/Gradle/नेटवर्क नहीं); GitHub Actions से बनेगी। MainActivity यहाँ compile नहीं हुआ।
* 10/20/30/60 मिनट Timer, Lock/Background में पूरी Playlist, और Clip के समय असली आवाज़ का स्तर — **फ़ोन पर परखना बाकी**।


## v25.1 — Debug Log सुधार
- Native Debug Log में `MediaSession ...` लाइन हर सेकंड लिखी जा रही थी; 400 लाइन की सीमा ~7 मिनट में भर जाती थी और ज़रूरी लाइनें (PlayCommand, Focus*, ChainStart, VerifyOutput) मिट जाती थीं।
- अब MediaSession लाइन केवल स्थिति/गाने के बदलने पर लिखी जाती है और Native लॉग की सीमा 2000 लाइन है।
- असत्यापित: असली फ़ोन पर परीक्षण बाकी।


## v26 — Debug Log (15:32–15:45) का विश्लेषण और सुधार
**लॉग से निष्कर्ष:** Timer ठीक चला (15:35:02, देरी 20ms, Native Start, Focus मिला, VerifyOutput सही)। पर 15:37:50 पर दूसरे गीत का `PlayChannel playerReady=false hidden=true` आया और उसके बाद Native `PlayCommand` सीधे 15:44:25 (स्क्रीन खुलने पर) आया। यानी ~6.5 मिनट गीत तैयार ही नहीं हुआ। कारण (अनुमान, लॉग से मेल खाता): Background में WebView का IndexedDB (`getAudioBlob`) रुक जाता है, इसलिए `buildPlayer` अटका और Native chain (links) बन नहीं पाई।
**सुधार:**
1. `buildPlayer`: फ़ाइल Android में पहले से हो तो IndexedDB की प्रतीक्षा नहीं (fast path)।
2. `warmNativeFiles()`: स्क्रीन चालू रहते पेज के गीतों की फ़ाइलें Android में पहले से पहुँचा दी जाती हैं।
3. Crossfade ब्लॉक: अगला channel `createOrGetPlayer` से तैयार होने के बाद ही `unlink`+`playChannel`+fade (आपका बदलाव 4)।
4. PlaybackService: `if (!wakeLock.isHeld()) acquire()`; release `try/catch` में, `wakeLock = null` (बदलाव 1)।
5. MainActivity.onDestroy: `tickHandler.removeCallbacksAndMessages(null)` (बदलाव 2)।
6. NativeAudio: `releaseAll()` में `handler.removeCallbacksAndMessages(null)`; `complete()` में अगला Track न मिले तो `ChainMissing` लॉग और JS को recovery संकेत (बदलाव 3)।
7. नया: ऐप अपने आप बंद होने का कारण पकड़ने को — अगली बार खुलने पर Debug Log में `PreviousCrash` (exception stack) और `PreviousExit` (Android का बताया कारण: OOM/क्रैश/kill) दिखेगा।
**असत्यापित:** "4-5 गीत के बाद ऐप बंद" का कारण इस लॉग में नहीं है (लॉग में क्रैश नहीं); नए PreviousExit/PreviousCrash से पता चलेगा। MainActivity की compile और असली फ़ोन परीक्षण बाकी हैं।
