---
title: "Signal Forms stylen & lokale KI mit Gemini Nano in Angular"
description: "Angular Signal Forms automatisch stylen und Gemini Nano lokal im Browser nutzen: Praxis-Guide mit Status-Klassen, Prompt API Service und KI-Formularhilfe"
author: "Robin Böhm"
published_at: 2026-12-18 10:00:00.000000Z
header_image: "./header.jpg"
categories: "angular signals forms ai-development typescript"
---

**TL;DR:** Signal Forms setzen keine `ng-*` Klassen mehr automatisch – mit `provideSignalFormsConfig()` und `NG_STATUS_CLASSES` holst du sie dir zurück oder definierst eigene Status-Klassen. Und mit der Prompt API in Chrome läuft Gemini Nano direkt im Browser: kostenlos, ohne API-Key und ohne dass Formulardaten dein Gerät verlassen.

Das Angular-Team hat im Angular Blog unter dem Titel „AI Training, Local Gemini, and Styling Signal Forms“ mehrere Community-Beiträge vorgestellt. Fanis Prodromou zeigte, wie man Formular-Zustände mit Signal Forms automatisch stylt. Daniel Herrera Sanchez stellte „Mind Palace AI“ vor, eine Gedächtnistraining-App mit Angular und Gemini. Und Mariano Alvarez erklärte, wie du Halluzinationen der Gemini CLI in Angular-Projekten reduzierst und Gemini kostenlos lokal im Browser betreibst.

Auf den ersten Blick sind das drei getrennte Themen. In der Praxis passen sie aber gut zusammen: Ein Formular, das seinen Zustand sauber visuell zeigt, und eine lokale KI, die dem Nutzer beim Ausfüllen hilft. Genau das bauen wir in diesem Artikel – mit Angular 22 und den aktuellen, stabilen APIs.

## Die wichtigsten Punkte

- 🎨 **Status-Klassen**: Signal Forms setzen standardmäßig keine `ng-valid`/`ng-invalid` Klassen – eine Zeile Config ändert das
- 🧩 **Eigene Klassen**: Über Predicate-Funktionen definierst du semantische Klassen wie `field-error` statt CSS-Kombinationen
- 🤖 **Lokale KI**: Gemini Nano läuft über die Prompt API direkt in Chrome – ohne Server, ohne Kosten pro Token
- 🔒 **Datenschutz**: Die Eingaben bleiben auf dem Gerät – praktisch, wenn Formulare personenbezogene Daten enthalten
- 🧠 **Weniger Halluzinationen**: Mit `GEMINI.md` und dem Angular CLI MCP Server bekommt die Gemini CLI echten Projektkontext

## Teil 1: Signal Forms automatisch stylen

### Das Problem: Wo sind meine `ng-invalid` Klassen?

Wer von Reactive Forms oder Template-driven Forms kommt, kennt das: Angular hängt an jedes Formularelement Klassen wie `ng-valid`, `ng-invalid`, `ng-touched` oder `ng-dirty`. Darauf bauen unzählige Stylesheets auf.

Signal Forms machen das bewusst nicht mehr automatisch. Der Zustand eines Feldes steckt in Signals (`touched()`, `invalid()`, `dirty()` …), und du entscheidest selbst, was davon im DOM landet. Das ist sauberer – aber bei der Migration bricht erst einmal das Styling.

### ❌ Nicht empfohlen: Klassen manuell an jedes Feld binden

```html
<input
  type="email"
  [formField]="signupForm.email"
  [class.is-invalid]="signupForm.email().touched() && signupForm.email().invalid()"
/>
```

Das funktioniert, wird aber bei 20 Feldern schnell unübersichtlich – und jede Komponente macht es ein bisschen anders.

### ✅ Empfohlen: Status-Klassen global konfigurieren

Seit Angular 22 gibt es mit `provideSignalFormsConfig()` eine zentrale Stelle dafür. Für die klassischen Klassen bringt Angular direkt ein Preset mit:

```typescript
// main.ts
import { bootstrapApplication } from "@angular/platform-browser";
import { provideSignalFormsConfig } from "@angular/forms/signals";
import { NG_STATUS_CLASSES } from "@angular/forms/signals/compat";
import { App } from "./app/app";

bootstrapApplication(App, {
  providers: [provideSignalFormsConfig({ classes: NG_STATUS_CLASSES })],
}).catch((err) => console.error(err));
```

Damit funktionieren deine bestehenden Styles für `.ng-invalid.ng-touched` wieder – ideal für eine schrittweise Migration von Reactive Forms.

### Eigene, semantische Status-Klassen

Noch eleganter ist es, eigene Klassen zu definieren. `classes` ist eine Map von Klassennamen auf Predicate-Funktionen. Jede Funktion bekommt ein `FormFieldBinding` und liefert `true` oder `false`. Über `state` (ein Signal) kommst du an den Zustand des Feldes:

```typescript
// app.config.ts
import { ApplicationConfig } from "@angular/core";
import { provideSignalFormsConfig } from "@angular/forms/signals";

export const appConfig: ApplicationConfig = {
  providers: [
    provideSignalFormsConfig({
      classes: {
        // Fehler erst anzeigen, wenn der Nutzer das Feld verlassen hat
        "field-error": ({ state }) => state().touched() && state().invalid(),
        "field-success": ({ state }) => state().dirty() && state().valid(),
        "field-pending": ({ state }) => state().pending(),
      },
    }),
  ],
};
```

Der Vorteil: Die Logik „wann ist ein Feld wirklich fehlerhaft?“ steht genau einmal in deiner App. Das CSS wird dadurch trivial:

```css
/* styles.css */
input.field-error,
textarea.field-error {
  border-color: #dc2626;
  box-shadow: 0 0 0 3px rgb(220 38 38 / 0.15);
}

input.field-success,
textarea.field-success {
  border-color: #16a34a;
}

input.field-pending {
  background-image: url("/assets/spinner.svg");
  background-repeat: no-repeat;
  background-position: right 0.5rem center;
}
```

Weil die Klassen aus Signals abgeleitet werden, aktualisieren sie sich automatisch und fein-granular – auch mit `ChangeDetectionStrategy.OnPush` und zoneless.

## Teil 2: Gemini Nano lokal im Browser

### Was ist die Prompt API?

Chrome bringt mit Gemini Nano ein kleines Sprachmodell mit, das direkt auf dem Gerät läuft. Über die **Prompt API** (`LanguageModel`) sprichst du es aus JavaScript an. Seit Chrome 148 ist die API für Webseiten verfügbar, ohne Origin Trial.

Das bringt dir:

- **Keine Kosten pro Request** – kein API-Key, kein Backend
- **Datenschutz** – die Eingaben verlassen das Gerät nicht
- **Offline-fähig** – nach dem einmaligen Modell-Download

Es gibt aber auch Einschränkungen, die du kennen solltest:

- Aktuell nur **Chrome auf dem Desktop** (bzw. Chromebook Plus) – nicht auf Android oder iOS
- Das Modell wird beim ersten Mal heruntergeladen; Chrome braucht dafür mindestens 22 GB freien Speicher auf dem Profil-Laufwerk und eine Verbindung ohne Volumenbegrenzung
- Als Sprachen werden aktuell `en`, `de`, `es`, `fr` und `ja` unterstützt
- Gemini Nano ist ein kleines Modell – für kurze, klar umrissene Aufgaben super, für komplexes Reasoning nicht

Lokale KI ist also ein **Progressive Enhancement**: Deine App muss auch ohne funktionieren.

### TypeScript-Typen einrichten

Die Typen für die Built-in AI APIs gibt es als eigenes Paket:

```bash
# Typen für LanguageModel, Summarizer, Writer & Co.
npm install --save-dev @types/dom-chromium-ai
```

Da Angular-Projekte in `tsconfig.app.json` mit einer expliziten `types`-Liste arbeiten (und TypeScript 6 `types` ohnehin standardmäßig leer lässt), musst du das Paket dort eintragen:

```json
{
  "compilerOptions": {
    "types": ["dom-chromium-ai"]
  }
}
```

### Ein Signal-basierter `LocalAiService`

Wir kapseln die Prompt API in einem Service, der seinen Zustand als Signals bereitstellt. So kann jede Komponente reaktiv darauf reagieren, ob KI verfügbar ist, gerade heruntergeladen wird oder antwortet.

```typescript
// local-ai.service.ts
import { Injectable, computed, signal } from "@angular/core";

export type LocalAiStatus = Availability | "unsupported";

const MODEL_OPTIONS: LanguageModelCreateCoreOptions = {
  expectedInputs: [{ type: "text", languages: ["de"] }],
  expectedOutputs: [{ type: "text", languages: ["de"] }],
};

@Injectable({ providedIn: "root" })
export class LocalAiService {
  private session: LanguageModel | null = null;

  readonly status = signal<LocalAiStatus>("unsupported");
  readonly downloadProgress = signal(0);
  readonly isUsable = computed(() => {
    const status = this.status();
    return status !== "unsupported" && status !== "unavailable";
  });

  constructor() {
    void this.checkAvailability();
  }

  private async checkAvailability(): Promise<void> {
    // Feature Detection: Kein Chrome, kein Desktop oder SSR → kein LanguageModel
    if (typeof LanguageModel === "undefined") {
      return;
    }
    this.status.set(await LanguageModel.availability(MODEL_OPTIONS));
  }

  /**
   * Muss aus einem User-Event (z. B. Klick) aufgerufen werden,
   * weil der Modell-Download eine User-Aktivierung braucht.
   */
  private async getSession(): Promise<LanguageModel> {
    if (this.session) {
      return this.session;
    }

    this.session = await LanguageModel.create({
      ...MODEL_OPTIONS,
      initialPrompts: [
        {
          role: "system",
          content:
            "Du hilfst beim Formulieren von Kundenfeedback. Antworte immer auf Deutsch, " +
            "sachlich und freundlich. Gib nur den verbesserten Text zurück, ohne Einleitung.",
        },
      ],
      monitor: (monitor) => {
        monitor.addEventListener("downloadprogress", (event) => {
          this.status.set("downloading");
          this.downloadProgress.set(Math.round(event.loaded * 100));
        });
      },
    });

    this.status.set("available");
    return this.session;
  }

  async *improveText(text: string, signal?: AbortSignal): AsyncGenerator<string> {
    const session = await this.getSession();
    const stream = session.promptStreaming(
      `Verbessere diesen Text sprachlich, ohne den Inhalt zu verändern:\n\n${text}`,
      { signal },
    );

    for await (const chunk of stream) {
      yield chunk;
    }
  }

  destroy(): void {
    this.session?.destroy();
    this.session = null;
  }
}
```

Ein paar Details, die in der Praxis wichtig sind:

- **Feature Detection**: `typeof LanguageModel === "undefined"` schützt dich in Firefox, Safari, auf Mobilgeräten und beim Server-Side Rendering.
- **Gleiche Optionen**: Übergib `availability()` dieselben `expectedInputs`/`expectedOutputs` wie `create()` – sonst bekommst du ein falsches Ergebnis.
- **User-Aktivierung**: Wenn der Status `downloadable` ist, startet `create()` den Download. Das klappt nur innerhalb einer Nutzer-Interaktion, also z. B. in einem Click-Handler.
- **Streaming**: `promptStreaming()` liefert einen `ReadableStream<string>`, den du mit `for await` lesen kannst. Die Chunks sind Teilstücke der Antwort – wir hängen sie aneinander.

## Teil 3: Alles zusammen – ein Feedback-Formular mit KI-Hilfe

Jetzt kombinieren wir beides: ein Signal Form mit unseren globalen Status-Klassen und einen Button „Text verbessern“, der nur erscheint, wenn lokale KI verfügbar ist.

```typescript
// feedback-form.ts
import { ChangeDetectionStrategy, Component, inject, signal } from "@angular/core";
import { FormField, form, maxLength, minLength, required } from "@angular/forms/signals";
import { LocalAiService } from "./local-ai.service";

interface Feedback {
  name: string;
  message: string;
}

@Component({
  selector: "app-feedback-form",
  imports: [FormField],
  changeDetection: ChangeDetectionStrategy.OnPush,
  templateUrl: "./feedback-form.html",
})
export class FeedbackForm {
  protected readonly ai = inject(LocalAiService);

  protected readonly model = signal<Feedback>({ name: "", message: "" });

  protected readonly feedbackForm = form(this.model, (path) => {
    required(path.name, { message: "Bitte gib deinen Namen an" });
    required(path.message, { message: "Bitte schreib uns ein paar Worte" });
    minLength(path.message, 20, { message: "Mindestens 20 Zeichen, bitte" });
    maxLength(path.message, 1000, { message: "Maximal 1000 Zeichen" });
  });

  protected readonly improving = signal(false);
  private abortController: AbortController | null = null;

  protected async improveMessage(): Promise<void> {
    const original = this.model().message;
    if (!original.trim()) {
      return;
    }

    this.abortController = new AbortController();
    this.improving.set(true);
    let improved = "";

    try {
      for await (const chunk of this.ai.improveText(original, this.abortController.signal)) {
        improved += chunk;
        this.model.update((value) => ({ ...value, message: improved }));
      }
    } catch (error) {
      // Abbruch durch den Nutzer: Originaltext wiederherstellen
      if (error instanceof DOMException && error.name === "AbortError") {
        this.model.update((value) => ({ ...value, message: original }));
      } else {
        throw error;
      }
    } finally {
      this.improving.set(false);
      this.abortController = null;
    }
  }

  protected cancel(): void {
    this.abortController?.abort();
  }
}
```

Und das passende Template mit moderner Control Flow Syntax:

```html
<!-- feedback-form.html -->
<form novalidate>
  <label>
    Name
    <input type="text" [formField]="feedbackForm.name" />
  </label>
  @if (feedbackForm.name().touched() && feedbackForm.name().invalid()) {
    <p class="error">{{ feedbackForm.name().errors()[0].message }}</p>
  }

  <label>
    Dein Feedback
    <textarea rows="6" [formField]="feedbackForm.message"></textarea>
  </label>
  @if (feedbackForm.message().touched() && feedbackForm.message().invalid()) {
    <p class="error">{{ feedbackForm.message().errors()[0].message }}</p>
  }

  @if (ai.isUsable()) {
    @if (improving()) {
      <button type="button" (click)="cancel()">Abbrechen</button>
    } @else {
      <button type="button" (click)="improveMessage()">✨ Text verbessern (lokal)</button>
    }
    @if (ai.status() === "downloading") {
      <p class="hint">KI-Modell wird geladen: {{ ai.downloadProgress() }} %</p>
    }
  }
</form>
```

Beachte, was hier passiert:

- Die Status-Klassen `field-error` & Co. aus Teil 1 landen **automatisch** an `input` und `textarea` – im Template steht davon nichts.
- Da die KI direkt ins `model`-Signal schreibt, laufen die Validatoren bei jedem Chunk mit. Wird der verbesserte Text zu lang, zeigt das Formular sofort den Fehler an.
- Ohne Chrome-Desktop sieht der Nutzer einfach ein ganz normales Formular. Kein Fehler, kein leerer Button.

## Teil 4: Weniger Halluzinationen mit der Gemini CLI

Mariano Alvarez' zweites Thema betrifft nicht die App, sondern deinen Entwicklungsalltag: KI-Coding-Tools wie die Gemini CLI erfinden gerne veraltete Angular-APIs – `*ngFor` statt `@for`, `@Input()` statt `input()`, NgModules statt Standalone Components. Zwei Maßnahmen helfen enorm:

### 1. Projektregeln in `GEMINI.md`

Die Gemini CLI liest eine `GEMINI.md` im Projekt-Root als Kontext ein. Dort legst du deine Konventionen fest:

```markdown
# Projektregeln

- Angular 22, Standalone Components, keine NgModules
- Signals für State: signal(), computed(), input(), output()
- Control Flow Syntax (@if, @for) statt *ngIf / *ngFor
- Formulare mit Signal Forms aus @angular/forms/signals
- Dependency Injection mit inject() statt Constructor Injection
- ChangeDetectionStrategy.OnPush in allen Components
```

### 2. Den Angular CLI MCP Server anbinden

Noch wirkungsvoller ist echter, aktueller Kontext. Die Angular CLI bringt einen eigenen MCP Server mit, der unter anderem Best Practices und die Dokumentation bereitstellt. In `.gemini/settings.json`:

```json
{
  "mcpServers": {
    "angular-cli": {
      "command": "npx",
      "args": ["-y", "@angular/cli", "mcp"]
    }
  }
}
```

Damit kann die Gemini CLI bei Unsicherheit in der echten Angular-Doku nachschlagen, statt aus dem Gedächtnis zu raten. Mehr zum Thema MCP und Agents findest du in unserem Artikel [AI Agents, Building Blocks und die Zukunft des AI Engineerings](/artikel/ai-agents-building-blocks-und-die-zukunft-des-ai-engineerings-aus-angular-perspektive/).

## Fazit

Signal Forms und lokale KI passen besser zusammen, als man zunächst denkt:

- **`provideSignalFormsConfig()`** bringt dir die Status-Klassen zurück – entweder kompatibel per `NG_STATUS_CLASSES` oder mit eigenen, semantischen Klassen.
- **Die Prompt API** macht Gemini Nano zu einem kostenlosen, datenschutzfreundlichen Helfer – solange du sie als Progressive Enhancement behandelst.
- **Signals verbinden beides**: Der KI-Output fließt direkt ins Form Model, Validierung und Styling reagieren automatisch.

Probier es aus: Nimm ein bestehendes Formular, aktiviere die Status-Klassen global und ergänze eine kleine, lokale KI-Funktion. Du wirst überrascht sein, wie wenig Code das ist.

Wenn du tiefer in Signal Forms einsteigen willst, lies auch unseren Artikel [Signal Forms Revolution: Community Stories und Best Practices](/artikel/signal-forms-revolution-community-stories-und-best-practices/).

## Nächste Schritte

Möchtest du Signal Forms, Signals und moderne Angular-Architektur im Team sicher beherrschen? In unseren Angular-Schulungen zeigen wir dir das von den Grundlagen bis zu fortgeschrittenen Patterns – inklusive KI-gestützter Entwicklung.

## Quellen & Weiterführende Links

- 📰 [Angular Blog: AI Training, Local Gemini, and Styling Signal Forms](https://blog.angular.dev/ai-training-local-gemini-and-styling-signal-forms-6dd270e87fac)
- 📚 [Angular Docs: Signal Forms Migration – Automatic status classes](https://angular.dev/guide/forms/signals/migration)
- 📚 [Angular API: SignalFormsConfig](https://angular.dev/api/forms/signals/SignalFormsConfig)
- 📚 [Chrome for Developers: The Prompt API](https://developer.chrome.com/docs/ai/prompt-api)
- 🔧 [Angular Docs: Angular CLI MCP Server](https://angular.dev/ai/mcp)
- 🎓 [Angular Schulungen bei angular.de](https://angular.de/schulungen/) – Vertiefe dein Wissen mit unseren professionellen Angular-Trainings.
