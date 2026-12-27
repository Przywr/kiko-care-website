# kiko-care.com

Website der iPhone-App Kiko Care: Startseite, Support, Datenschutz, Nutzungsbedingungen, Impressum. Deutsch unter `/`, Englisch unter `/en/`.

Reines statisches HTML mit einer CSS-Datei (`assets/style.css`, Farben aus `docs/design/design-system.md` der App). Kein Build, kein JavaScript, keine Cookies, keine externen Ressourcen. Die Schrift Nunito liegt in `assets/fonts/` (Lizenz: `OFL.txt`).

## URLs für App Store Connect

| Feld | Deutsch | Englisch |
|---|---|---|
| Marketing-URL | https://kiko-care.com/ | https://kiko-care.com/en/ |
| Support-URL | https://kiko-care.com/support/ | https://kiko-care.com/en/support/ |
| Datenschutzrichtlinie-URL | https://kiko-care.com/datenschutz/ | https://kiko-care.com/en/privacy/ |
| Nutzungsbedingungen (Beschreibung, RevenueCat-Paywall) | https://kiko-care.com/nutzungsbedingungen/ | https://kiko-care.com/en/terms/ |
| Impressum | https://kiko-care.com/impressum/ | https://kiko-care.com/en/imprint/ |

Jede Seite gibt es doppelt; beide verweisen per `hreflang` aufeinander. Änderungen immer in beiden Fassungen machen. Neue Seiten auch in die Fußzeile und in `sitemap.xml` eintragen.

Die App verlinkt Support, Datenschutz und Nutzungsbedingungen (`lib/core/constants/legal_urls.dart`). Diese Adressen nicht ändern.

## Lokal ansehen

```bash
python3 -m http.server 8000
# http://localhost:8000
```

Die Links beginnen mit `/` und funktionieren deshalb nur ab dem Wurzelordner, nicht unter `jxlian02.github.io/<repo>/`.

## Veröffentlichen (GitHub Pages)

1. Öffentliches Repo anlegen und `main` pushen.
2. Settings › Pages: „Deploy from a branch“, `main`, `/ (root)`.
3. Custom domain `kiko-care.com` (steht in `CNAME`), nach dem Zertifikat „Enforce HTTPS“ anhaken.
4. Domain gegen Übernahme sichern: GitHub-Konto › Settings › Pages › „Add a domain“, TXT-Eintrag bei IONOS setzen.

Die A-Einträge der Domain zeigen schon auf GitHub Pages, die MX-Einträge auf IONOS (Stand 27.12.2026). Für `www` braucht es noch einen CNAME auf `jxlian02.github.io`, falls er fehlt.

## Vor dem Launch offen

- [ ] **Rechtstexte prüfen lassen.** Sie sind aus dem tatsächlichen Datenfluss der App geschrieben, aber nicht anwaltlich geprüft.
- [ ] Datenschutzerklärung mit der echten Einrichtung abgleichen: Supabase-Projekt in Frankfurt (eu-central-1)? Postfach bei IONOS?
- [ ] Auftragsverarbeitungsverträge mit Supabase, RevenueCat und IONOS abschließen.
- [ ] Klären, ob der Impressumservice auch Kiko Care und diese Domain abdeckt.
- [ ] Postfach `info@kiko-care.com` testen.
- [ ] Links zu Nutzungsbedingungen und Datenschutz in der RevenueCat-Paywall eintragen.
- [ ] Sobald die App live ist: „Bald im App Store“ in `index.html` und `en/index.html` durch das offizielle Apple-Badge mit Link ersetzen und `apple-itunes-app` einkommentieren.
- [ ] Optional: Nunito fest in die App einbauen. Dann entfällt der Google-Abschnitt in der Datenschutzerklärung.
