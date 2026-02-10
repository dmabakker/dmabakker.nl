# dmabakker.nl

Persoonlijke website van Daan Bakker — projectofficier bij MDT Missie, medeoprichter van In the Lead en trainer in ademhaling & persoonlijke ontwikkeling.

## Bestanden

```
index.html      Volledige website (HTML, CSS en JavaScript inline)
portrait.jpg    Portretfoto
README.md       Dit bestand
```

## Lokaal bekijken

Open `index.html` direct in je browser, of start een lokale server:

```bash
# Python 3
python -m http.server 8000

# Node.js (als http-server geinstalleerd is)
npx http-server -p 8000
```

Ga vervolgens naar `http://localhost:8000`.

## Deployen

Dit is een statische site (3 bestanden). Upload naar elke statische hosting:

### Cloudflare Pages
1. Ga naar [Cloudflare Pages](https://pages.cloudflare.com)
2. Maak een nieuw project aan via "Direct Upload"
3. Sleep de projectmap naar het uploadvenster
4. Koppel je domein (zie DNS hieronder)

### Netlify
1. Ga naar [Netlify Drop](https://app.netlify.com/drop)
2. Sleep de projectmap naar de pagina
3. Koppel je domein in de site-instellingen

### GitHub Pages
1. Push de bestanden naar een GitHub-repository
2. Ga naar Settings > Pages
3. Selecteer de branch en map, klik op Save

## DNS koppelen (dmabakker.nl)

Bij je domeinregistrar (bijv. TransIP, Versio, Cloudflare):

1. Voeg een **CNAME-record** toe dat `www` verwijst naar je hostingdomein (bijv. `your-site.pages.dev`)
2. Voeg een **A-record** toe voor het root-domein (`@`) dat verwijst naar het IP van je hosting — of gebruik een CNAME-flattening als je registrar dat ondersteunt
3. Schakel HTTPS in (de meeste hosts bieden gratis SSL via Let's Encrypt)

Raadpleeg de documentatie van je hostingprovider voor de exacte waarden.
