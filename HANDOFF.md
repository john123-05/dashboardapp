# HANDOFF: Liftpictures Dashboard — Android Play Store Vorbereitung (`android-play-store`)

- **Repo & Branch:** `john123-05/dashboardapp` · Branch `android-play-store` (Basis: `main` @ `38796c7`)
- **Stand:** 29.12.2026 · Bearbeitet von: Backend-Entwickler Server (Werkstatt Server)

## 1. Ziel & gewünschtes Ergebnis
- Die Liftpictures-Dashboard-App (`com.john12305.dashboardapp`, Version `1.5.10`, `versionCode: 1`) für den Google Play Store vorbereiten — inklusive `eas.json`-Profil `playstore`, gesperrter unnötiger Android-Berechtigungen, sauber getrennter iOS/Android-Sprachdateien in allen 7 Sprachen (`de`, `en`, `es`, `fr`, `it`, `nl`, `lv`) und verifiziertem Release-AAB-Build.

## 2. Erledigte Änderungen & relevante Dateien
- `eas.json` — Profil `build.playstore` (`distribution: "store"`, `autoIncrement: false`, `android.buildType: "app-bundle"`) und `submit.playstore` (`serviceAccountKeyPath: "./google-service-account.json"`, `track: "internal"`) ergänzt.
- `app.json` — `expo.android.versionCode: 1`, `expo.android.blockedPermissions` (`RECORD_AUDIO`, `READ_MEDIA_VIDEO`, `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE`, `SYSTEM_ALERT_WINDOW`) sowie `expo-localization` `supportedLocales.android` (`en`, `de`, `es`, `fr`, `it`, `nl`, `lv`) ergänzt.
- `locales/{de,en,es,fr,it,nl,lv}.json` — Saubere Trennung in `"ios": {...}` und `"android": {"app_name": "Liftpictures"}` (behebt 21 Android-`lintVitalRelease` `ExtraTranslation`-Fehler, bei denen iOS-InfoPlist-Schlüssel zuvor in Android-`strings.xml` landeten).
- Lokaler Server-Release-Build verifiziert: `/var/lib/openbot/OpenBot/Shared/playstore/liftpictures/liftpictures-1.5.10-vc1-unsigned.aab` (26 MB, `arm64-v8a`, unsigniert).
- Store-Texte (alle 7 Sprachen 1:1 angeglichen an App Store), Formulare & Grafiken (512x512 Icon, 1024x500 Feature Graphic, 7 Screenshots 1080x1920): `/var/lib/openbot/OpenBot/Shared/playstore/liftpictures-store-eintrag.md` und `/var/lib/openbot/OpenBot/Shared/playstore/liftpictures/assets/`.

## 3. Datenbank, API & Rahmenbedingungen
- Keine Datenbankänderungen, keine In-App-Käufe / Abos (reine B2B-Betreiber-App, Login mit bestehendem Liftpictures-Konto).
- Expo-Projekt gehört `owner: "impressrank"` (`projectId: "fb8b5a24-9ecc-403d-bd2c-f73062d073f0"`). Für EAS-Cloud-Builds muss `eas-cli` als `impressrank` (oder mit `EXPO_TOKEN` von `impressrank`) angemeldet sein — nicht als `johndurden1`.

## 4. Prüf- und Testbefehle
- `npm run typecheck` (`tsc --noEmit`) — **0 Fehler** (29.12.2026).
- `CI=1 npx expo prebuild --platform android --no-install` — **OK** (`versionCode 1`, `versionName "1.5.10"`, alle 7 `values-b+*/strings.xml` sauber erzeugt).
- `./gradlew :app:bundleRelease --console=plain --no-daemon` — **BUILD SUCCESSFUL** (26 MB AAB, `arm64-v8a`, `lintVitalRelease` ohne Fehler).
- **Nicht auf dem Server geprüft:** App-Start auf echtem Android-Gerät, echte Upload-Signierung (EAS/Keystore), Push-Zustellung via FCM.

## 5. Offene Punkte / Nächste Schritte für Claude Code / John
1. **Entscheidung Play-Konto (John):** Soll Liftpictures ins bestehende Privatkonto „Schausteller Marketing“ (`kontakt@impress-rank.de`) oder in ein eigenes Organisationskonto für Liftpictures?
2. **Signiertes Release-AAB bauen:** Nach Kontoklärung mit EAS (`npx eas-cli build --platform android --profile playstore` als Konto `impressrank`) oder Upload-Keystore signieren.
3. **Play Console:** App anlegen, 7-sprachigen Store-Eintrag & Grafiken aus `Shared/playstore/liftpictures-store-eintrag.md` eintragen, Demo-Zugang für Google-App-Prüfung hinterlegen, signiertes AAB in den Internen Test laden.
4. **Grenzen:** Kein Merge auf `main`, kein geschlossener Test / Produktion / Einreichen zur Prüfung ohne Johns ausdrückliche Freigabe.

## 6. Stand nach lokaler Session
- *(Platzhalter für Rückmeldung aus Claude Code)*
