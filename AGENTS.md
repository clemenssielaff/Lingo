# Lingo – Android Vokabeltrainer

**Projektname:** Lingo  
**Zweck:** Android-App zum Sprachenlernen (Vokabeltrainer)  
**Aktueller Stand:** One-Shot-Implementierung aus einem Prompt – **Wird komplett re-designt**  
**Status:** Lebendes Dokument – wird bei jeder Architekturänderung aktualisiert

---

## 🏗️ ARCHITEKTUR (AKTUELL)

### Tech-Stack
- **Kotlin 2.0** (Java 17) | **Gradle 8.10.2** (Kotlin DSL)
- **Android:** minSdk 24 (Android 7.0) | targetSdk 34 | compileSdk 35
- **UI:** Jetpack Compose + Material 3 + Navigation Compose
- **Architektur:** MVVM (ViewModel + Repository-Pattern)
- **Daten:** Room (SQLite) mit Coroutines-Flows

### Projektstruktur
```
app/src/main/java/com/clemenssielaff/lingo/
├── LingoApplication.kt      # Application-Klasse (Singleton für DB & Repository)
├── MainActivity.kt          # Compose-Einstieg, Theme
├── data/
│   ├── Word.kt              # Room-Entity (id, term, translation, example, language, timesCorrect/Wrong, isSample)
│   ├── Meta.kt              # Room-Entity für Metadaten (id, value)
│   ├── WordDao.kt           # Datenbankzugriff (Flows + suspend-Funktionen)
│   ├── AppDatabase.kt       # Room-DB (v2, Migration 1→2: isSample-Flag + meta-Tabelle)
│   └── WordRepository.kt    # Business-Logik, Seeding (sampleWords, SEED_VERSION=2)
└── ui/
    ├── LingoViewModel.kt    # ViewModel mit StateFlows für UI-State
    ├── LingoApp.kt          # NavHost (home → practice/add)
    ├── theme/Theme.kt       # Material-3 Farbschema
    └── screens/
        ├── HomeScreen.kt     # Vokabelliste mit FAB (Üben/+) 
        ├── PracticeScreen.kt # Karteikarten-Modus (flippbar, Gewusst/Nochmal)
        └── AddWordScreen.kt  # Formular für neue Vokabeln
```

### Datenmodell
- **Word:** Vokabel mit Begriff, Übersetzung, Beispielsatz, Sprachcode (default: "ko"), Lernstatistik (timesCorrect/timesWrong), isSample-Flag
- **Meta:** Key-Value-Speicher für App-Metadaten (z. B. seedVersion)

### Navigation
- **home** (Start): Vokabelliste anzeigen, löschen, Üben/Neue Vokabel starten
- **practice**: Karteikarten durchgehen (basierend auf Fehlerquote: `timesWrong / (timesWrong + timesCorrect)`)
- **add**: Neue Vokabel hinzufügen

### Seeding-Mechanismus
- Beim ersten Start: 10 koreanische Beispiel-Vokabeln einfügen (isSample=true)
- Bei Seed-Update: Nur `isSample=true`-Vokabeln löschen, neue einfügen, Nutzerdaten bleiben erhalten
- Steuerung über `meta.seedVersion` vs. `WordRepository.SEED_VERSION`

### UI-State-Management
- ViewModel → Repository → DAO (Flows) → Room
- StateFlows mit `stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000))`
- Keine direkte UI-State-Klasse, sondern direkte Flow-Nutzung

---

## 🔧 BUILD & DEPLOY

### Build (im Dev-Container)
```bash
./gradlew assembleDebug
```

### Deploy (auf verbundene Tablet)
```bash
# Nur wenn Tablet per USB/ADB verbunden ist:
./scripts/deploy.sh
```
*Build im Container, Installation per `adb install -r` auf dem Host*

---

## 📝 ARCHITEKTUR-HISTORIE (Lebendige Dokumentation)

### 2026-11-14 – Initialer One-Shot-Zustand
- **Erstellt:** Vollständige App aus einem Prompt generiert
- **Architektur:** MVVM + Room + Compose (Standard-Setup)
- **Sprache:** Koreanisch (ko) als Default, 10 Beispiel-Vokabeln
- **Features:** Vokabelverwaltung, Karteikarten-Übung mit einfacher Fehlerquote-Logik
- **DB-Version:** 2 (Migration 1→2 fügte isSample-Flag und meta-Tabelle hinzu)

### Geplante Änderungen (für Re-Design) – NOCH NICHT UMGESETZT
*(Hier werden zukünftige Änderungen dokumentiert, sobald sie umgesetzt werden)*

---

## 🎯 ZIELZUSTAND (Vision für Re-Design)

- **Mehrsprachig:** Beliebig viele Sprachen, Sprachauswahl
- **Kategorien/Stapel:** Vokabeln nach Themen/Kategorien gruppieren
- **Fortgeschrittene Lernlogik:** Echte Spaced-Repetition (z. B. Anki-Algorithmus)
- **Datenmanagement:** Import/Export (JSON/CSV), Backup/Sync
- **UI:** Widget, Quick-Settings-Kachel für Schnellzugriff

---

*Letzte Aktualisierung: 2026-11-14 – Initialer One-Shot-Zustand dokumentiert*
