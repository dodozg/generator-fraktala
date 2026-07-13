# Generator Fraktala

Interaktivni generator fraktala u **jednoj HTML datoteci** — bez buildanja, bez ovisnosti.
Otvoriš `.html` u pregledniku i radi. Renderira na GPU-u (WebGL) uz CPU Web Worker
fallback, s **matematički točnim deep-zoomom** (perturbacijska teorija) do dubina nedostižnih
običnom `double` aritmetikom.

## Značajke

- **12 tipova fraktala:** Mandelbrot, Gorući brod (Burning Ship), Tricorn, Keltski (Celtic),
  Multibrot, Bivol (Buffalo), Phoenix, Pahulja (Snowflake), Cvijet (Flower), Henon,
  Barnsley, Mačje oko (Cat's Eye).
- **Deep zoom bez gubitka preciznosti:** koordinate u fiksnoj točki (256-bitno), referentna
  orbita u `BigInt`, perturbacija po pikselu u `double`. Za Mandelbrot dodatno BLA
  (Bivariate Linear Approximation) za preskakanje iteracija.
- **Dual GPU render** + rad na više jezgri (Web Worker pool, work-stealing).
- **Sučelje na 6 jezika:** HR, EN, DE, FR, ES, IT.
- Glatko bojanje (smooth coloring), spremanje pogleda i postavki, izvoz slike.

## Pokretanje

Otvori zadnju verziju (`Generator Fraktala 7.3.html`) u modernom pregledniku
(Chrome/Edge/Firefox). Za WebGL render preporučen je hardverski ubrzan preglednik.

## Verzioniranje

Svaka veća promjena je zasebna datoteka (`Generator Fraktala X.Y.html`) — najnovija je
**7.3**. Starije verzije su zadržane kao samostalni snapshotovi.

## Tehnički detalji perturbacije

Perturbacija je izvedena tako da po-pikselna `double` matematika daje **bit-egzaktan**
rezultat kao referentni proračun u 256-bitnom `BigInt`-u:

- **Abs-fraktali** (Burning Ship, Celtic, Buffalo) koriste `dA = |Z+δ| − |Z|` bez
  katastrofalnog poništavanja; Celtic/Buffalo dodatno čuvaju egzaktan `X²−Y²` iz `BigInt`-a.
- **Holomorfne power-mape** (Multibrot, Snowflake z⁶, Flower z⁵) koriste egzaktan binomni razvoj.

## Licenca

Vidi `LICENSE` (ako postoji) ili se dogovori s autorom.
