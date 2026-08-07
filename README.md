# Det Digitale Skovtjek – MR Skovservice A/S

Interaktiv, selvstændig widget (én fil: `index.html`) bygget i vanilla
JavaScript + Tailwind CSS. Tilpasset mrskovservice.dk's stil: Playfair Display
serif-overskrifter, Poppins brødtekst, varme brune toner og bløde lime-grønne
knapper.

`index.html` er en **ren HTML-fragment** – uden `<!DOCTYPE>`, `<html>`,
`<head>` eller site-header/-footer. Den er lavet til at blive limet direkte
ind i en **"HTML-blok" i et CMS** (fx Dana web), som allerede har sit eget
site-header og -footer.

---

## 1) Se den live med det samme (GitHub Pages)

Du kan se widget'en live på under et minut – uden at røre din egen
hjemmeside:

1. Gå til repoet på GitHub → **Settings** → **Pages**.
2. Under **Build and deployment → Source** vælg **Deploy from a branch**.
3. Vælg branch **`gh-pages`** og mappe **`/ (root)`**, og tryk **Save**.
4. Vent ca. 1 minut. GitHub viser så en grøn boks med adressen – typisk:

   ```
   https://mrskovservice.github.io/beregner/
   ```

Fordi `index.html` er et fragment uden `<!DOCTYPE>`, kan browseren vise den i
"quirks mode" på denne preview-side – det påvirker normalt ikke Tailwind-
udseendet, men brug det som en hurtig funktionstest, ikke som facit for
hvordan siden ser ud, når den er limet ind i selve CMS'et.

---

## 2) Sæt den ind på mrskovservice.dk (Dana web)

1. Rediger den side i Dana web, hvor Skovtjekket skal være.
2. Indsæt en **HTML-blok** (rå HTML / Custom HTML).
3. Kopiér **hele indholdet** af `index.html` og indsæt det i blokken.

Widget'en tager selv sin styling med sig (Tailwind CDN + Google Fonts +
inline `<style>`), så den kræver ikke andet opsætning på siden. Da fragmentet
**ikke** har sit eget header/footer, vil den automatisk arve sidens
eksisterende design omkring den – ingen dobbelt navigation eller footer.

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
- `index.html` – hele widget'en som HTML-fragment, klar til CMS-indsættelse.
- `README.md` – denne vejledning.
