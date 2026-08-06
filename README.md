# Det Digitale Skovtjek – MR Skovservice A/S

Interaktiv, selvstændig widget (én fil: `index.html`) bygget i vanilla
JavaScript + Tailwind CSS. Tilpasset mrskovservice.dk's stil: Playfair Display
serif-overskrifter, Poppins brødtekst, varme brune toner og bløde lime-grønne
knapper.

---

## 1) Se den live med det samme (GitHub Pages)

Du kan få en gratis live-adresse på under et minut – uden at røre din egen
hjemmeside:

1. Gå til repoet på GitHub → **Settings** → **Pages**.
2. Under **Build and deployment → Source** vælg **Deploy from a branch**.
3. Vælg branch **`claude/skovtjek-forestry-widget-5ygg0n`** og mappe **`/ (root)`**, og tryk **Save**.
4. Vent ca. 1 minut. GitHub viser så en grøn boks med adressen – typisk:

   ```
   https://jimhoeeg.github.io/MRskovservice/
   ```

Åbn den adresse, og du ser hele Skovtjekket live. (Når du senere fletter til
`main`, kan du sætte Pages til at bygge fra `main` i stedet.)

---

## 2) Sæt den ind på mrskovservice.dk

Når widget'en ligger på en adresse (fx GitHub Pages-adressen ovenfor, eller
hvis I selv lægger `index.html` op på jeres webhotel), indlejres den med en
iframe. Den sender automatisk sin højde til siden, så der ikke kommer
scrollbars.

### WordPress
1. Rediger den side, hvor Skovtjekket skal være.
2. Indsæt en **"Brugerdefineret HTML"**-blok (Custom HTML).
3. Indsæt koden herunder (ret `src` til din egen adresse):

### Umbraco
Indsæt samme kode i en **Rich Text / HTML**-egenskab, eller i en
"Raw HTML"-grid-celle.

```html
<!-- MR Skovservice – Det Digitale Skovtjek -->
<iframe
  id="skovtjek-iframe"
  src="https://jimhoeeg.github.io/MRskovservice/"
  title="Det Digitale Skovtjek"
  style="width:100%;border:0;display:block;min-height:720px;overflow:hidden;"
  scrolling="no"
  loading="lazy"></iframe>

<script>
  // Lader iframen vokse/krympe i takt med widget'ens indhold (ingen scrollbar)
  window.addEventListener('message', function (e) {
    if (e.data && typeof e.data.skovtjekHeight === 'number') {
      var f = document.getElementById('skovtjek-iframe');
      if (f) f.style.height = e.data.skovtjekHeight + 'px';
    }
  });
</script>
```

> Vil du hellere indsætte widget'en **direkte** (uden iframe), kan du i stedet
> kopiere hele indholdet af `index.html` ind i en HTML-blok. Iframe-metoden
> anbefales dog, da den holder widget'ens styling 100 % adskilt fra temaets CSS.

### Vigtigt: header & footer
`index.html` er nu en **komplet, selvstændig side** med eget site-header
(navigationsmenu) og footer, der matcher mrskovservice.dk. Det er ideelt, hvis
widget'en bruges som en **selvstændig landingsside** (fx via iframe i fuld
bredde).

- Menupunkterne i headeren peger på `https://mrskovservice.dk/...` med
  **gættede slugs** – ret `href`'erne i toppen af `index.html`, så de matcher de
  rigtige sider.
- Hvis du indlejrer widget'en på en side, der **allerede** har jeres eget
  header/footer, vil de blive vist to gange. Sig til, så kan header/footer-
  blokkene nemt skjules, så kun selve quiz-modulet vises.

---

## 3) Kobl formularerne på jeres e-mail/CRM

Lead-data opsamles i `submitLeadA()` og `submitLeadB()` i bunden af
`index.html`. Begge steder er der en kommentarblok markeret
`>>> INTEGRATIONSPUNKT <<<` med klar-til-brug eksempler på at sende data til:

- en **webhook** (Zapier / Make / eget endpoint) via `fetch(...)`
- **Mailchimp** (Marketing API / embedded form)
- **HubSpot** (Forms API)

Lige nu logges leadet kun til browserkonsollen, så formularerne kan testes uden
backend.

---

## Filer
- `index.html` – hele widget'en (kan stå alene).
- `README.md` – denne vejledning.
