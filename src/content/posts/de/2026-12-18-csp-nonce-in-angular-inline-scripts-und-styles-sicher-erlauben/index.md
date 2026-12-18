---
title: "CSP Nonce in Angular: Inline Styles & Scripts sicher erlauben"
description: "Content Security Policy in Angular ohne unsafe-inline: So setzt du CSP Nonces mit ngCspNonce, CSP_NONCE, autoCsp und Angular SSR richtig ein"
author: "Robin Böhm"
published_at: 2026-12-18 11:00:00.000000Z
header_image: "./header.jpg"
categories: "angular security csp ssr typescript"
---

**TL;DR:** Angular fügt zur Laufzeit `<style>`-Elemente in die Seite ein – eine strikte Content Security Policy blockiert die, solange du kein `'unsafe-inline'` erlaubst. Die saubere Lösung ist eine Nonce pro Request, die du Angular über `ngCspNonce` oder den `CSP_NONCE` Token mitgibst. Mit Angular SSR ersetzt `server.ts` einen Platzhalter pro Response – in einer echten Angular-22-App getestet.

Du aktivierst endlich eine Content Security Policy, deployst – und die App ist plötzlich ungestylt. In der Browser-Konsole stapeln sich Meldungen wie „Refused to apply inline style because it violates the following Content Security Policy directive“. Der schnelle Fix, den man überall findet: `'unsafe-inline'` in `style-src` und `script-src` eintragen. Damit funktioniert alles wieder – aber dein wichtigster Schutz gegen Cross-Site Scripting (XSS) ist praktisch abgeschaltet.

Jakub Andrzejewski aus dem Nuxt-Team hat das Prinzip der CSP Nonce kürzlich sehr anschaulich für Nuxt erklärt (unsere Kollegen von vuejs.de haben dazu einen [eigenen Artikel](https://vuejs.de/artikel/csp-nonce-in-nuxt-inline-scripts-sicher-erlauben/)). In diesem Artikel übertragen wir das Konzept auf Angular: Wo erzeugt Angular überhaupt Inline-Code, welche Werkzeuge bringt das Framework mit, und wie setzt du das mit und ohne Server-Side Rendering sauber um?

## Die wichtigsten Punkte

- 🔐 **Nonce statt `unsafe-inline`**: Eine zufällige Nonce pro Request erlaubt nur deine eigenen Inline-Styles und -Scripts
- 🎯 **Zwei Wege in Angular**: `ngCspNonce` am Root-Element oder der `CSP_NONCE` Injection Token
- 🧱 **autoCsp für statisches Hosting**: Die Angular CLI erzeugt Hashes für Inline-Scripts beim Build
- 🌐 **SSR**: `ngCspNonce`-Platzhalter im Build, frische Nonce pro Response in `server.ts`
- ⚠️ **Caching beachten**: Eine gecachte Nonce ist keine Nonce mehr

## Was ist eine CSP Nonce?

Eine **Nonce** („number used once“) ist ein zufälliger Wert, den der Server für jeden Request neu erzeugt. Er taucht an zwei Stellen auf:

1. Im HTTP-Header: `Content-Security-Policy: script-src 'self' 'nonce-R4nd0m...'`
2. Im HTML an jedem erlaubten Inline-Element: `<script nonce="R4nd0m...">`

Der Browser führt Inline-Scripts und -Styles nur aus, wenn deren `nonce`-Attribut exakt zum Header passt. Ein Angreifer, der per XSS ein `<script>` einschleust, kennt die Nonce nicht – sie ist ja bei jedem Request anders. Sein Code wird blockiert.

Zum Vergleich die beiden üblichen Alternativen:

| Policy                         | Deine Inline-Styles/-Scripts | Eingeschleuster Code |
| ------------------------------ | ---------------------------- | -------------------- |
| `'unsafe-inline'`              | ✅ funktionieren             | ❌ läuft ebenfalls   |
| nur `'self'`                   | ❌ blockiert                 | ✅ blockiert         |
| `'self'` + `'nonce-…'`         | ✅ funktionieren             | ✅ blockiert         |

## Wo erzeugt Angular Inline-Code?

Bevor du eine Policy schreibst, musst du wissen, was Angular selbst inline in die Seite bringt:

- **Component Styles**: Angular fügt die Styles deiner Components zur Laufzeit als `<style>`-Elemente in den `<head>` ein. Das betrifft **jede** Angular-App.
- **Critical CSS Inlining**: Im Production Build inlined die CLI kritisches CSS und lädt das restliche Stylesheet über ein kleines Inline-Script nach.
- **Subresource Integrity**: Ist `subresourceIntegrity` aktiv, kommen ebenfalls Inline-Scripts dazu.
- **SSR mit Event Replay**: Bei Hydration mit Event Replay rendert Angular ein Inline-Script, das frühe Nutzer-Events aufzeichnet.

Die Angular-Dokumentation empfiehlt als Ausgangspunkt für eine neue App diese minimale Policy:

```text
default-src 'self'; style-src 'self' 'nonce-randomNonceGoesHere'; script-src 'self' 'nonce-randomNonceGoesHere';
```

Bleibt die Frage: Wie kommt die Nonce in Angular hinein?

## Variante 1: `ngCspNonce` am Root-Element

Die einfachste Variante: Du setzt das Attribut `ngCspNonce` auf das Root-Element deiner App. Angular liest es beim Bootstrap aus und versieht alle eigenen `<style>`-Elemente mit dieser Nonce. Auch die CLI nutzt den Wert für die Inline-Scripts des Critical CSS Inlinings.

Da `index.html` beim Build statisch erzeugt wird, setzt du dort einen Platzhalter:

```html
<!-- src/index.html -->
<!doctype html>
<html lang="de">
  <head>
    <meta charset="utf-8" />
    <title>Meine App</title>
    <base href="/" />
  </head>
  <body>
    <app-root ngCspNonce="__CSP_NONCE__"></app-root>
  </body>
</html>
```

Dein Server (oder eine Edge Function deines Hosters) ersetzt den Platzhalter dann bei **jeder Auslieferung** durch eine frische Nonce und setzt den passenden Header. Ein Beispiel mit Express 5 für eine reine Client-Side-App:

```typescript
// server.ts – liefert den Build aus dist/my-app/browser aus
import express from "express";
import { randomBytes } from "node:crypto";
import { readFile } from "node:fs/promises";
import { join } from "node:path";

const browserDistFolder = join(import.meta.dirname, "dist/my-app/browser");
const indexHtml = await readFile(join(browserDistFolder, "index.html"), "utf-8");

const app = express();

// JS, CSS und Assets – aber NICHT index.html
app.use(express.static(browserDistFolder, { index: false }));

app.get("/{*splat}", (_req, res) => {
  // 128 Bit aus einem kryptografisch sicheren Zufallsgenerator
  const nonce = randomBytes(16).toString("base64");

  res.setHeader(
    "Content-Security-Policy",
    [
      "default-src 'self'",
      `script-src 'self' 'nonce-${nonce}'`,
      `style-src 'self' 'nonce-${nonce}'`,
      "object-src 'none'",
      "base-uri 'self'",
    ].join("; "),
  );
  // Seiten mit Nonce dürfen nicht in Shared Caches landen
  res.setHeader("Cache-Control", "no-store");

  res.type("html").send(indexHtml.replaceAll("__CSP_NONCE__", nonce));
});

app.listen(4000, () => console.log("Server läuft auf http://localhost:4000"));
```

> **Wichtig:** Hinterlege niemals eine feste Nonce in `index.html`, wenn die Datei unverändert von einem statischen Hoster ausgeliefert wird. Eine Nonce, die für alle Nutzer gleich ist, bietet keinen Schutz.

## Variante 2: Der `CSP_NONCE` Injection Token

Wenn die Nonce zur Laufzeit im Browser verfügbar ist und du `index.html` lieber cachen möchtest, kannst du sie Angular auch per Dependency Injection übergeben:

```typescript
// main.ts
import { CSP_NONCE } from "@angular/core";
import { bootstrapApplication } from "@angular/platform-browser";
import { App } from "./app/app";
import { appConfig } from "./app/app.config";

// Wird z. B. von deiner Edge-Infrastruktur pro Response gesetzt
declare global {
  var cspNonce: string | undefined;
}

bootstrapApplication(App, {
  ...appConfig,
  providers: [...appConfig.providers, { provide: CSP_NONCE, useValue: globalThis.cspNonce ?? null }],
}).catch((err) => console.error(err));
```

Ein Haken: Die Nonce für das Critical CSS Inlining wird beim Rendern von `index.html` gebraucht – also bevor dein JavaScript läuft. Laut Angular-Doku solltest du `CSP_NONCE` deshalb **nicht** mit Critical CSS Inlining kombinieren und in diesem Fall `ngCspNonce` oder `autoCsp` verwenden.

## Variante 3: Statisches Hosting mit `autoCsp`

Was, wenn dein Hoster gar keine dynamischen Header oder Edge Functions erlaubt? Dann bietet die Angular CLI seit Version 19 `autoCsp`. Dabei berechnet die CLI beim Build Hashes aller Inline-Scripts und schreibt eine passende CSP als `<meta>`-Tag in `index.html`:

```json
{
  "projects": {
    "my-app": {
      "architect": {
        "build": {
          "options": {
            "security": {
              "autoCsp": true
            }
          }
        }
      }
    }
  }
}
```

Die generierte Policy nutzt `'strict-dynamic'` mit `sha256`-Hashes. Beachte die Einschränkungen:

- `autoCsp` deckt **nur Scripts** ab. Für die `<style>`-Elemente von Angular brauchst du ohne Nonce weiterhin `style-src 'self' 'unsafe-inline'` – das sendest du dann als HTTP-Header ohne `default-src` und `script-src`.
- Direktiven wie `frame-ancestors` und `report-uri` funktionieren nicht im `<meta>`-Tag.
- `autoCsp` funktioniert **nicht zusammen mit Server-Side Rendering**.

Unsicheres CSS ist deutlich weniger gefährlich als unsicheres JavaScript. Für viele statisch gehostete Apps ist `autoCsp` deshalb ein sehr guter Kompromiss.

## Variante 4: Angular SSR mit Nonce pro Request

Mit Angular SSR hast du ohnehin einen Server – die ideale Stelle, um pro Request eine Nonce zu erzeugen. Bevor wir loslegen, lohnt ein Blick darauf, wie die Angular CLI mit `ngCspNonce` umgeht: Beim Build kopiert sie den Wert des Attributs in **alle** Inline-Scripts, die sie selbst in `index.html` einfügt. Bei SSR sind das zum Beispiel der Event Dispatch Contract für Event Replay und das Script des Critical CSS Inlinings. Diese Scripts entstehen also beim Build – nicht pro Request.

Deshalb ist auch bei SSR das Platzhalter-Muster der robusteste Weg:

1. In `index.html` steht ein Platzhalter in `ngCspNonce`. Die CLI überträgt ihn beim Build auf alle Inline-Scripts.
2. Beim Rendern liest Angular den Platzhalter aus dem Root-Element und setzt ihn auch an die `<style>`-Elemente der Components und an das Event-Replay-Script.
3. `server.ts` ersetzt den Platzhalter im fertigen HTML durch eine frische Nonce und setzt den passenden Header.
4. Im Browser liest Angular beim Bootstrap die echte Nonce aus `ngCspNonce` – und nutzt sie für alle Styles, die später dazukommen, etwa für Lazy-loaded Components.

### Schritt 1: Platzhalter in `index.html`

```html
<!-- src/index.html -->
<body>
  <app-root ngCspNonce="CSP_NONCE_PLACEHOLDER"></app-root>
</body>
```

> **Tipp:** Wähle einen eigenen Platzhalter, der nirgendwo sonst in deinen Inhalten vorkommt. Der Server ersetzt jedes Vorkommen im HTML.

### Schritt 2: `server.ts`

Wir nehmen die `server.ts` aus dem Angular-SSR-Template und erweitern den Request Handler. Für HTML-Responses wird die Nonce erzeugt, eingesetzt und der CSP-Header gesetzt:

```typescript
// src/server.ts
import {
  AngularNodeAppEngine,
  createNodeRequestHandler,
  isMainModule,
  writeResponseToNodeResponse,
} from "@angular/ssr/node";
import express from "express";
import { randomBytes } from "node:crypto";
import { join } from "node:path";

// Muss exakt dem Wert von ngCspNonce in src/index.html entsprechen
const NONCE_PLACEHOLDER = "CSP_NONCE_PLACEHOLDER";

const browserDistFolder = join(import.meta.dirname, "../browser");

const app = express();
const angularApp = new AngularNodeAppEngine();

app.use(
  express.static(browserDistFolder, {
    maxAge: "1y",
    index: false,
    redirect: false,
  }),
);

app.use(async (req, res, next) => {
  try {
    const response = await angularApp.handle(req);
    if (!response) {
      return next();
    }

    const isHtml = response.headers.get("content-type")?.includes("text/html");
    if (!isHtml) {
      return await writeResponseToNodeResponse(response, res);
    }

    // 128 Bit aus einem kryptografisch sicheren Zufallsgenerator
    const nonce = randomBytes(16).toString("base64");
    const html = (await response.text()).replaceAll(NONCE_PLACEHOLDER, nonce);

    const headers = new Headers(response.headers);
    headers.delete("content-length");
    // Seiten mit Nonce dürfen nicht in Shared Caches landen
    headers.set("cache-control", "no-store");
    headers.set(
      "content-security-policy",
      [
        "default-src 'self'",
        `script-src 'self' 'nonce-${nonce}'`,
        `style-src 'self' 'nonce-${nonce}'`,
        "object-src 'none'",
        "base-uri 'self'",
      ].join("; "),
    );

    await writeResponseToNodeResponse(new Response(html, { status: response.status, headers }), res);
  } catch (error) {
    next(error);
  }
});

if (isMainModule(import.meta.url)) {
  const port = process.env["PORT"] || 4000;
  app.listen(port, () => {
    console.log(`Node Express server listening on http://localhost:${port}`);
  });
}

export const reqHandler = createNodeRequestHandler(app);
```

Weitere Änderungen brauchst du nicht – kein zusätzlicher Provider, keine Änderung an deinen Components. Angular liest `CSP_NONCE` standardmäßig aus dem `ngCspNonce`-Attribut, sowohl auf dem Server als auch im Browser.

Ein Trade-off: Weil wir das HTML vor dem Senden komplett lesen, verlierst du das Streaming der Response. Für die meisten Apps ist das vernachlässigbar, da Angular SSR das HTML ohnehin vollständig rendert, bevor es gesendet wird.

### Getestet: Was im Browser ankommt

Wir haben das Setup mit einer frischen Angular-22-App inklusive Event Replay, Critical CSS Inlining und einer Lazy-loaded Route geprüft. Das gerenderte HTML sieht (gekürzt) so aus:

```html
<link rel="stylesheet" href="styles-5INURTSO.css" nonce="C0nyfCM7T2AubGStYkcTSg==" media="print" />
<style nonce="C0nyfCM7T2AubGStYkcTSg==" ng-app-id="ng">…</style>
<script id="ng-event-dispatch-contract" nonce="C0nyfCM7T2AubGStYkcTSg==">…</script>
<app-root ngcspnonce="C0nyfCM7T2AubGStYkcTSg==" ng-server-context="ssr">…</app-root>
```

In der Browser-Konsole gab es keinen einzigen CSP-Verstoß: Hydration, Event Replay und die Styles der Lazy Route funktionieren. Ein nachträglich per JavaScript eingeschleustes `<style>`-Element ohne Nonce blockiert der Browser dagegen zuverlässig – genau so soll es sein.

> **Achtung bei Prerendering:** Prerenderte Seiten (`RenderMode.Prerender`) enthalten den Platzhalter ebenfalls. Werden sie über deinen Express-Server ausgeliefert, kümmert sich der Handler darum. Liegen sie dagegen direkt auf einem CDN, muss die Ersetzung an der Edge passieren – sonst bleibt der Platzhalter stehen und die Styles werden blockiert.

## Typische Stolperfallen

### ❌ Nonce wird gecacht

Die häufigste Falle: Ein CDN oder Reverse Proxy cacht die HTML-Seite inklusive Nonce. Alle Nutzer bekommen dann denselben Wert. Erzeuge Nonces deshalb möglichst nah an der Auslieferung (Origin oder Edge), und sorge mit `Cache-Control` dafür, dass Seiten mit Nonce nicht in Shared Caches landen.

### ❌ Nonce mit unsicherem Zufall

`Math.random()` ist vorhersagbar. Nutze immer `crypto.randomBytes()` (Node.js) oder `crypto.getRandomValues()` (Web Crypto, z. B. in Edge Functions) mit mindestens 128 Bit.

### ❌ `'unsafe-inline'` „zur Sicherheit“ zusätzlich

Moderne Browser ignorieren `'unsafe-inline'`, sobald eine Nonce in derselben Direktive steht. Es bringt also nichts, verwirrt aber beim Lesen der Policy. Nur als Fallback für sehr alte Browser kann es sinnvoll sein.

### ❌ `style`-Attribute im SSR-Output

`[style.width.px]`-Bindings setzt Angular im Browser über das CSSOM – das erlaubt CSP. Beim Server-Side Rendering landen sie aber als `style="…"`-Attribut im HTML, und Attribute können keine Nonce tragen. Wenn die Konsole Verstöße für Inline-Style-Attribute meldet, ergänze gezielt `style-src-attr 'unsafe-inline'`. Das ist deutlich weniger riskant als `'unsafe-inline'` für Scripts.

### ✅ Erst beobachten, dann blockieren

Rolle deine Policy zuerst als `Content-Security-Policy-Report-Only` aus. Der Browser meldet dann Verstöße in der Konsole (oder an einen `report-to`-Endpunkt), blockiert aber noch nichts. So findest du Drittanbieter-Scripts, Fonts oder Analytics, die du vergessen hast – bevor deine Nutzer es merken.

```typescript
// In server.ts: zum Testen nur berichten, nicht blockieren
res.setHeader(
  "Content-Security-Policy-Report-Only",
  `default-src 'self'; script-src 'self' 'nonce-${nonce}'; style-src 'self' 'nonce-${nonce}'`,
);
```

## Welche Variante passt zu mir?

| Setup                                   | Empfehlung                                            |
| --------------------------------------- | ----------------------------------------------------- |
| Angular SSR (Node, Express, Edge)       | Platzhalter + Nonce pro Response (Variante 4)         |
| Client-Side App mit eigenem Server      | `ngCspNonce` + Platzhalter-Ersetzung (Variante 1)     |
| Edge Functions (z. B. CDN Worker)       | `ngCspNonce`-Platzhalter an der Edge ersetzen         |
| Rein statisches Hosting                 | `autoCsp` + `style-src 'self' 'unsafe-inline'`        |

## Fazit

Eine Content Security Policy ist eine der wirksamsten Maßnahmen gegen XSS – aber nur, wenn sie ohne `'unsafe-inline'` für Scripts auskommt. Angular macht dir das inzwischen leicht: `ngCspNonce` und `CSP_NONCE` versorgen das Framework mit deiner Nonce, `autoCsp` deckt statisches Hosting ab, und mit einem Platzhalter in `ngCspNonce` plus wenigen Zeilen in `server.ts` bekommt auch deine SSR-App eine Nonce pro Request.

Die wichtigsten Regeln noch einmal: Nonce pro Request, kryptografisch sicher, niemals cachen – und vor dem Scharfschalten im Report-Only-Modus testen.

Passend dazu: In unserem [Security Advisory zu Angular Core und SSR](/artikel/security-advisory-kritische-sicherheitsluecken-in-angular-core-und-ssr/) erfährst du, warum Defense in Depth gerade bei SSR-Apps so wichtig ist.

## Nächste Schritte

Möchtest du Angular-Anwendungen sicher, performant und mit Server-Side Rendering in Produktion bringen? In unseren Angular-Schulungen zeigen wir dir Security Best Practices, SSR und moderne Architektur – von den Grundlagen bis zu fortgeschrittenen Patterns.

## Quellen & Weiterführende Links

- 📰 [Jakub Andrzejewski: How to safely allow inline scripts without breaking security with CSP Nonce](https://dev.to/jacobandrewsky/how-to-safely-allow-inline-scripts-without-breaking-security-with-csp-nonce-3a2j)
- 📚 [Angular Docs: Security – Content Security Policy](https://angular.dev/best-practices/security#content-security-policy)
- 📚 [Angular Docs: Server-Side Rendering – Request und Response Tokens](https://angular.dev/guide/ssr)
- 📚 [MDN: Content-Security-Policy](https://developer.mozilla.org/de/docs/Web/HTTP/Reference/Headers/Content-Security-Policy)
- 🎓 [Angular Schulungen bei angular.de](https://angular.de/schulungen/) – Vertiefe dein Wissen mit unseren professionellen Angular-Trainings.
