# Shopware Virtual Try-On App

Diese App ermöglicht Kunden eine virtuelle Anprobe von Sportbekleidung direkt im Shopware-Store.

## 🚀 Hosting auf Vercel (Kostenlos & Empfohlen)

Da die App `.tsx` Dateien verwendet, benötigt Vercel einen Build-Schritt mit Vite. Ich habe alles dafür vorbereitet.

1.  **Dateien hochladen:** Lade alle Dateien (inklusive der neuen `package.json` und `vite.config.ts`) in dein GitHub Repository.
2.  **Vercel Projekt anlegen:** Verbinde das Repo mit Vercel.
3.  **Einstellungen:** Vercel erkennt automatisch, dass es ein "Vite" Projekt ist.
4.  **Environment Variable (WICHTIG):** 
    *   Gehe in Vercel zu **Settings > Environment Variables**.
    *   Key: `API_KEY`
    *   Value: (Dein Gemini API Key von aistudio.google.com)
    *   Klicke auf **Add**.
5.  **Deploy:** Starte den Deployment-Prozess erneut.

## 🛒 Einbindung in Shopware 6

Füge einen HTML-Block in deine Erlebniswelt ein:

```html
<div style="width: 100%; height: 800px; overflow: hidden; border-radius: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.1);">
  <iframe 
    src="https://DEINE-APP.vercel.app" 
    width="100%" 
    height="100%" 
    style="border: none;"
    allow="camera">
  </iframe>
</div>
```

## ⚠️ Hinweis zum Fehler "node-domexception"
Diese Meldung ist lediglich eine **Warnung** von npm und verhindert den Build normalerweise nicht. Wenn der Build trotzdem abbricht, lag es am fehlenden Build-Befehl – dies habe ich durch die neue `package.json` nun behoben. Vercel führt jetzt `npm run build` aus, was die App korrekt für den Browser vorbereitet.
