# PDF Summarizer – Backend

ASP.NET-Core-Web-API, die hochgeladene PDFs (z. B. Vorlesungsfolien) per KI in strukturierte, klausurtaugliche Lernzusammenfassungen umwandelt und das Ergebnis als JSON und als formatiertes PDF ausgibt.

Das Frontend dazu: **[PDFSummarizer](https://github.com/Daweenci/PDFSummarizer)** (Chrome-Erweiterung)

**Stack:** C# · .NET 9 · ASP.NET Core Web API · PdfPig · Google Gemini API · Blazor-Komponenten (HtmlRenderer) · Playwright · Swagger

---

## Ablauf

```
POST /summary (multipart, Header "apiKey")
      │
      ▼
ApiKeyMiddleware ──▶ SummaryController
                          │ 1. Text aus allen PDFs extrahieren (PdfPig)
                          │ 2. Dateien parallel zusammenfassen (Task.WhenAll, Reihenfolge bleibt erhalten)
                          ▼
                  GeminiSummarizerService
                          │ lange Texte in Chunks aufteilen; bereits behandelte
                          │ Themen werden mitgegeben, damit nichts doppelt vorkommt
                          ▼
                  Zusammenführen ──▶ PDFService: Blazor-Komponente → HTML → PDF (Playwright)
```

- **Strukturierte KI-Antworten**: Das Modell liefert ein festes JSON-Format (`{"summary":[{"topic": …, "points": […]}]}`), das direkt deserialisiert und zwischen Chunks und Dateien zusammengeführt wird.
- **Eigener API-Key pro Anfrage**: Eine Middleware liest den Key aus dem Request-Header. Der Server selbst speichert keinen Key.
- **Austauschbares KI-Backend**: Die Zusammenfassung läuft über das Interface `ISummarizerService`. Implementiert sind Gemini (aktiv) und OpenAI. Gewechselt wird über die Dependency Injection.
- **PDF-Export**: Die Zusammenfassung wird mit einer Razor-Komponente serverseitig zu HTML gerendert und mit Playwright als A4-PDF gespeichert.

## Projektstruktur

```
.
├── PDFSummarizerBE/      # Web-API: Program.cs, SummaryController, CORS für die Extension
├── SumarizerService/     # KI-Anbindung: Gemini- und OpenAI-Service, Middleware, Modelle
└── PDFService/           # PDF-Erzeugung: Razor-Komponente + Playwright
```

## Lokal starten

**Voraussetzungen:** .NET 9 SDK

```bash
dotnet run --project PDFSummarizerBE --launch-profile https
```

Die API läuft dann unter `https://localhost:7133`, die Swagger-UI unter `/swagger`. Beim ersten PDF-Export lädt Playwright automatisch einen Browser herunter.

## Status

Prototyp. Die Pipeline funktioniert von der Datei bis zum fertigen PDF. Geplant sind ein konfigurierbarer Speicherort für das PDF und die Aufgaben-Generierung, die in der Extension schon vorgesehen ist.
