# Albi’s Posters – plakatbestilling med betaling

Webshop til Albi’s plakater fra Hornbæk: *Sol over Hornbæk*, *Bikini* og *Rosé & rejer* (50×70 cm og 100×140 cm) samt gavekort.
Live: https://albisposters.netlify.app

## Mapper

| Mappe | Indhold |
|---|---|
| `side/` | Den aktuelle side (stort logo over overskriften). Det er den, der uploades til Netlify. |
| `udkast-boelger/` | Alternativ udgave med logoets bølger under overskriften i stedet for det store logo. |
| `flyer/` | A5-flyer med QR-kode, to pr. A4 (`Albis-plakater-A5-x2.pdf`, lavet fra `flyer.html`). |
| `gavekort/` | Billede til gavekortsektionen. Selve gavekort-værktøjet ligger kun lokalt (se `.gitignore`). |
| `arkiv/foerste-version/` | Første udgave af siden (kun MobilePay). |

## Sådan virker siden

- Én statisk `index.html` med billederne indlejret; indstillinger øverst i filen (`SHOP` og `PLAKATER`).
- **Kurv + MobilePay:** kunden udfylder formularen, butikken får ordremail via FormSubmit og kunden betaler til MobilePay 56113 med teksten "Ordre NNNNNN".
- **Køb nu (Apple Pay / Google Pay / kort):** Stripe Payment Links. Efter betaling sender Stripe kunden tilbage til siden med `?betalt=<session>&vare=<vare>`, og siden sender en ordremail med link til betalingen i Stripe.
- **Gavekort:** 200, 300, 500 og 1.000 kr. via Stripe Payment Links med felterne "til" og "hilsen".

## Udgivelse

Pak indholdet af `side/` som zip og træk det ind under **Deploys** i Netlify-projektet *albisposters*.
