# FIX_NOTES — Lockscreen/Background आवाज़ + Card Dismiss (v23)

## Root Cause
### समस्या 2 — Card हटाने पर दूसरा गीत बजना
* `MediaSessionCompat.Callback` में `onPlay()` और `onPause()` दोनों `btnPlayPauseAll.click()` (toggle) चलाते थे; `onStop()` था ही नहीं।
  Card हटाते समय सिस्टम/OEM Pause या Stop भेजता है; कुछ बज नहीं रहा हो तो toggle उल्टा *Play* कर देता था
  (`resume` -> नहीं तो पेज का पहला गीत)। यही "दूसरा गीत अपने आप बजना" था।
* Notification पर `setDeleteIntent` नहीं था, इसलिए Dismiss और Pause में कोई फ़र्क नहीं था।
* Dismiss के बाद JS हर 1 सेकंड/हर घटना पर paused Card दोबारा बना देता था।
* WebView की `navigator.mediaSession` के `play/pause` handler भी वही toggle थे।

### समस्या 1 — Card में "Playing" पर आवाज़ नहीं
* JS `rt.isPlaying = true` और Card का `isPlaying=true` गीत के *असल* शुरू होने से पहले/बिना जाँच के भेजता था;
  Card की Progress JS की घड़ी से चलती थी, Native MediaPlayer से नहीं।
* `NativeAudio.play()` में `requestFocus()` पुराने `hasFocus` flag पर रुक जाता था (Transient loss के बाद भी flag true रहता),
  यानी नया गीत बिना Audio Focus के शुरू हो सकता था।
* Background में Timer से गीत शुरू होते समय Foreground Service चालू होने की गारंटी नहीं थी
  (Android 12+/15 में ऐसे ऐप का Playback मौन हो सकता है)।
* `start()` के बाद कोई जाँच नहीं थी कि MediaPlayer सच में बज रहा है या नहीं।

## बदलाव
**index.html**
* `lockscreenPlay / lockscreenPause / lockscreenStop` (अलग-अलग; Pause अब toggle नहीं)।
* `cardDismissed` flag: Dismiss के बाद बेवजह आए Play/Pause नज़रअंदाज़, paused Card दोबारा नहीं बनता;
  असली Play (उपयोगकर्ता/Timer) पर flag हटता है।
* `lockscreenStop`: सारे गीत बंद, Native links साफ़ (Auto-next नहीं), `primaryTrackId` रीसेट, `endedHandled` सही।
* `healNativePlayback`: JS "Playing" पर Native न बज रहा हो तो 2 बार लगातार जाँचकर फिर `play`; न हो सके तो झूठा Playing नहीं।
* Web `mediaSession` में `stop` handler; `play/pause` नए handlers पर।

**android.yml (Native)**
* MediaSession: `onPlay/onPause` अलग, नया `onStop`, `ACTION_STOP`; State सिर्फ़ तब PLAYING जब `nativeAudio.anyPlaying()`
  (या Timer-प्रतीक्षा Card)।
* Notification: `setDeleteIntent` -> नया `CardDismissReceiver` -> `onCardDismissed()` (Playback बंद, Service/Card हटाना,
  Timer प्रतीक्षा में हो तो Service बनी रहती है)।
* `NativeAudio`: हर `play()` पर पहले Foreground Service (`ensureForegroundService`) फिर Audio Focus (पुनःउपयोगी
  `AudioFocusRequest`, USAGE_MEDIA); `hasFocus` Transient loss/Gain पर सही; `verifyPlaying()` 1.2s बाद जाँच, फिर पुनः प्रयास या `error`;
  नए `isPlaying(pid)`, `anyPlaying()`, `pauseAll()`.
* Manifest: `CardDismissReceiver` जोड़ा।

## परीक्षण (Playwright + Mock Native Engine; javac + stubs से NativeAudio compile)
* t25 (13/13): Pause toggle नहीं बनता; Dismiss के बाद Auto-next/Auto-play नहीं; paused Card दोबारा नहीं; Play/Pause सामान्य;
  Continue मोड में Dismiss; मौन Native का पुनःआरंभ; असफल होने पर Playing झूठा नहीं।
* पुराने सभी: t24 Timer 18/18, t23 Settings/Help 54/54, t20 39/39, t21 7/7, t22 (A/B/C Clip) पास, t7, t9 पास।

## सीमाएँ (ईमानदारी से)
* असली Android फ़ोन/Doze/Lockscreen पर परीक्षण यहाँ संभव नहीं; MainActivity का Java यहाँ compile नहीं हो सका।
* Timer प्रतीक्षा में हो तो Dismiss के बाद सुरक्षा के लिए एक "Waiting" Card रहता है (Foreground Service ज़रूरी)।
  Timer हटाने पर वह भी हट जाता है।
