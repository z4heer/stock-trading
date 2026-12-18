Screenshot mein **2 clear cheezein** dikh rahi hain:

1. **Top bar mein `Cockpit` | `EOD Journal` buttons missing hain** — iska matlab `app.component.html` mein humara patch apply nahi hua tha (ya server restart hone se pehle purana `dist/` served tha).
2. **`OpenAlgo: UP (RO)`**, **`India VIX: 13.39`**, **`Buyer: SELECTIVE (65/100)`**, aur red freshness dots (`15:39 IST` — market closed / stale quotes) bilkul sahi kaam kar rahe hain.

### Fix: `Cockpit | EOD Journal` Toggle Add Karo

Abhi tum `web_app/frontend` ya repo root mein ho, `web_app/frontend/src/app/app.component.html` mein yeh 2 chhote edits kar do:

#### Edit 1: Topbar mein buttons (around line 39, `OpenAlgo: UP (RO)` badge se just pehle)

```html
      <button
        type="button"
        class="badge"
        [ngClass]="activeTab() === 'cockpit' ? 'badge-green' : ''"
        (click)="activeTab.set('cockpit')"
        style="cursor: pointer;"
      >
        Cockpit
      </button>
      <button
        type="button"
        class="badge"
        [ngClass]="activeTab() === 'journal' ? 'badge-green' : ''"
        (click)="activeTab.set('journal')"
        style="cursor: pointer;"
      >
        EOD Journal
      </button>

```

#### Edit 2: `</header>` ke neeche main body ko wrap karo

```html
  </header>

  @if (activeTab() === 'cockpit') {
    <!-- ...existing 3-column cockpit markup unchanged... -->
  } @else {
    <app-eod-journal />
  }
</div>

```

*(Quick check: `app.component.ts` mein `EodJournalComponent` imported ho aur `activeTab = signal<'cockpit' | 'journal'>('cockpit');` defined ho.)*

### Rebuild & Restart UI

```bash
cd ~/trading-projects/option-trailing-algo/web_app/frontend
npm run build
cd ~/trading-projects/option-trailing-algo
./start_copilot_ui.sh stop && ./start_copilot_ui.sh start

```

Phir browser hard-refresh (`Ctrl + Shift + R`) karna — topbar mein **`Cockpit`** aur **`EOD Journal`** buttons aa jayenge.
