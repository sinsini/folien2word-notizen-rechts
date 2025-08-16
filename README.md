# PDF ➜ Word (Links 2 Folien, Rechts Notizen) — Streamlit-App

Diese App erzeugt aus einem Folien-PDF ein Word-Dokument (.docx) mit folgendem Layout:

- A4 Hochformat
- **Links:** zwei Folien (oben & unten), jeweils ≈ 1/4 der Seitenhöhe
- **Rechts:** durchgehende Notizspalte
- **Keine Linien/Rahmen**

## Schnell deployen (Streamlit Community Cloud — kostenlos)

1. Erstelle ein neues GitHub-Repository (public).
2. Lege die Dateien `app.py` und `requirements.txt` dort ab (genau wie hier).
3. Gehe zu https://share.streamlit.io (Streamlit Community Cloud), logge dich ein.
4. Klicke **New app** → wähle dein Repo, Branch (z. B. `main`) und Pfad `app.py` → **Deploy**.
5. Nach dem Start bekommst du eine **URL**, die du immer verwenden kannst.

### Hinweise
- Kein Poppler nötig (wir nutzen **PyMuPDF/pymupdf** zum Rendern der PDF-Seiten).
- Bei sehr großen PDFs DPI ggf. auf 150 reduzieren.
