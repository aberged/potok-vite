# potok-vite

Šablon za pravljenje **potok aplikacija** uz Vite, TypeScript i Tailwind.

Potok aplikacija je HTML koji se otprema kao opis grupe sa uključenom opcijom „Opis je aplikacija (API)“. potok je pokreće u sandboxed iframe-u i daje joj API za čitanje i upis podataka grupe.

Opis može biti podrazumevani ili jedan od alternativnih opisa grupe, pa grupa može imati više aplikacija, svaku sa svojim podacima.

Za učenje postoji [Priručnik za potok aplikacije](https://potok-prirucnik.pages.dev/): build, pravila koja build ne hvata, ceo API po oblastima i dev mock, sa proverom znanja i oznakama koje vode na linije ovog koda.

## Brzi start

```sh
npm install
npm run dev      # lokalno, uz dev mock potok API-ja
npm run build    # tsc + vite build → dist/potok-build.html
```

Objavljivanje:

1. Pokreni `npm run build`.
2. U potok-u otvori grupu, pa **Uredi grupu**, i na kartici **Opis** uključi **Opis je aplikacija (API)**.
3. Klikni **Otpremi ZIP**, izaberi `dist/potok-build.html` (ili ZIP u kome je samo on) i klikni **Sačuvaj izmene**.

Za alternativni opis: u **Uredi grupu**, pod **Alternativni opisi**, klikni **Novi opis**. Upiši ime, uključi **Opis je aplikacija (API)**, otpremi `dist/potok-build.html` dugmetom **Otpremi ZIP** i klikni **Sačuvaj opis**.

Fajl ostaje u pregledaču: potok ga raspakuje i u opis upisuje samo HTML. **Preuzmi ZIP** vraća ono što je trenutno u opisu, kao `index.html` u ZIP-u. Forma za izmenu ne pokreće aplikaciju, pa se ona vidi tek na stranici grupe.

## Kako radi

`npm run build` pravi običan Vite build. Posle toga `potokBuildPlugin` iz [vite.config.ts](vite.config.ts) spaja sve u jedan fajl, `dist/potok-build.html`:

```html
<style>/* sav CSS */</style>
<!-- sadržaj <body> iz index.html -->
<script type="module">
  // čeka da se pojavi #group-panel-description.potok, pa:
  const potok = host.potok;
  potok.eventListenerOptions = {signal: potok.abortController.signal};
  // ... tvoj bundle ...
</script>
```

potok taj HTML stavlja u iframe:

```html
<head>
  <meta name="potok-app" content="">  <!-- "" za podrazumevani opis, inače id alternativnog opisa -->
  <!-- CSS stranice i potok_app_sdk.js -->
</head>
<body><div id="group-panel-description"><!-- sadržaj potok-build.html --></div></body>
```

- Iframe nema `allow-same-origin`, pa ne vidi stranicu, kolačiće ni sesiju. Sa potok-om razgovara samo preko API-ja.
- Iframe ima `allowfullscreen` i `allow-pointer-lock`, pa igra može da zauzme ceo ekran (`element.requestFullscreen()`) i da zaključa pokazivač miša (`requestPointerLock()`). U Potokovoj aplikaciji za telefon ceo ekran nije dostupan: zahtev se odbije ili se ceo ekran odmah zatvori, pa igra mora da radi i bez njega. Tamo korisnik sklanja trake jezičkom ispod zaglavlja grupe.
- Iframe učitava CSS stranice (Tailwind i daisyUI) i prati njenu temu (`data-theme`).
- `localStorage` radi, a stranica ga čuva posebno za svaku aplikaciju i svakog gledaoca (najviše 256 KB). Odjava ga briše, pa ono što treba da ostane čuvaj kao vrednost ili u ličnoj memoriji. Kopija pripada mestu, ne aplikaciji: kad „Postavi kao podrazumevani“ zameni dve aplikacije, svaka nađe kopiju one druge. `sessionStorage` živi samo u memoriji.
- Aplikacija se ponovo učitava posle prekida i obnove veze. Isto se dešava kad se promeni opis grupe ili pristup korisnika (članstvo, uloge).

## Struktura

| Fajl | Šta je |
|---|---|
| [index.html](index.html) | HTML aplikacije; u build ulazi sadržaj `<body>` |
| [src/main.ts](src/main.ts) | kod aplikacije (trenutno demo) |
| [src/style.css](src/style.css) | ulaz za Tailwind; ne čita dev mock |
| [src/potok.ts](src/potok.ts) | tipovi potok API-ja (`potok` i `window.potok`) |
| [src/potok-dev.ts](src/potok-dev.ts) | dev mock API-ja; ne ulazi u build |
| [vite.config.ts](vite.config.ts) | Tailwind, `potokBuildPlugin` i licence u build-u |
| [AGENTS.md](AGENTS.md), [CLAUDE.md](CLAUDE.md) | uputstvo za AI agente; `CLAUDE.md` samo uvozi `AGENTS.md` |

## Demo

U [src/main.ts](src/main.ts) svaki klik je jedna data vrednost `{x, y, picture}`. Avatar svakog člana stoji tamo gde je poslednji put kliknuo.

- Pri učitavanju aplikacija čita sve vrednosti (`getGroupDataValues`).
- Na klik upisuje novu vrednost (`insertGroupValue`).
- Preko `setNewValueCallback` uživo pomera avatare svih članova, i sopstveni.

Za svoju aplikaciju zameni sadržaj `<body>` u `index.html` i kod u `src/main.ts`. Fajlovi `potok.ts`, `potok-dev.ts` i `vite.config.ts` ostaju isti.

## Više aplikacija u grupi

Grupa ima po jednu aplikaciju za svaki opis sa uključenom opcijom „Opis je aplikacija (API)“: podrazumevani opis i svaki takav alternativni opis.

- Svaka aplikacija ima svoje vrednosti. `getGroupDataValues`, `listValues`, `onNewValue` i `setNewValueCallback` vide samo vrednosti svoje aplikacije.
- Uz `scope: "group"`, `listValues` i `onNewValue` daju i vrednosti ostalih aplikacija grupe koje korisnik sme da otvori. Svaka vrednost nosi `description_id` svoje aplikacije (`null` za podrazumevani opis).
- Alternativni opis ograničen na uloge vide samo članovi sa tim ulogama i oni koji smeju da menjaju grupu. Ostali ne vide ni tu aplikaciju ni njene vrednosti.
- „Postavi kao podrazumevani“ menja mesta dvema aplikacijama: njihov sadržaj, imena i vrednosti.
- Pozivi rade nad opisom koji je na ekranu. Poziv iz aplikacije koju je korisnik upravo napustio server odbija sa `stale_app`.

## API

U kodu aplikacije `potok` je legacy API sa `#group-panel-description`, a `window.potok` je noviji SDK. Oba rade nad istim podacima, a tipovi su u [src/potok.ts](src/potok.ts). Detaljna referenca je u README-u projekta potok-ide, u sekciji „App API“.

### `potok` (legacy)

| Metoda | Vraća |
|---|---|
| `insertGroupValue(json, {contentFormat?})` | `{ok: true, value}`; `json` je JSON objekat kao string |
| `getGroupDataValues(options?)` | bez `limit`: `{ok: true, values}` (sve vrednosti, do 5000); sa `limit`: jednu stranu i `has_more` |
| `setNewValueCallback(fn)` | ništa; `fn` dobija `CustomEvent` sa novom vrednošću u `detail`, a novi callback zamenjuje stari |
| `getCurrentProfile()` | profil ili `null` |
| `getGroupDescription()` | `{description, descriptionFormat}` |
| `updateGroupDescription(html, {descriptionFormat?})` | `{ok: true, group}` |
| `el`, `abortController`, `eventListenerOptions` | `#group-panel-description` i `{signal}` za `addEventListener` |

### `window.potok`

| Metoda | Vraća |
|---|---|
| `insertValue(data, {contentFormat?})` | `{ok: true, value}`; `data` je objekat ili JSON string, najviše 64 KB kao JSON (`too_large`) |
| `listValues(options?)` | `{ok: true, values, has_more, total}`, najviše 200 vrednosti po pozivu (podrazumevano 50) |
| `aggregateValues(options?)` | `{ok: true, total, fields, buckets, other}`: zbir, prosek, najmanji i najveći broj, izračunati u bazi, nad istim vrednostima koje bi `listValues` listao sa istim filterima. Opcije su ispod |
| `onNewValue(listener, {scope?})` | funkciju za odjavu; `listener` dobija svaku novu vrednost ove aplikacije, a uz `scope: "group"` i ostalih aplikacija grupe |
| `joinLive()` | `{ok: true, profiles}`; ulazi u uživo sobu aplikacije: članove koji ovu aplikaciju ove grupe imaju otvorenu i ušli su, na bilo kom uređaju. `profiles` su svi koji su u sobi sada, i gledalac, `[{profile_id, username, profile_picture_url}]`, jedan red po profilu. Od tada `onPresence` čuje svaki dolazak i odlazak, a `onBroadcast` ono što drugi pošalju. U sobi se ništa ne čuva. Samo za članove (`not_a_member`) i samo na strani grupe (u listu preko mape `unavailable`). Strana je u sobi dok aplikacija može da bude na ekranu: druga kartica, druga aplikacija ili izlazak iz grupe je izvode, a povratak je vraća. Ponovni poziv ne smeta |
| `leaveLive()` | `{ok: true}`; izlazi iz uživo sobe, a ostali to čuju u `onPresence` |
| `broadcast(data)` | `{ok: true}`; šalje `data`, JSON objekat do 4 KB (`invalid_value`), svima ostalima u sobi, odmah i bez čuvanja. Strana koja šalje ne čuje svoju poruku, a gledaočeve druge strane čuju. Strana šalje 60 poruka zaredom, a limit se obnavlja tokom 1 s (`rate_limited`), nezavisno od limita upisa, pa igra može da šalje poruku u svakom frejmu. U sobi sa više od 10 otvorenih strana svaka šalje manje. Član može da šalje i kad nije ušao, samo ništa ne čuje |
| `onBroadcast(listener)` | funkciju za odjavu; `listener({data, profile_id, username})` za svaku poruku koju je druga strana poslala u sobu. Pošiljaoca upisuje Potok, pa niko ne šalje u tuđe ime |
| `onPresence(listener)` | funkciju za odjavu; `listener(profiles)` sa svima u sobi kad `joinLive` uspe i kad god neko dođe ili ode. Lista može da stigne i ista kao pre (još jedna strana nekoga ko je već tu) |
| `getCurrentProfile()` | profil ili `null`. U `details` (`first_name`, `last_name`, `occupation`, `place`, `phone`, `email`, `website`) i `description` je samo ono što profil pokazuje članovima ove grupe; čega nema, toga nema ni u `details`, a `description` je `null` |
| `getDescription()`, `updateDescription(html, {descriptionFormat?})` | `{ok: true, group}` za opis ove aplikacije |
| `listSubgroups(name, {limit?, beforeId?, from?, to?, aroundId?, brief?})` | `{ok: true, groups, has_more, has_newer}`: grupe ispod direktne podgrupe sa tačnim imenom `name` (ili sa tim `id`-jem, kad je `name` broj: ostaje i kad se podgrupa preimenuje), ili ispod grupe odmah ispod nje, po `id`-ju (rubrika sajta u `.site`); `brief: true` umesto celog `description_html` daje `summary`, tekst kartice do 200 znakova, od najnovije, najviše 50 po pozivu (podrazumevano 20). `from` i `to` su trenuci u ISO 8601 sa zonom i ostavljaju grupe objavljene u tom periodu: `from` ulazi u period, a `to` ne ulazi. `aroundId` umesto prve strane daje grupe oko te jedne, ma koliko duboko stajala: do `limit` sa svake strane, a `has_newer` kaže da iznad njih ima još. Grupa koje nema u listi daje prvu stranu, pa proveri da li je `id` u `groups` |
| `openGroup(id, {tab?})` | `{ok: true}`; vodi gledaoca na roditelja ove grupe ili u grupu do tri nivoa ispod nje (kao `getSubgroup`): u chat, sa `tab: "description"` na opis, gde radi grupa koja je aplikacija, sa `tab: "settings"` na podešavanja, a sa `tab: "templates"` na karticu Šabloni u podešavanjima. Na samu grupu aplikacije vodi samo sa `settings` i `templates`. Aplikacija se gasi sa stranicom |
| `openMap({lat, lng, label?})` | `{ok: true}`; vodi gledaoca, na istoj strani, na mapu korena, na tu tačku (u stepenima): pin sa slikom ove grupe i kartica sa njenim imenom i oznakom `label` (jedan red, najviše 80 znakova). Za mesto koje aplikacija čuva u svojim podacima, npr. proizvođača ili mesto podele; mesto same grupe ostaje kakvo jeste. Tačka van opsega daje `invalid_place`, a gost `forbidden`. Aplikacija se gasi sa stranicom |
| `saveEvent(key, {title, startsAt, endsAt?, place?, point?, description?, reminders?})` | `{ok: true, event_id, created}`; upisuje događaj u kalendar ove grupe pod ključem aplikacije (od 1 do 64 slova, cifara i znakova `_ . : -`, jedinstven u grupi) ili menja onaj koji pod tim ključem već drži, u ime gledaoca i sa njegovim pravima: za nov treba `create_events`, za izmenu da je autor ili `manage_events` (inače `forbidden`), a kalendar je samo za članove (`not_a_member`). Šalje se ceo događaj, a ono što izostane briše se: `startsAt` i `endsAt` su trenuci u ISO 8601 i čitaju se u zoni gledaočeve strane; bez `endsAt` događaj traje sat, a kraj može da bude i jednak početku, kao kod roka. `place` je mesto rečima, `point` je `{lat, lng}` ili `null`, a `reminders` organizatorovi podsetnici u minutima pre početka (0, 5, 15, 30, 60, 120, 1440, 2880 ili 10080; `[]` za nijedan). Otkazan događaj se vraća, sa podsetnicima članova. Događaj iz aplikacije se nikad ne najavljuje u razgovoru, a izmena nikome ne šalje obaveštenje: podsetnici prate novo vreme. Do događaja koji je dodao čovek aplikacija ne stiže. `invalid_event` sa `fields` kaže šta događaj nije primio. Sa `cancelEvent` najviše 120 događaja na sat po osobi |
| `cancelEvent(key)` | `{ok: true}`, i za već otkazan; otkazuje događaj koji aplikacija drži pod tim ključem, bez obaveštenja, a kasniji `saveEvent` ga vraća. `not_found` kad ga nema, `forbidden` ako gledalac nije autor i nema `manage_events` |
| `setEventReminders(key, minutes)` | `{ok: true}`; gledaočevi podsetnici za događaj pod tim ključem, umesto organizatorovih: minuti pre početka, `[]` za nijedan, ili `null` da opet važe organizatorovi. Svako podešava samo svoje, pa aplikacija daje podsetnik onima kojih se događaj tiče, kako ko od njih nešto uradi. `not_found` kad događaja nema |
| `getGroup()` | `{ok: true, group}`: ova grupa, njen roditelj i šta gledalac tu sme; `signed_in: false` za gosta |
| `listPolls({status?, beforeId?})` | `{ok: true, polls, has_more}`: glasanja ove grupe, od najnovijeg, po 30, onoliko koliko njihova pravila pokazuju gledaocu. `status` je `"open"`, `"closed"` ili `"waiting"`, ono u čemu gledalac još može da glasa |
| `getPoll(id)` | `{ok: true, poll}`; broj koji gledalac ne sme da vidi je `null` |
| `openPoll(id)` | `{ok: true}`; otvara glasanje u dijalogu Potoka, preko aplikacije, gde gledalac glasa. Aplikacija samo čita: radi za svakog gledaoca, a glas može da bude konačan |
| `openPollForm()` | `{ok: true}`; otvara Potokovu formu za novo glasanje, ako `can_start_polls` iz `getGroup` to dozvoljava |
| `onPollChange(listener)` | funkciju za odjavu; `listener` dobija id glasanja koje se promenilo, dobilo glas ili je obrisano |
| `toggleGroupReaction(id, emoji)` | `{ok: true, reactions}`; dodaje reakciju gledaoca na grupu ispod ove, ili je skida, kao klik na reakciju. Radi za svakog gledaoca sa `can_react` na toj grupi, i troši limit upisa |
| `pickEmoji()` | `{ok: true, emoji}`; gledalac bira emoji u Potokovom biraču. Poziv čeka koliko god treba, a `{ok: false, error: "cancelled"}` znači da je birač zatvoren |
| `shareGroup(id, {inApp?})` | `{ok: true}`; stranica nudi deljenje linka grupe do koje stiže `openGroup`. Frame nema ni Web Share ni clipboard. Sa `inApp: true` link vodi na ovu aplikaciju otvorenu na toj grupi, koja mora da bude ispod nje |
| `linkGroup(id, {push?})` | `{ok: true, entry}`; upisuje grupu u adresu strane (`?at=<id>`), pa ta adresa otvara aplikaciju baš tu. Bez `push` adresa se menja u mestu; sa `push: true` to je novi korak istorije, kao kad sajt pređe na drugu stranicu: dugme Nazad vraća prethodni, a aplikacija za to čuje preko `onLinkedGroupChange` umesto da se strana napusti. `null` briše grupu iz adrese. `entry` je broj koraka istorije (za vraćanje skrola) |
| `onLinkedGroupChange(listener)` | funkcija koja skida slušaoca; `listener({group_id, entry})` kad Nazad ili Napred dovedu stranu na drugi korak koji je aplikacija dodala, ili na adresu s kojom je otvorena (`group_id: null` je početak) |
| `getSubgroup(id, {brief?})` | `{ok: true, group}` sa `parent_id`: grupa do tri nivoa ispod ove (direktna podgrupa ili ona koju bi `listSubgroups` mogao da vrati), ma gde stajala, ako gledalac vidi svaku grupu na putu: ono što aplikacija otvara iz adrese |
| `searchSubgroups(q, {under?, root?, limit?, beforeId?})` | `{ok: true, groups, has_more}`: grupe jedan nivo ispod direktnih podgrupa (ili ispod `under`, ili ispod podgrupa od `root`, kao rubrike sajta u `.site`) čiji naziv ili tekst sadrži `q`, bez obzira na velika slova, kvačice i pismo; svaka sa `summary`. Gost tekst pretražuje samo tamo gde je otvoren gostima |
| `getLinkedGroup()` | `{ok: true, group_id}`: grupa iz adrese ili `null`. Niko je ne proverava, to radi `aroundId` |
| `listPersonal()`, `getPersonal(key)`, `setPersonal(key, value)`, `deletePersonal(key)` | lična memorija aplikacije: ono što čuva samo za gledaoca, isto na svakom uređaju, npr. dokle je stiglo čitanje. Ne čita je niko drugi, ni urednici aplikacije, a gledalac je vidi i briše u podešavanjima Potoka. Vraća `{ok: true, items: [{key, value, updated_at}]}`, `{ok: true, value}` (`null` za ključ koji ne postoji) i `{ok: true}`. Ključ ima od 1 do 64 slova, cifara i znakova `_ . : -` (`invalid_key`), vrednost je bilo šta što JSON drži, do 16 KB (`too_big`), a aplikacija čuva najviše 100 ključeva po osobi (`too_many_keys`). Upis troši limit upisa. Gostu memorija ostaje u pregledaču |
| `openLogin()` | `{ok: true}` dok strana odlazi na Potokovu prijavu, koja gosta vraća na istu grupu; bilo gde drugde `unavailable`. Za dugme „Prijavi se“ u aplikaciji, jer frame ne može sam da napusti stranu |
| `listChildren({limit?, beforeId?, from?, to?, aroundId?, under?})` | `{ok: true, groups, has_more, has_newer}`: direktne podgrupe (sa `under` grupe ispod te grupe), istim redom i sa istim opcijama kao `listSubgroups`, svaka i sa `publish_at` i `publish_failure` |
| `getChild(id)` | `{ok: true, group}` sa izvorom opisa; `description` je `null` za grupu koju gledalac ne sme da menja i za aplikaciju |
| `createChild(attrs)` | `{ok: true, group}`; nova podgrupa, a gledalac postaje njen admin. Sa `under` ide ispod te grupe (rubrika sajta u `.site`, članak u rubriku); sa `editorsOnly: true` u novu grupu podgrupe dodaju samo oni koji smeju da je menjaju, pa članovi ne mogu da ubace svoje grupe među članke |
| `moveChild(id, {under, to})` | `{ok: true, group}`; premešta grupu ispod `under` u grupu `to` sa istim roditeljem: članak sajta u drugu rubriku |
| `applyAccessToChildren({root?})` | `{ok: true, updated, skipped}`; grupama koje aplikacija drži (podgrupe i grupe ispod njih) ponovo daje goste i otvoreni chat ove grupe, gde se razlikuju. Sa `root` (direktna podgrupa, id ili ime) to radi njoj, njenim podgrupama i grupama ispod njih: `.site` sajta, rubrikama i člancima |
| `createChildren(children, {onExisting?})` | `{ok: true, groups: [{id, key, created}]}`; do 100 podgrupa odjednom, sve ili nijedna (`invalid_group` sa `index`-om one koja ne prolazi), za jedan upis limita. Podgrupa čiji `key` već postoji ne pravi se ponovo (`created: false`), pa se poziv koji je istekao šalje ponovo isti |
| `updateChild(id, attrs)` | `{ok: true, group}`; menja samo polja koja dobije, a grupu koja je aplikacija odbija sa `forbidden` |
| `withdrawChild(id)` | `{ok: true, group}`; grupa postaje privatna, prestaje da nasleđuje i nasleđeni članovi izlaze |
| `previewDescription(text, {descriptionFormat?})` | `{ok: true, html}`: tekst onako kako će ga feed prikazati, prečišćen na serveru |
| `listTemplates()` | `{ok: true, templates}`: šabloni same grupe i svih grupa iznad nje, prvo najbliži, kako ih urednici prave na kartici Šabloni. Svaki je `{id: "custom:<n>", name, purpose, rev, fields, own, owner, thumbnail}`; `thumbnail` je njegov HTML sa primerima, prečišćen. Ugrađene šablone aplikacija drži sama |
| `renderTemplate(id, fields)` | `{ok: true, description, name, html, missing, rev}`: opis od jednog od tih šablona, ispisan na serveru. `description` se čuva sa `descriptionFormat: "html"`, `name` je ime objave, `missing` nazivi obaveznih polja koja su još prazna. Računa se kao upis |

Opcije za listanje:

- `limit`, `offset`
- `orderDir`: `"asc"` (podrazumevano, od najstarije) ili `"desc"` (od najnovije)
- `afterId`, `beforeId`: strana odmah uz taj `id`, redom koji si tražio. `beforeId` daje vrednosti odmah pre njega, `afterId` one odmah posle, a oba one između. `has_more` kaže da li iza strane ima još, dalje od kursora: uz samo `beforeId` to su starije vrednosti. `offset` se broji od kursora
- `match`: objekat; ostaju vrednosti čiji ga `data` sadrži (`{status: "open"}`). Poredi i JSON tip, pa `{n: 5}` ne nalazi `"5"`, a `{tags: ["a"]}` nalazi svaku listu koja ima `"a"`. Sve osim objekta (do 4 KB kao JSON) daje `invalid_match`
- `searchField` i `searchValue`: traži tekst u `data[searchField]`, bez obzira na velika i mala slova; sužava zajedno sa `match`
- `total: true`: dodaje `total`, koliko vrednosti filteri ostavljaju na svim stranama
- `orderBy`: ključ u `data` (polje `"number"` se sortira numerički), u smeru `orderDir`. Tada kursori samo sužavaju po `id`, a strane idu preko `offset`
- `scope`: bez njega samo vrednosti ove aplikacije; `"group"` dodaje vrednosti ostalih aplikacija grupe

Opcije za `aggregateValues`, uz `match`, `searchField` / `searchValue` i `scope` iznad:

- `fields`: do 5 ključeva. Za svaki `fields[ključ]` je `{count, sum, avg, min, max}` nad vrednostima koje tu imaju broj: JSON broj ili string koji je običan decimalni broj (`"12"`, `"-3.5"`, ali ne `"1,5"` ni `"1e3"`), do 61 znak. `count` kaže koliko ih je bilo; bez nijednog, `sum` je 0, a ostalo `null`
- `under`: putanja od najviše 3 ključa do objekta u kom se ključevi čitaju (`["a"]`); podrazumevano vrh `data`
- `groupBy`: ključ. Tada je `buckets` lista `[{value, count, fields}]` po vrednosti tog ključa, prvo 50 najvećih, a `other` je `{buckets, count}` za ostale. String, broj ili boolean je grupa, kao tekst do 200 znakova; vrednosti bez njega su grupa `null`. Bez `groupBy`, `buckets` i `other` su `null`
- Ključevi imaju od 1 do 64 bajta, a sve ostalo daje `invalid_aggregate`. Poziv traje najviše 5 s (`timeout`), a sa `summarizeValues` ulazi u limit od 120 u minuti po gledaocu (`rate_limited`), jer svaki čita sve vrednosti koje filteri ostavljaju
- `{collection}` radi za one koji čitaju celu kolekciju, i čita na `under` iz njenog pravila

Vrednost izgleda ovako: `{id, content, data, content_format, is_data, group_id, parent_id, creator_id, creator_username, description_id}`. Listane vrednosti imaju i `inserted_at` i `updated_at`.

`group` izgleda ovako: `{id, description_id, name, description, description_format}`. `id` je id grupe, a `description_id` je `null` za podrazumevani opis.

Podgrupa iz `listSubgroups` i `listChildren` izgleda ovako: `{id, name, description_html, app_description, uses_api, picture_url, is_public, inherits_members, creator_id, inserted_at, published_at, last_value_at, comment_count, reactions, can_react}`. `description_html` je prečišćen HTML, pa sme u stranicu aplikacije, a element sa klasom `rich-content` oko njega daje stilove stranice grupe. `null` je za grupu bez opisa i za aplikaciju, čiji je opis izvorni kod. `app_description` je ono što aplikacija kaže o sebi u meta tagovima (`<meta name="description">`), kao običan tekst, a `null` je za sve ostale grupe. `comment_count` je broj poruka u chatu grupe, bez niti. `reactions` su `[{emoji, count, mine}]`, redom kojim su emoji prvi put upotrebljeni. `can_react` kaže sme li gledalac da reaguje: član sa dozvolom za reakcije, ili nečlan javne grupe ako uloga „Svi“ ima tu dozvolu.

Kod aplikacije pišu oni koji uređuju njenu grupu, a aplikacija može da pošalje dalje sve što dobije. Zato Potokovi buildovi dobijaju podgrupe koje vidi gledalac, a svaka druga aplikacija javne podgrupe i samo one zatvorene koje, osim gledaoca, vide i **svi koji smeju da uređuju grupu aplikacije** (`edit_group`). Ostale su `not_found` i nema ih ni u jednoj listi, broju ni na mapi. To važi za sve pozive o podgrupama, za `parent` u `getGroup` i za mapu. Ako aplikaciji neka podgrupa nedostaje, neka svi urednici uđu u nju, a nacrt koji se deli po ulogama (`inheritRoleKeys`) neka navede sve uloge koje uređuju, i `"admin"`. Zatvorenu podgrupu koju je sama napravila aplikacija zadržava dok je stranica otvorena. `openGroup`, `showGroup` i `shareGroup` idu po pravima gledaoca.

`listSubgroups` vidi ono što vidi i gledalac: bez niti, direktnih razgovora i privatnih grupa čiji gledalac nije član. Ako gledalac ne vidi ni samu podgrupu, odgovor je `not_found`. Imena nisu jedinstvena, pa od više podgrupa istog imena važi najstarija. Sledeća strana je `beforeId` sa `id`-jem poslednje grupe prethodne strane. Red je od najnovije, a zatvorena grupa (privatna, bez nasleđivanja) računa se od trenutka kad se otvorila, što je `published_at`.

`listChildren`, `getChild`, `createChild`, `updateChild`, `withdrawChild`, `moveChild` i `previewDescription` rade u ime gledaoca, pa traže gledaoca koji sme da menja grupu aplikacije (`can_manage_children` iz `getGroup`); `listTemplates` i `renderTemplate` rade i za onoga ko u njoj sme da pravi podgrupe (mapa tako piše opis novog mesta). Ostali dobijaju `forbidden`. Dosežu direktne podgrupe, a sa `under` i grupe ispod grupe jedan ili dva nivoa niže: `under` je njen id, ili ime direktne podgrupe (`".site"`). Nikad ispod aplikacije ni grupe za fajlove aplikacije, ni ispod grupe u njima. `updateChild(id, attrs, {updatedAt})` sa `updated_at` koji je aplikacija pročitala odbija čuvanje posle tuđeg (`conflict`, sa grupom kakva je sada). Zakazana objava: `publishAt` (ISO 8601 sa zonom, unapred, najviše godinu dana) i `publishAs: {isPublic, inheritsMembers}` u `createChild` i `updateChild` otvaraju nacrt sam u to vreme, u ime gledaoca; `publishAt: null`, ručna objava ili povlačenje brišu vreme. Nacrt je zatvorena grupa ili privatna grupa koja nasleđuje samo po ulogama: on nema `published_at`. Pravljenje traži i `create_subgroups` (`can_create_children`), a izmena traži i `edit_group` u samoj podgrupi.

`attrs` su `{name, description, descriptionFormat, isPublic, inheritsMembers, inheritRoleKeys, picture, lat, lng, pin}`. `inheritRoleKeys` uz `inheritsMembers` sužava nasleđivanje na članove grupe aplikacije koji tu imaju neku od tih uloga (ključevi iz `listRoles`): dolaze sa svim svojim ulogama i odlaze kad izgube poslednju od njih. Prazan spisak ili „everyone“ uzima sve članove, a ključ koji grupa nema odbija se sa `invalid_group`. Kad ga `updateChild` suzi, odlaze oni koji mu više ne odgovaraju, osim gledaoca. `lat` i `lng` su mesto na mapi, oba ili nijedno (oba `null` u `updateChild` brišu mesto), a `pin` je ključ iz `pins.icons` iz `getMapConfig`. U `createChildren` svaka podgrupa ima još `key`, ključ aplikacije od 1 do 64 znaka, jedinstven ispod ove grupe i upisan jednom, a `picture` ne ide. Grupe sa ključem su zapisi: vidi ih njihova mapa, a mapa korena i biranje mesta za događaje ne. Aplikacija ne može da postavi `uses_api` ni bilo šta drugo, i nema poziva za brisanje grupe. `picture` je adresa slike ili `data:` adresa, najviše 1.000.000 znakova, a stiže na `picture_url`, koji ne traži sesiju ni za privatnu grupu.

`group` iz `getGroup` izgleda ovako: `{id, name, is_public, inherits_members, inherit_role_keys, parent, can_manage_children, can_create_children, everyone_creates_subgroups, can_start_polls}`, a `parent` je `{id, name, is_public, uses_api}` ili `null` ako gledalac ne vidi tu grupu. `group` iz poziva za podgrupe je podgrupa sa još `{description, description_format, can_edit, inherit_role_keys, member_count, updated_at, key, lat, lng, pin}`.

Primer dve aplikacije na ovim pozivima, od kojih jedna piše ono što druga prikazuje, opisan je u projektu potok-ide, u `docs/feed-i-feedcreator.md`.

Neuspeo poziv vraća `{ok: false, error, message?}`. Mogući kodovi greške su `not_a_member`, `forbidden`, `rate_limited`, `invalid_value`, `invalid_description`, `invalid_group`, `invalid_match`, `invalid_aggregate`, `invalid_key`, `invalid_event`, `timeout`, `unknown_method`, `stale_app`, `not_found`, `preview` i `disconnected`. Ako stranica ne odgovori za 10 s, promise se odbija (reject).

Tip podataka se zadaje generikom:

```ts
type Item = { name: string; count: number };

async function load() {
  const reply = await potok.getGroupDataValues<Item>();
  if (!reply.ok) return console.error(reply.error);

  const total = reply.values.reduce((sum, v) => sum + (v.data?.count ?? 0), 0);
}
```

Isti zbir, a da aplikacija ne čita sve vrednosti, daje `aggregateValues`:

```ts
const reply = await window.potok.aggregateValues({ fields: ["count"] });
if (reply.ok) console.log(reply.fields.count.sum);
```

## Dev mock

U `npm run dev` [src/potok-dev.ts](src/potok-dev.ts) pravi `#group-panel-description` i postavlja lažni API koji odgovara isto kao potok:

- Vrednosti čuva u `localStorage` pod ključem `potok-dev:values`, pa prežive reload. Za reset pokreni `localStorage.removeItem('potok-dev:values')` u konzoli. Kartice iste aplikacije dele vrednosti i upisuju jedna za drugom (Web Lock), pa dve kartice nikad ne dobiju isti id i nijedna ne prepiše tuđe redove. Id se ne ponavlja ni posle brisanja, kao u bazi. Bez Web Locks (`http://` adresa koja nije `localhost`) upisi ne čekaju red.
- Paginacija, pretraga i sortiranje rade kao na serveru.
- Posle upisa šalje novu vrednost svim callback-ovima, i pošiljaocu, kao potok.
- Trenutni profil je `dev-user`, sa admin pravima. `?viewer=reader`, `member`, `outsider` ili `guest` u URL-u glumi drugog gledaoca, sa njegovim profilom (`dev-reader` i ostali, svaki sa svojim id-jem i slikom), koji upisuje i njegove vrednosti. Gost nema profil (`getCurrentProfile()` vraća `null`, `getGroup()` ima `signed_in: false` i nijedno pravo), podgrupe dobija bez autora i reakcija, a `openLogin` samo piše u konzolu.
- Grupe za `listSubgroups` stoje u `localStorage` pod ključem `potok-dev:subgroups`, kao `{"<ime podgrupe>": PotokSubgroup[]}`, a puni ih sama aplikacija u dev-u. Tu su i grupe jedan nivo dublje, pod imenom svoje roditeljske grupe (`.site` → rubrike, rubrika → članci). `openGroup`, `openMap` i `shareGroup` samo pišu u konzolu, `toggleGroupReaction` menja taj isti ključ, a `pickEmoji` pita preko `prompt`-a.
- Glasanja stoje pod ključem `potok-dev:polls`, kao `PotokPoll[]`. Potokove forme i glasanja ovde nema: `openPollForm` dodaje glasanje, a `openPoll` glasa za prvi odgovor.
- Proces kolekcije (`process` u njenom pravilu) radi u samoj stranici, a instance stoje pod ključem `potok-dev:processes`. Servisni koraci samo pišu u konzolu šta bi Potok uradio. Poruka čiji tekst ispadne prazan obara instancu sa `empty_text`, kao u Potoku, pa `retryProcess` ima šta da pokrene. Tajmeri i rokovi bude instancu dok je stranica otvorena, ili pri sledećem pozivu. Od procesa nacrtanih u Potoku (`listWaiting`) gledaoca čekaju dva stalna primera, forma i odluka. `completeTask` traži potvrdu preko `prompt`-a, u kome je komentar, a u potok-u je to dijalog preko aplikacije; ko odustane, dobija `cancelled`.
- Događaji iz `saveEvent` stoje pod ključem `potok-dev:events`, po ključu aplikacije, sa podsetnicima svakog gledaoca. Svaki član sme da doda događaj (`create_events` je svima podrazumevano), a menja ga i otkazuje samo autor ili urednik; mock u konzolu piše šta bi pokazao Potokov kalendar.
- Uživo soba su kartice ovog pregledača sa istom aplikacijom (`?app=`). Kartica je onaj koga `window.potok.getCurrentProfile()` vraća u tom trenutku: otvori drugu sa `?viewer=member` (ili `reader`) i dve kartice vide jedna drugu u `onPresence` i čuju šta druga pošalje, a dev alati aplikacije koji sami glume više ljudi u više kartica ne moraju ništa da menjaju. Poruke idu preko `BroadcastChannel`, a ko je u sobi čita se iz Web Locks: svaka kartica u sobi drži bravu dok ne izađe ili se ne zatvori, pa zatvorena kartica izlazi sama. Bez Web Locks (`http://` adresa koja nije `localhost`) soba pokazuje samo svoju karticu. Limit od 60 poruka u sekundi i 4 KB važi kao u potok-u.
- Lična memorija stoji u `localStorage`, svaki ključ u svom unosu `potok-dev:personal:<gledalac>:<aplikacija>:<ključ>`, posebno za svakog gledaoca iz `?viewer=` i svaku aplikaciju, sa istim ograničenjima kao u potok-u. Kartica tako menja samo ključ koji upisuje, a tuđe ne dira. Stari zajednički unos `potok-dev:personal` mock sam razdeli pri prvom pozivu.
- Podgrupe aplikacije stoje pod ključem `potok-dev:children`. `potok-dev:group` menja polja koja vraća `getGroup`, na primer `{"can_manage_children": false}` za gledaoca bez prava.
- `previewDescription` i `description_html` su gruba zamena za server: skidaju komentare i skripte, a markdown ostaje običan tekst. Šta server stvarno propušta vidi se tek u potok-u.
- Šabloni za `listTemplates` stoje u `localStorage` pod ključem `potok-dev:templates`, kao `PotokTemplate[]` bez `thumbnail`; bez njega mock ima jedan primer. `renderTemplate` samo ređa polja jedno ispod drugog: pravi HTML šablona ispisuje tek potok.
- Bez parametara aplikacija radi kao podrazumevani opis. Sa `?app=<id>` u URL-u (npr. `http://localhost:5173/?app=2`) radi kao alternativni opis sa tim id-jem. Vrednosti svih aplikacija stoje pod istim ključem, pa `scope: "group"` vidi sve.

Razlike u odnosu na potok:

- `potok` i `window.potok` su isti objekat sa oba API-ja. U potok-u su odvojeni, i tipovi to poštuju.
- Grupu ovde uređuje samo `dev-user`, koji vidi sve podgrupe, pa aplikaciji nijedna nije skrivena. U potok-u sopstvena aplikacija ne dobija zatvorenu podgrupu koju neki od urednika ne vidi.
- `updateGroupDescription` samo zapamti opis, a u potok-u bi se aplikacija ponovo učitala.
- Nema daisyUI stilova stranice, pa klase poput `btn` ili `table` u dev-u nisu stilizovane.
- Nema drugih korisnika (osim kartica u uživo sobi), limita upisa ni grešaka poput `stale_app`; `not_a_member` daju samo gledaoci `outsider` i `guest`.
- Nove vrednosti ne prelaze iz jednog taba u drugi, pa aplikacija na `/?app=2` ne dobija uživo vrednosti upisane na `/`.

## Pravila i zamke

- **Bez top-level `await` u kodu aplikacije.** Wrapper ubacuje bundle u običnu funkciju. Zato je `await` van `async` funkcije sintaksna greška, i aplikacija se ne pokreće. Izuzetak je `if (import.meta.env.DEV)` blok na vrhu `main.ts`, jer se on izbacuje iz build-a.
- **Sav JS mora biti u jednom fajlu.** Ne koristi dinamički `import()` ni podelu na chunk-ove, jer se objavljuje samo `potok-build.html`.
- **Slike i fontovi moraju biti inline** (data URL ili SVG u HTML-u) ili sa apsolutnog URL-a. Fajlovi iz `dist/assets` i `public/` se ne objavljuju. Vite sam inline-uje samo asset-e manje od 4 KB (`build.assetsInlineLimit`).
- **`data` mora biti JSON objekat.** Niz, broj ili tekst server odbija sa `invalid_value`.
- **Vrednosti se uglavnom samo dodaju.** Legacy `potok` nema izmenu ni brisanje, pa stanje računaj iz svih vrednosti: na primer poslednja vrednost po korisniku, kao u demou, ili zbir. U `window.potok` autor menja svoju vrednost sa `updateValue` samo kad pravilo kolekcije to dozvoljava (`edit_own`), a vrednosti brišu samo urednici (`deleteValue`, `deleteValues`).
- **`updateGroupDescription` menja samu aplikaciju.** Opis je HTML aplikacije, pa je ovaj poziv ponovo pokreće. Menja samo opis te aplikacije (podrazumevani ili alternativni). Ne koristi ga za čuvanje stanja.
- **Limiti:** najviše 200 vrednosti po strani i 5000 za `getGroupDataValues()` bez `limit`. Upisa može biti najviše 30 zaredom, a limit se obnavlja tokom 10 s. Poruka uživo sobe (`broadcast`) najviše 60 zaredom, obnavlja se tokom 1 s i ne troši limit upisa.
- **Prava:** upis traži članstvo u grupi, a izmena opisa traži pravo na izmenu grupe.
- **Gost samo čita.** Javna grupa može da otvori opis i onima bez naloga, i tada aplikacija radi i za njih: `getCurrentProfile()` vraća `null`, a od poziva rade samo oni koji čitaju (podgrupe, mapa, javna glasanja, javna pravila). Umesto dugmeta koje gostu ne radi pokaži „Prijavi se“ sa `openLogin()`. Postojeće grupe zadržavaju kopiju aplikacije sa kojom su napravljene.
- **Licence putuju sa build-om.** Na vrh skripte u `potok-build.html` build upisuje pun tekst licence svakog paketa iz `node_modules` koji pakuje (Vite-ov `build.license`). Komentare sa `@license` ili `/*!` iz samog koda zadržava, iako ih Vite pri minifikaciji inače briše. Kod koji ulazi bez napomene dobija je u tvom kodu ili CSS-u: daisyUI-jev CSS iz Tailwind dodatka stiže bez nje, pa aplikacije sa daisyUI-jem imaju `/*! daisyUI | MIT License | https://daisyui.com */` u `style.css`.
- **Tailwind ne čita dev mock ni tipove.** `src/style.css` isključuje `potok-dev.ts` i `potok.ts` (`@source not`). Nijedan ne ulazi u build, ali bi Tailwind reči iz njih uzeo za klase i dodao ih u CSS build-a: komentari tipova su tako doneli `.border` i `.rounded`.

## Licenca

MIT, vidi [LICENSE](LICENSE).
