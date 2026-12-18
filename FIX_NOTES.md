# FIX_NOTES v24 — लंबे Timer के बाद Lockscreen/Background में असली आवाज़

## Root Cause Analysis (कोड पढ़कर; असली फ़ोन पर पुष्टि बाकी)
1. **Card "Playing" पर आवाज़ नहीं** — `playChannel()` Timer से बिना बने Player पर चलता था: उसे पहले
   `await createOrGetPlayer()` (IndexedDB/WebView) से गुज़रना पड़ता था, जो Background/Lockscreen में लंबे इंतज़ार के बाद
   अटक सकता है। पर `playChannel` की पहली पंक्ति ही Card को "Playing" कर देती थी (Android Card की Progress भी अपने आप बढ़ती है)।
   ऐप खुलने पर JS चल पड़ता और गीत बजने लगता। Native Player तब तक शुरू ही नहीं हुआ था।
2. Native `play()` में Audio Focus पुराने `hasFocus` flag पर निर्भर था; Foreground Service की गारंटी नहीं; शुरू होने के बाद जाँच नहीं।
3. MediaSession की स्थिति JS के दावे से बनती थी, असली Player से नहीं।
4. (पिछला संस्करण) `Math.min(dt,5)` वाली गिनती, Start-Timer का absolute समय न होना, Doze में Alarm न होना।

## समाधान
**Timer → Native तक भरोसेमंद आदेश**
* Timer लगते ही उसके गीत का Player पहले से बनता है (Prewarm), इसलिए Timer पर `playChannel` का *synchronous* रास्ता चलता है।
* **Native Timer-Start**: `scheduleStart(pid, endAt)` — Native (100ms Tick + AlarmManager वेक-अप) JS के बिना भी समय आने पर गीत शुरू कर देता है;
  JS बाद में उसे "adopt" करता है (दूसरा Player नहीं बनता)। Timer हटाने/बदलने पर `cancelStarts()`।
* Absolute `endAt`, Stop-Timer में बीता समय सही गिनना, `setTimerWake` + `setExactAndAllowWhileIdle` (पिछले संस्करण से बरकरार)।

**Audio Focus / Foreground Service / MediaSession**
* हर `play()` पर पहले Foreground Service (`ensureForegroundService`), फिर Audio Focus (नया दावा; मिलने तक कुछ पुनःप्रयास)।
* `start()` के 1.2s बाद `verifyPlaying()`: Player/`isMusicActive`/Stream Volume जाँचकर, न बजे तो फिर कोशिश, नहीं तो JS को `error`।
* MediaSession "Playing" केवल तब जब Native Player सच में बज रहा हो; JS `healNativePlayback` मौन Player को दोबारा चालू करता है।
* ऐप खुलने (visibilitychange) पर Resync: गीतों/Timer/Card की स्थिति दोबारा जाँची जाती है।
* Card Dismiss वाला पिछला सुधार (Play/Pause/Stop अलग, Auto-next बंद) सुरक्षित।

**Debug Log** (हर पंक्ति में Timestamp, Song/Page ID): Timer Scheduled/Triggered/Expired, Native Play Command, Focus Requested/Granted/NOT-granted/Lost/Regained,
Player Started, Verify Output (playerPlaying/musicActive/streamVol), MediaSession State, Foreground Service, Alarm Wake।
देखने का तरीका: **Settings → Help → Debug Log** (Refresh/Copy) या Logcat tag `CSB`।

## परीक्षण (Playwright + Mock Engine; NativeAudio javac+stubs से compile)
t26 (9/9): Prewarm, Native scheduleStart, Page-Start लक्ष्य, Clear पर cancel, 2 घंटे के अंतराल के बाद असली Playback, Native-शुरू गीत का adopt, Debug Log।
t25 13/13 (Card Dismiss), t24 18/18 (5m–5h Timer/Multi-timer), t23 54/54, t20 39/39, t21 7/7, t22 A/B/C, t7, t9 — सब पास।

## ईमानदार सीमाएँ — ये असली फ़ोन पर परखने बाकी हैं
* Lockscreen / Display बंद / Doze में असली आवाज़ — यहाँ संभव नहीं; इसलिए सफल घोषित नहीं करता।
* MainActivity का Java यहाँ compile नहीं हुआ (NativeAudio हुआ)।
* असली कारण अगर कुछ और निकले तो Debug Log (Help → Debug Log) से पता चलेगा: कौन-सी पंक्ति (PlayCommand/FocusGranted/PlayerStarted/VerifyOutput) नहीं आई।
* Audio Focus न मिलने पर भी (कॉल जैसी स्थिति छोड़कर) गीत शुरू होता है और Log में `FocusNOTGranted` दिखता है।
