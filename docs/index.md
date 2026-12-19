# **Benvenuti nella Wiki ufficiale di <span class="natale-wordmark">MandraKodi<span class="natale-cappello" aria-hidden="true"><span class="natale-pompon"></span></span></span>**

<!-- Natale: esclusivamente nella Home. -->
<div class="natale-controllo">
  <input type="checkbox" id="natale-neve" class="natale-interruttore">
  <label for="natale-neve">Attiva neve</label>
  <span class="natale-neve" aria-hidden="true">
    <span class="natale-fiocco"><i></i></span>
    <span class="natale-fiocco"><i></i></span>
    <span class="natale-fiocco"><i></i></span>
    <span class="natale-fiocco"><i></i></span>
    <span class="natale-fiocco"><i></i></span>
    <span class="natale-fiocco"><i></i></span>
  </span>
</div>

![icon](images/icon.gif)



<style>
/* Natale: cappello statico e neve facoltativa nella sola Home. */
.natale-wordmark { display: inline-block; white-space: nowrap; }
.natale-cappello {
  position: relative; display: inline-block; width: 43px; height: 36px;
  margin-left: 4px; vertical-align: middle; transform: rotate(12deg);
  pointer-events: none;
}
.natale-cappello::before {
  content: ""; position: absolute; left: 7px; top: 0; width: 0; height: 0;
  border-left: 16px solid transparent; border-right: 14px solid transparent;
  border-bottom: 28px solid #c71d35; transform: rotate(-17deg);
  transform-origin: 50% 100%;
}
.natale-cappello::after {
  content: ""; position: absolute; left: 2px; top: 24px; width: 40px;
  height: 10px; box-sizing: border-box; border: 1px solid #aeb8c2;
  border-radius: 6px; background: #fff;
}
.natale-pompon {
  position: absolute; left: 10px; top: -1px; width: 12px; height: 12px;
  box-sizing: border-box; border: 1px solid #aeb8c2; border-radius: 50%;
  background: #fff; z-index: 1;
}
.natale-controllo { margin: 0 0 16px; }
.natale-interruttore { margin: 0 5px 0 0; vertical-align: middle; accent-color: #3f51b5; }
.natale-controllo label { cursor: pointer; font-size: .8rem; font-weight: 600; vertical-align: middle; }
.natale-neve {
  position: relative; display: none; width: 235px; max-width: 100%; height: 30px;
  margin: 6px 0 0; overflow: hidden; border-radius: 6px;
  background: #3f51b5; pointer-events: none;
}
.natale-interruttore:checked ~ .natale-neve { display: block; }
.natale-fiocco { position: absolute; width: 12px; height: 12px; opacity: .94; }
.natale-fiocco::before, .natale-fiocco::after, .natale-fiocco i {
  content: ""; position: absolute; left: 5px; top: 0; width: 2px; height: 12px;
  background: #fff; border-radius: 1px; transform-origin: 50% 50%;
}
.natale-fiocco::after { transform: rotate(60deg); }
.natale-fiocco i { transform: rotate(-60deg); }
.natale-fiocco:nth-child(1) { left: 5%; top: 9px; transform: scale(.75); }
.natale-fiocco:nth-child(2) { left: 23%; top: 1px; transform: scale(.95); }
.natale-fiocco:nth-child(3) { left: 39%; top: 14px; transform: scale(.60); }
.natale-fiocco:nth-child(4) { left: 56%; top: 5px; transform: scale(1.05); }
.natale-fiocco:nth-child(5) { left: 73%; top: 13px; transform: scale(.75); }
.natale-fiocco:nth-child(6) { left: 91%; top: 2px; transform: scale(.85); }
@media (prefers-reduced-motion: no-preference) {
  .natale-interruttore:checked ~ .natale-neve .natale-fiocco {
    animation: natale-neve-leggera 5s linear 3;
  }
  .natale-interruttore:checked ~ .natale-neve .natale-fiocco:nth-child(2n) { animation-delay: .7s; }
  .natale-interruttore:checked ~ .natale-neve .natale-fiocco:nth-child(3n) { animation-delay: 1.2s; }
  @keyframes natale-neve-leggera {
    0% { transform: translateY(-13px); opacity: 0; }
    22%, 84% { opacity: .94; }
    100% { transform: translateY(25px); opacity: 0; }
  }
}
@media (prefers-reduced-motion: reduce) { .natale-fiocco { animation: none !important; } }
/* Fine decorazione natalizia. */

.cal-bar {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  margin: 15px 0;
  background: linear-gradient(180deg, rgba(150,150,150,0.10), rgba(150,150,150,0.04));
  border: 1px solid rgba(150, 150, 150, 0.25);
  border-radius: 10px;
  padding: 12px 16px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.cal-bar-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  flex-wrap: wrap;
  font-size: 14px;
}

.cal-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 6px 13px;
  border-radius: 20px;
  font-weight: 700;
  font-size: 13.5px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(150, 150, 150, 0.3);
  color: inherit;
  white-space: nowrap;
}

.cal-badge .dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: currentColor;
  display: inline-block;
}

.cal-badge-live { color: #ff6659; border-color: rgba(224, 0, 0, 0.35); }
.cal-badge-attesa { color: #ffb74d; border-color: rgba(255, 160, 0, 0.35); }
.cal-badge strong { color: inherit; }

.cal-bar-row {
  display: flex;
  gap: 8px;
}

.cal-select {
  flex: 1;
  min-width: 0;
  background: rgba(150, 150, 150, 0.08);
  border: 1px solid rgba(150, 150, 150, 0.3);
  color: inherit;
  border-radius: 8px;
  padding: 9px 10px;
  font-size: 14px;
  font-weight: 600;
}

.cal-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 8px 16px;
  border-radius: 20px;
  font-size: 14px;
  font-weight: 700;
  text-decoration: none;
  background: #1976d2;
  color: #ffffff !important;
  white-space: nowrap;
}

.cal-btn:hover { background: #1565c0; }

.cal-loading { font-size: 13px; opacity: 0.6; }
</style>

<div id="cal-bar" class="cal-bar">
  <span class="cal-loading">⏳ Caricamento eventi...</span>
</div>

<script>
(function () {
  // Un solo file con tutti gli sport, gia' diviso in cartelle (Oggi, Motori, Calcio, ...)
  const CALENDARIO_URL = "https://raw.githubusercontent.com/campipaolo/Livesoccer/refs/heads/master/output/calendario_sport.json";
  const PAGINA = "calendario/sport/";
  const DURATA = { prove: 75, qualifiche: 75, sprint_quali: 60, sprint: 60, gara: 150, evento: 150 };
  const ICONE = { "Oggi": "📅", "Motori": "🏎️", "Calcio": "⚽", "Tennis": "🎾", "Basket": "🏀", "Volley": "🏐", "Altri sport": "🏅" };
  const slug = s => s.toLowerCase().normalize("NFD").replace(/[\u0300-\u036f]/g, "").replace(/[^a-z0-9]+/g, "-").replace(/^-|-$/g, "");

  function badge(cls, label, count) {
    return `<span class="cal-badge ${cls}"><span class="dot"></span>${label} <strong>${count}</strong></span>`;
  }

  async function aggiornaBarra() {
    const bar = document.getElementById("cal-bar");
    try {
      const res = await fetch(CALENDARIO_URL, { cache: "no-store" });
      if (!res.ok) throw new Error("HTTP " + res.status);
      const json = await res.json();
      const adesso = new Date();
      let live = 0;
      // eventi non ancora finiti, calcolati adesso: il totale scende da solo durante il giorno
      const attivi = cart => (cart.eventi || (cart.sottocartelle || []).flatMap(sub => sub.eventi)).filter(ev => {
        const fine = new Date(new Date(ev.inizio).getTime() + (DURATA[ev.sessione] || 135) * 60000);
        return adesso <= fine;
      }).length;
      const totaleAttivi = (json.cartelle || []).filter(c => c.nome !== "Oggi").reduce((n, c) => n + attivi(c), 0);
      for (const cart of json.cartelle || []) {
        if (cart.nome === "Oggi") continue;
        for (const sub of cart.sottocartelle || []) for (const ev of sub.eventi) {
          const inizio = new Date(ev.inizio);
          const fine = new Date(inizio.getTime() + (DURATA[ev.sessione] || 135) * 60000);
          if (adesso >= inizio && adesso <= fine) live++;
        }
      }
      const opzioni = (json.cartelle || []).map(c =>
        `<option value="${PAGINA}#${slug(c.nome)}">${ICONE[c.nome] || ""} ${c.nome} (${attivi(c)})</option>`).join("");

      bar.innerHTML = `
        <div class="cal-bar-top">
          <span>🏆 <strong>${totaleAttivi}</strong> eventi nel calendario</span>
          ${badge("cal-badge-live", "Live", live)}
        </div>
        <div class="cal-bar-row">
          <select class="cal-select" onchange="if(this.value) window.location.href=this.value;">
            <option value="">Scegli una categoria…</option>
            <option value="${PAGINA}#live">🔴 Live (${live})</option>
            ${opzioni}
          </select>
          <a href="${PAGINA}" class="cal-btn">Apri calendario ›</a>
        </div>
      `;
    } catch (e) {
      bar.innerHTML = `<a href="${PAGINA}" class="cal-btn">🏆 Apri il calendario</a>`;
      console.error("Errore calendario", e);
    }
  }

  aggiornaBarra();
  setInterval(aggiornaBarra, 60000);
})();
</script>

------

!!! tip "MandraKodi"
    MandraKodi è un addon che sfrutta dei BOT automatizzati per recuperare, in rete, link di flussi streaming da visualizzare con il player di Kodi e/o con un player esterno. <br>I BOT, per il recupero dei dati, utilizzano la tecnica del Web Scraping (estrazione di dati da un sito webper mezzo di programmi software che simulano la navigazione umana)

!!! danger "Qualità e stabilità"
    La qualità è la stabilità di questi link dipendono esclusivamente dal server che li trasmette.  <br>Molti server (soprattutto quelli che trasmettono eventi live sul web), quando le richieste aumentano, *abbassano la qualità* per *guadagnare sulla stabilità*. <br>Altri, invece, **raggiunta una soglia di banda**, cominciano a dare **problemi di blocchi continui** (il server non riesce a trasmettere la quantità necessaria di “informazioni” per permettere una visione fluida)

------

<div class="segnalazioni-widget">
  <a href="segnalazioni/ticket_issue/" class="cal-btn">Segnalazioni ›</a>
</div>

<style>
/* Stesso riquadro delle barre del calendario qui sopra, con il solo pulsante alla pagina Segnalazioni. */
.segnalazioni-widget {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  background: linear-gradient(180deg, rgba(150,150,150,0.10), rgba(150,150,150,0.04));
  border: 1px solid rgba(150, 150, 150, 0.25);
  border-radius: 10px;
  padding: 12px 16px;
  margin: 15px 0;
}
</style>

------

[:material-cog-box: Installazione ](installazione/install.md){.md-button .md-button--primary} [:material-book-open-page-variant: Guide ](guide/tutorials.md){.md-button .md-button--primary} [:material-comment-question: FAQ ](faq/faq.md){.md-button .md-button--primary} [:material-face-agent: Assistenza](ask_help.md){ .md-button .md-button--primary } 
