# Jeppe Vidstrup – Eksamensprojekt

## Projektbeskrivelse

Dette projekt er lavet som en del af vores eksamensprojekt
på 2. semester på multimediedesignuddannelsen.

Vi har udviklet et responsivt og dynamisk website for
smykkebrandet Jeppe Vidstrup med Astro, HTML, CSS,
JavaScript og Supabase.

Formålet med hjemmesiden er at formidle brandets visuelle
identitet og præsentere dets smykkekollektioner med fokus
på æstetik, brugervenlighed og funktionalitet.

Sitet består af flere sider, hvor brugeren kan:

- Udforske brandet og dets visuelle univers
- Se Ready-to-wear kollektionen
- Se information om de enkelte smykker
- Udforske Bespoke kollektionen
- Finde kontaktoplysninger

## Links

- GitHub repository: https://github.com/eksamensprojekt-2sem/jeppevidstrup
- Publiceret website: https://jeppevidstrupjewlery-2sem-eksamen.netlify.app/
- Figma: https://www.figma.com/design/GihWGw2u2Pf9wYBjpIeQs7/Eksamensprojekt--Team-3-?node-id=0-1&p=f&t=a4me7Je07mfJdadJ-0

## Installation og opstart

For at køre projektet lokalt skal Node.js være installeret.

1. Klon projektets GitHub repository.
2. Åbn projektet i Visual Studio Code.
3. Kør `npm install` i terminalen.
4. Kør `npm run dev`.
5. Åbn [local host](http://localhost:4321) i browseren.

## Projektstruktur

Projektet er opbygget i Astro, hvor vi har opdelt
koden i sider, komponenter, layouts og styles.
Billeder og videoer er placeret i public-mappen.

project/
├── public/
│ ├── img/
│ ├── video/
│ ├── favicon.ico
│ └── favicon.svg
├── src/
│ ├── assets/
│ │ ├── astro.svg
│ │ └── background.svg
│ ├── components/
│ │ ├── Footer.astro
│ │ ├── Header.astro
│ │ └── produktkort.astro
│ ├── fonts/
│ │ ├── Forum-Regular.woff2
│ │ └── WorkSans-VariableFont_wght.woff2
│ ├── layouts/
│ │ └── Layout.astro
│ ├── pages/
│ │ ├── readytowear/
│ │ ├── about.astro
│ │ ├── bespoke.astro
│ │ ├── index.astro
│ │ ├── info.astro
│ │ ├── policy.astro
│ │ ├── readytowear.astro
│ │ └── terms.astro
│ └── styles/
└── README.md

## Filbeskrivelser

### Sider

- index.astro – hjemmesidens forside.
- about.astro – information om brandet og designeren.
- bespoke.astro – præsentation af specialdesignede smykker.
- readytowear.astro – præsentation af Ready-to-wear kollektionen.
- info.astro – praktiske oplysninger.
- policy.astro – hjemmesidens privatlivspolitik.
- terms.astro – handelsbetingelser.

### Komponenter

- Header.astro – hjemmesidens header og navigation.
- Footer.astro – hjemmesidens footer.
- produktkort.astro – genanvendelig komponent til
  visning af produkter.

### Layout

- Layout.astro – hjemmesidens fælles layout, som
  bidrager til en ensartet struktur på tværs af siderne.

### Øvrige mapper

- public/img – indeholder hjemmesidens billeder.
- public/video – indeholder hjemmesidens videoer.
- fonts – indeholder skrifttyperne Forum og Work Sans
  i WOFF2-format.
- assets – indeholder SVG-filer.
- styles – indeholder hjemmesidens CSS-filer.

## Hvordan koden fungerer

### Astro

Vi har anvendt Astro til at strukturere hjemmesiden
og opdele koden i mindre, genanvendelige komponenter.

Astro gør det muligt at kombinere HTML, CSS og
JavaScript i .astro-filer.

Ved at anvende komponenter undgår vi at gentage
den samme kode på flere sider. Det gør projektet
mere overskueligt og lettere at vedligeholde.

### Layout

Vi anvender et fælles layout til at skabe en
ensartet struktur på tværs af hjemmesidens sider.

Layoutet kan blandt andet indeholde header,
navigation, footer.

### Komponenter

Vi har arbejdet med genanvendelige komponenter,
så ændringer kan foretages ét sted frem for
på hver enkelt side.

Vores komponenter:

- Header
- Footer
- Produktkort

### Supabase

Vi anvender Supabase som database til at opbevare
og hente produktdata.

Ved at hente produktdata dynamisk undgår vi at
hardcode alle produkter direkte i vores HTML.

Det gør det lettere at tilføje, fjerne og opdatere
produkter uden at skulle ændre hjemmesidens struktur.

Flow:

1. Data hentes fra Supabase.
2. Data behandles i Astro.
3. Produkterne gennemgås med import.
4. Produktinformationen indsættes i komponenterne.
5. Produkterne vises på hjemmesiden.

## CSS og responsivt design

Vi har anvendt CSS til at style hjemmesiden og
sikre et gennemgående visuelt udtryk.

Vi har blandt andet arbejdet med:

- CSS Grid
- Flexbox
- Media queries
- Hover-effekter
- CSS-variabler

På Bespoke-siden har vi anvendt CSS Grid til at
skabe et asymmetrisk billedgalleri.

Ved hjælp af grid-template-areas kan vi placere
billederne i forskellige størrelser og positioner.

Med media queries ændres billedopsætningen på
mobil, så hjemmesiden tilpasses forskellige
skærmstørrelser.

På forsiden har vi arbejdet med CSS Scroll Snap for at skabe en kontrolleret scroll-effekt.

Vi har blandt andet anvendt følgende CSS-egenskaber:

- scroll-snap-align: start;
- scroll-snap-stop: always;

Disse egenskaber har vi anvendt på vores cards for at skabe den ønskede scroll-effekt, hvor brugeren føres mellem de forskellige cards under scrolling.

## Navngivning

Vi har navngivet vores filer, variabler, funktioner
og CSS-klasser, så de er så selvforklarende som muligt.

Eksempler på CSS-klasser:

- gallery-grid
- layout-right
- layout-left
- info_box
- about_text

Eksempler på navngivning af variabler:

- name
- pris
- image
- imagehover

Vi forsøger at undgå unødvendige kommentarer
til kode, der allerede er selvforklarende.
Da vores klasser er selvforklarende, er det enkelt og nemt at finde rundt i koden.

## Data og databasestruktur

Produktdata opbevares i Supabase.

Et produkt indeholder følgende felter:

- id – produktets unikke identifikation
- name – produktets navn
- description – beskrivelse af produktet
- price – produktets pris
- image_url – produktets primære billede
- hover_image_url – sekundært produktbillede

Ved at strukturere produktdata i en database
kan vi genbruge den samme kode til flere produkter.

## Git og branches

Vi har anvendt Git og GitHub til at samarbejde i gruppen.

Ved at arbejde med branches kan vi udvikle
forskellige dele af hjemmesiden uden at ændre
direkte i hinandens kode.
Vi har dog arbejdet primært i main.

Det har vi kunnet gøre ved at fordele ansvaret for de forskellige sider og komponenter mellem os.

Vores workflow:

1. Pull de seneste ændringer fra GitHub.
2. Arbejd på egen side eller komponent.
3. Test ændringerne lokalt.
4. Commit ændringerne med en beskrivende commit-besked.
5. Sync ændringerne med GitHub.

Når vi arbejder i forskellige filer, mindsker vi risikoen for merge conflicts, selvom vi arbejder i samme branch.

I VS Code svarer Sync Changes til at hente og integrere ændringer fra GitHub og derefter pushe vores egne commits.

Under udviklingsprocessen har vi været opmærksomme på at holde hinanden opdateret og overholde vores opgavefordeling. På den måde har vi mindsket risikoen for merge conflicts, selvom vi primært har arbejdet i samme branch.

## Bæredygtighed

Vi har arbejdet med digital bæredygtighed gennem optimering af medier og genbrug af kode.

Ved at anvende Astro begrænser vi som udgangspunkt mængden af JavaScript, der sendes til browseren.

Tiltag:

- Anvendelse af WebP-billeder
- Optimering af billedstørrelser
- Anvendelse af skrifttyper i WOFF2-format
- Genanvendelige komponenter

Formålet med disse tiltag er at reducere unødvendig dataoverførsel, forbedre hjemmesidens performance og skabe en effektiv brugeroplevelse

## Udfordringer undervejs

Under udviklingen af hjemmesiden har vi oplevet forskellige tekniske og kommunikative udfordringer.

En af vores udfordringer var at kode vores cards på forsiden, da vi ikke tidligere havde arbejdet med denne type scroll-effekt. Derudover havde vi udfordringer med vores header, som skulle skifte farve fra sort til hvid, når brugeren scrollede gennem de forskellige cards. En anden udfordring var igen på forsiden hvor vi skulle fjerne footeren, og gøre showfooter(false). Ud over det har vi enkelte popop effekter og andre småting som vi har brugt i hjemmesiden.

ChatGPT hjalp os med at anvende Astro Props til at definere navigationens farve samt JavaScript til at registrere brugerens scroll og ændre farven mellem sort og hvid.

Til disse udfordringer har vi anvendt ChatGPT som et hjælpemiddel til fejlsøgning og sparring omkring koden.

Vi havde heller ikke tidligere arbejdet med hover-effekter på produktbilleder, hvor billederne hentes dynamisk fra en Supabase-database. Dette krævede lidt afprøvning og tilpasning af koden, men vi endte med en fungerende løsning.

En anden udfordring var den manglende kommunikation med virksomheden. Da vi ikke modtog svar på vores beskeder om at producere indhold af billeder og video, valgte vi at anvende generativ AI til at producere en video med udgangspunkt i vores eksisterende billedmateriale.

Overordnet har vores samarbejde gennem GitHub fungeret godt, selvom vi primært har arbejdet i samme branch. Dette skyldes, at vi har haft en struktureret opgavefordeling og løbende holdt hinanden opdateret om vores arbejde.

## Mulige forbedringer

Hvis vi skulle arbejde videre med projektet, ville vi fokusere på at videreudvikle hjemmesidens funktionalitet og optimere det visuelle indhold.

Mulige forbedringer:

- Implementering af en funktionel indkøbskurv, hvor brugeren kan tilføje og fjerne produkter.
- Optimering af billedkvaliteten, så smykkernes detaljer fremstår tydeligere, uden at det går unødigt ud over hjemmesidens performance.
- Produktion af originalt billed- og videomateriale i samarbejde med virksomheden.

Disse forbedringer vil kunne skabe en mere gennemført brugeroplevelse og gøre hjemmesiden mere anvendelig som en funktionel webshop.

## Gruppemedlemmer

- Anna
- Nicklas
- Yasmina
- Jonathan
