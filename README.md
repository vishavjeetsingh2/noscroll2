# NoScroll: Instagram without doomscrolling (Android)

## What it does
| Instagram feature              | NoScroll |
|--------------------------------|----------|
| DMs, chats, replies            | Allowed |
| Stories (watch + reply)        | Allowed |
| A reel a friend sends in DM    | Allowed (just that one; swiping to the next one sends you back) |
| Reels tab                      | Blocked (you get sent to Home) |
| Reels tapped from feed/profile | Blocked (optional) |
| Explore grid scrolling         | Blocked (optional; searching for people still works) |

## Build & install
1. Install **Android Studio** (free): https://developer.android.com/studio
2. **File > Open** and pick this `NoScroll` folder. Let Gradle sync; the first sync takes a few minutes and creates the Gradle wrapper automatically (if it asks to "use Gradle wrapper", say yes).
3. On your phone, turn on **Developer options**, then **USB debugging**, and plug the phone in.
4. Press the green **Run** button. The app installs on your phone.
   - Or use **Build > Build APK(s)**, copy `app/build/outputs/apk/debug/app-debug.apk` to your phone, and install it.
5. Open NoScroll, tap **Turn on in Accessibility settings**, and enable **NoScroll – Reels Blocker**.
   - On Android 13+, if the toggle is greyed out: go to **Settings > Apps > NoScroll > ⋮ (top right) > Allow restricted settings**, then try again.

## If something stops being blocked after an Instagram update
Instagram sometimes renames its internal view IDs. To find the new ones:
1. In Android Studio, open **Tools > Layout Inspector** (or use the "Developer Assistant" app) while Instagram is open.
2. Find the new ID of the Reels tab or the reel player.
3. Add it to the lists at the top of `ReelBlockerService.kt` (`REELS_TAB_IDS`, `REEL_VIEWER_IDS`, etc.).

## Make it harder to cheat
- Put NoScroll in a hidden folder so turning it off takes more effort.
- Use Android's **Digital Wellbeing > Focus mode** with it.
- Some phones kill background services. If blocking stops, set NoScroll's battery usage to **Unrestricted**.

## Privacy
The service only listens to `com.instagram.android`, has no internet permission, and stores nothing except your 4 settings toggles.
