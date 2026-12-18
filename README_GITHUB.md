# KRESZGO – APK készítése GitHub Actions segítségével

Ez a projekt GitHub Actions munkafolyamattal van előkészítve. Feltöltés után a GitHub felhőben lefordítja az alkalmazást, és letölthető APK-artifactot készít.

## Feltöltés telefonról
1. Hozz létre egy **Public** vagy **Private** új repositoryt a GitHubon (például `kreszgo`).
2. A ZIP-et csomagold ki a telefonodon.
3. A repository oldalán válaszd az **Add file → Upload files** lehetőséget, és töltsd fel a projekt fájljait/mappáit úgy, hogy a `build.gradle.kts`, `settings.gradle.kts`, `app/` és `.github/workflows/android.yml` a repository gyökerébe kerüljenek.
4. Commitold a feltöltést.
5. Nyisd meg az **Actions** fület. A **Build Android APK** workflow automatikusan elindul. Várd meg, amíg zöld pipát kapsz.
6. Nyisd meg a sikeres futást, majd az **Artifacts** résznél töltsd le a `KRESZGO-debug-apk` csomagot. A ZIP-ben találod az `app-debug.apk` fájlt.
7. Androidon nyisd meg az APK-t. Ha a telefon rákérdez, engedélyezd a böngészőnek/fájlkezelőnek az ismeretlen alkalmazások telepítését.

**Fontos:** az APK jelenleg tesztelési (debug) build. A projekt jelenlegi állapota prototípus, nem teljes KRESZ-tananyag és nem hivatalos vizsgafelkészítő. A tartalmat a hatályos jogszabályok és a hivatalos vizsgakövetelmények alapján kell tovább bővíteni és ellenőrizni.
