# darkmode_grf

Tamna tema za sajt Građevinskog fakulteta Univerziteta u Beogradu ([web1.grf.bg.ac.rs](https://web1.grf.bg.ac.rs)).

Neslužbeni projekat, nije povezan sa fakultetom. Ekstenzija ne prikuplja nikakve podatke i ne traži posebne dozvole: samo ubacuje CSS na jedan sajt.

## Instalacija

### Opcija 1: Stylus (najlakše)

1. Instaliraj [Stylus](https://add0n.com/stylus.html) za svoj pregledač (Chrome, Edge, Firefox).
2. Otvori [grf-dark.user.css](https://raw.githubusercontent.com/saramiby-maker/darkmode_grf/main/grf-dark.user.css) i klikni na **Install** u prozoru koji Stylus otvori.

Ažuriranja stižu automatski kad se fajl promeni.

### Opcija 2: Ekstenzija (Chrome, Edge, Brave)

1. Skini ZIP (zeleno dugme **Code**, pa **Download ZIP**) i raspakuj ga.
2. Otvori `chrome://extensions` (u Edge-u `edge://extensions`).
3. Uključi **Developer mode**.
4. Klikni **Load unpacked** i izaberi raspakovani folder.

Chrome će povremeno upozoriti da je ekstenzija iz developer moda. To je očekivano za ekstenzije koje nisu iz Chrome Web Store-a.

### Firefox

Za Firefox je praktičnije koristiti Stylus (opcija 1). Učitavanje preko `about:debugging` važi samo do restarta pregledača.

## Kako radi

Stranica se invertuje (`filter: invert(1)`), a `hue-rotate(180deg)` vraća nijanse približno nazad, pa plava ostaje plava. Slike, video i elementi sa pozadinom-slikom invertuju se drugi put, pa izgledaju normalno. Ovo je grubo, ali radi bez poznavanja strukture sajta i ne puca kad fakultet promeni dizajn.

## Poznati problemi

- Neke boje (grafikoni, tabele sa bojama) mogu izgledati drugačije nego na originalu.
- Studentski servisi na drugim poddomenima (npr. `in.web1.grf.bg.ac.rs`) nisu obuhvaćeni. Dodaj ih u `matches` u `manifest.json` ili u `@-moz-document` u `.user.css` fajlu ako želiš.

## Doprinos

Naišao si na deo sajta koji loše izgleda? Otvori Issue sa linkom i screenshotom ili pošalji Pull Request sa popravkom u `dark.css`.

## Licenca

MIT, vidi [LICENSE](LICENSE).
