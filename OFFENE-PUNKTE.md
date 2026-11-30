# Offene Punkte

- Datenschutzerklärung, Abschnitt „Kurz-Check“ (Entwurf vom 21.11.2026), vom Anwalt prüfen lassen. Besonders: Rechtsgrundlage Gesundheitsdaten, Drittlandbezug Resend (USA), Löschfrist 6 Monate.
- Impressum vom Anwalt prüfen lassen.
- Sobald das Bundeszentralamt für Steuern eine Wirtschafts-Identifikationsnummer mitteilt: im Impressum unter „Steuerliche Angaben“ ergänzen.
- Zitat Dr. Sailer zur schriftlichen Freigabe schicken: „Ich arbeite mit Timo bei orthopädischen Fragen und komplexen Fällen zusammen. Diagnose und Behandlung bleiben dabei immer beim Arzt.“ Danach einschalten (index.html, SITE_CONFIG.sailerZitat = true).
- Newsletter: einschalten, sobald ein Anbieter steht (index.html, SITE_CONFIG.newsletter = true). Dann auch den ausgeblendeten Newsletter-Abschnitt in datenschutz.html wieder aktivieren und anpassen.
- Fragen und Antworten (FAQ): alle Antworten sind ENTWURF und müssen von Timo geprüft werden. Kündigungsregel ist eingetragen.
- Datenschutzerklärung (überarbeitet am 21.11.2026: Hosting Vercel, Resend, Frankfurt-Region) vom Anwalt prüfen lassen. Prüfen, ob die Auftragsverarbeitungsverträge vorliegen: Resend unter Settings → Documents herunterladen, Vercel-DPA ist Teil der Vercel-Bedingungen.
- Domain: erledigt am 2026-11-22. www.aristeiaconsulting.de ist mit Vercel verbunden (A @ 216.198.79.1, CNAME www), alle URLs umgestellt.
- Wenn sich Texte bei „Fragen und Antworten“ ändern: auch die strukturierten Daten (FAQPage im Kopf von index.html) und llms.txt anpassen.
- Hero-Video (6,4 MB) neu komprimieren, Ziel unter 2 MB. Lokal fehlt dafür ein Werkzeug (z. B. HandBrake oder ffmpeg).

- Google Search Console: Domain-Property aristeiaconsulting.de, einziger Inhaber timo@aristeiaconsulting.de (bestätigt über TXT google-site-verification=ad3Pan... bei IONOS, NICHT löschen). btimo2766@gmail.com am 2026-11-24 entfernt, dessen TXT-Eintrag gelöscht. Sitemap: Erfolgreich, 3 Seiten.
- Google-Unternehmensprofil: angelegt am 2026-11-23 (Konto timo@aristeiaconsulting.de, ARISTEIA Consulting, Kategorie Personal Trainer, Einzugsgebiet 8 Orte, Adresse ausgeblendet). Bestätigt (Stand 2026-11-30), live in Suche und Maps. Am 2026-11-30 ergänzt: neue Beschreibung (Ich-Form), Kategorien Gesundheitsberater + Ernährungsberater, LinkedIn, 5 eigene Leistungen. Logo (profilbild-1080x1080.png) am 2026-11-30 von Timo hochgeladen. Profil komplett.

## Auffindbarkeit (Stand 2026-11-24)
- Erledigt: Search Console, Sitemap (Datum aktualisiert), robots.txt, Seitentitel gekürzt ("Gesundheit für Unternehmer am Bodensee | ARISTEIA"), Hero-Video 5,9 -> 1,9 MB, alte vercel.app-Adresse leitet per 308 auf www.aristeiaconsulting.de.
- Google Analytics: AKTIV seit 2026-11-24 (Konto timo@aristeiaconsulting.de, Konto "ARISTEIA Consulting", Property www.aristeiaconsulting.de, Mess-ID G-FPV1WB0YBD). Lädt nur nach Zustimmung im Cookie-Banner, Widerruf über "Cookie-Einstellungen" im Footer. Datenweitergabe an Google aus, Google-Signale aus, Aufbewahrung 14 Monate, Datenverarbeitungsbedingungen (AVV) akzeptiert. OFFEN: neuen Abschnitt "Google Analytics" in datenschutz.html vom Anwalt gegenlesen lassen.
- Trustpilot: aktiv seit 2026-11-24 (ARISTEIA Consulting, timo@aristeiaconsulting.de). Bewertungslink für Kunden: https://de.trustpilot.com/evaluate/aristeiaconsulting.de, Profil: https://de.trustpilot.com/review/aristeiaconsulting.de. Link auf der Website erst einbauen, wenn erste Bewertungen da sind (ohne Trustpilot-Widget, wegen Datenschutz).
- Google-Bewertungen: Bewertungslink https://g.page/r/CQLa10vjqD33EBM/review an erste Kunden schicken.
- Bing Webmaster Tools: eingerichtet am 2026-11-24 mit timo@aristeiaconsulting.de (Google-Anmeldung), Import aus Search Console, Sitemap eingereicht, Startseite zur Indexierung eingereicht. Bing hat Lesezugriff auf die Search Console.
- PageSpeed Insights selbst prüfen: https://pagespeed.web.dev/analysis?url=https%3A%2F%2Fwww.aristeiaconsulting.de%2F

## Für den Anwalt: Datenschutzerklärung (Stand 24.11.2026) gegenlesen
Alte Fassung zum Vergleich: _archiv/datenschutz.vor-ergaenzung-2026-11-24.html
Neu oder geändert, bitte besonders prüfen:
1. Abschnitt 3 "Google Analytics" und der Cookie-Banner auf der Startseite (Texte, Gestaltung: beide Buttons gleich groß).
2. Abschnitt 3 "Kontakt per E-Mail" (Google Workspace als Auftragsverarbeiter, USA/DPF). Prüfen, ob der AV-Vertrag in Google Workspace aktiv ist.
3. Abschnitt 3 "Hosting": Speicherdauer der Server-Logs (Vercel Hobby: Laufzeit-Logs ca. 1 Stunde, Vercel-eigene Sicherheitslogs ggf. länger).
4. Abschnitt 5: Widerspruchsrecht Art. 21 hervorgehoben, Widerruf Art. 7 Abs. 3, zuständige Aufsichtsbehörde (LfDI Baden-Württemberg), Pflicht zur Angabe von Daten / keine automatisierte Entscheidung (Art. 13 Abs. 2 lit. e, f).
5. Durchgehend Ich-Form statt "wir/Betreiber".
Wichtig, außerhalb der Website: eigene Datenschutzinformation für Kunden (Gesundheitsdaten Art. 9, Blutwerte, WHOOP, WhatsApp Business, Zusammenarbeit mit Dr. Sailer, Einwilligungen). Abschnitt 7 der Website-Erklärung reicht dafür nicht.
