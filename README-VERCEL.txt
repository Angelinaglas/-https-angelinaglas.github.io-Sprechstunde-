================================================================================
  Sprechstunde – Deployment auf Vercel (statische HTML-Seite)
  Sanitätshaus Friedhoff
================================================================================

Dieser Ordner enthält alle Dateien für ein reines Static-Site-Deployment
ohne Build-Schritt (kein npm, kein Framework).

Enthaltene Dateien:
  - index.html              Hauptseite (Terminbuchung / Experten-Dashboard)
  - manifest.webmanifest    PWA-Manifest
  - service-worker.js       Offline-Cache für die PWA
  - icon-192.png            App-Icon 192×192
  - icon-512.png            App-Icon 512×512
  - vercel.json             Vercel-Konfiguration (kein Build, Root = Ausgabe)


--------------------------------------------------------------------------------
OPTION A: Deployment über GitHub (empfohlen)
--------------------------------------------------------------------------------

1. Neues GitHub-Repository anlegen (z. B. „sprechstunde-friedhoff“).

2. Nur den Inhalt dieses Ordners ins Repository pushen
   (nicht den Ordner selbst, sondern die Dateien direkt im Repo-Root).

3. Auf https://vercel.com → „Add New Project“ → GitHub-Repo verbinden.

4. WICHTIG – Projekt-Einstellungen in Vercel:

   Framework Preset:     Other
   Root Directory:       .  (leer lassen / Repository-Root)
   Build Command:        (LEER LASSEN – nichts eintragen)
   Output Directory:     .  (Punkt = aktuelles Verzeichnis)
   Install Command:      (LEER LASSEN)

5. „Deploy“ klicken.

6. Nach erfolgreichem Deploy ist die Seite unter der Vercel-URL erreichbar
   (z. B. https://sprechstunde-friedhoff.vercel.app).


--------------------------------------------------------------------------------
OPTION B: Deployment über Vercel CLI (ohne GitHub)
--------------------------------------------------------------------------------

1. Node.js muss installiert sein (https://nodejs.org).

2. PowerShell / Terminal öffnen:

   cd "C:\Users\glasa\Downloads\sprechstunde-vercel"

3. Einmalig bei Vercel anmelden und deployen:

   npx vercel

   (Folgen Sie den Fragen: Projekt verknüpfen oder neu anlegen.)

4. Produktions-Deployment:

   npx vercel --prod


--------------------------------------------------------------------------------
FEHLER BEHEBEN („No Production Deployment“ / Build Error)
--------------------------------------------------------------------------------

1. Im Vercel-Dashboard auf das fehlgeschlagene Deployment klicken.

2. Tab „Build Logs“ / „Deployment Logs“ öffnen und Fehlermeldung lesen.

   Häufige Ursachen:
   - Framework Preset steht auf Next.js, Vite o. Ä. → auf „Other“ stellen
   - Build Command ist gesetzt (z. B. „npm run build“) → komplett leeren
   - Output Directory zeigt auf „dist“ oder „public“ → auf „.“ setzen
   - Falscher Root Directory (Unterordner statt Repo-Root)

3. Unter Settings → General → Build & Development Settings korrigieren
   (siehe Werte unter Option A).

4. Redeploy auslösen:
   - Deployments → letztes Deployment → „Redeploy“
   - oder neuen Git-Push / erneut „npx vercel --prod“


--------------------------------------------------------------------------------
HINWEISE
--------------------------------------------------------------------------------

- Es gibt keinen Build-Schritt. Vercel liefert die Dateien direkt aus.
- vercel.json setzt für service-worker.js kurzes Caching (wichtig für PWA-Updates).
- Die Seite nutzt externe APIs (Firebase, Web3Forms etc.) – diese funktionieren
  unabhängig von Vercel, sofern die API-Keys in index.html korrekt sind.

================================================================================
