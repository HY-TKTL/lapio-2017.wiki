# Opiskelijan Digitaidot

Tutustu [Opiskelijan Digitaidot](http://blogs.helsinki.fi/opiskelijan-digitaidot/2017/06/21/suoritusohjeet/) -sivuun ja aloita tehtävien tekeminen. Tehtäviä kannattaa alkaa tehdä heti, jotta kokeen voi suorittaa mahdollisimman nopeasti.

# HUOM TÄRKEÄÄÄ!

Kurssin toisen viikon tehtävät. Ne ovat luonteeltaan keveämpiä kuin ekan viikon tehtävät. **TEE TEHTÄVÄT CSFS kotihakemistoon.** Pääset CSFS-kotihakemistoon viime viikon symbolisen linkin kautta. Jos jäi tekemättä, tee se nyt.

# Itse tehtävät

Työvälineessä tehdään [HTML5-standardin](http://en.wikipedia.org/wiki/HTML5) mukaiset sivut. Sivujen HTML-koodin tulee olla järkevästi ryhmitettyä ja sisennettyä.

HTML5:n tärkeät uutuudet verrattuna HTML4:ään ([lyhyesti](http://en.wikipedia.org/wiki/HTML5#Differences_from_HTML.C2.A04.01_and_XHTML.C2.A01.x) tai [pitkästi](http://diveintohtml5.info/)):

- Uudet [rakenne-elementit](http://diveintohtml5.info/semantics.html#new-elements): section article aside nav. Ei enää [divejä](http://en.wikipedia.org/wiki/Span_and_div)!
- Uudet multimedia- ja grafiikkaelementit: [video](http://en.wikipedia.org/wiki/HTML5_video) audio canvas svg.
- [Tyhjät elementit](http://www.w3.org/TR/html-markup/syntax.html#void-element) saavat sisältää tai olla sisältämättä "/" ennen ">":

    `<img src="kissahevonen.jpg" alt="kissa vai hevonen?" />`

    Mutta niille ei saa laittaa lopputagia: `</img>`.

### Materiaalia

- [HTML Dogin](http://www.htmldog.com/) tutoriaalit (HTML ja CSS) ovat lupsakoita ja perusteellisia. Suositellaan selattavaksi sivuja tehdessä! Tutoriaaleissa tehdään XHTML-sivuja, mutta ne on helppo soveltaa HTML5-sivuiksi (korvaa alun pitkä DOCTYPE lyhyellä HTML5-doctypellä).

- Erityisesti HTML5:n uudet ominaisuudet: [Dive into HTML5](http://diveintohtml5.info/), [HTML5 Doctor](http://html5doctor.com/).

- W3-konsortion sivuilta löydät alkuperäiset, kattavat standardit: [HTML5](http://www.w3.org/TR/html5/) ja [CSS(3)](http://www.w3.org/TR/CSS/).

- Validoi sivusi! [HTML5-validaattori](http://html5.validator.nu/) (myös [W3:n validaattori](http://validator.w3.org/) käy), [CSS-validaattori](http://jigsaw.w3.org/css-validator/).

### Huomiot

HTML-tehtävät rakentuvat enimmäkseen edellisten (HTML-tehtävien) päälle, joten ne kannattaa tehdä n. järjestyksessä. Tietenkin nokkelana opiskelijana huomaat, kun tehtäväpolku vaihtaa ulottuvuutta, ja hyödynnät ulottuvuusepäjatkumon jos nykyinen tehtävä tympii. Onnea matkaan!

Voit testata sivuja haluamallasi selaimella. Suosittelemme Chrome/Chromiumia tai Firefoxia.

# 1 [html-eka]

Kopioi seuraava sivujesi rungoksi. Talleta **CS**-kotihakemistosi public_html -hakemistoon nimellä eka.html. Käytä haluamaasi tekstieditoria, laitokselta löytyy esim [KWrite](https://en.wikipedia.org/wiki/KWrite).

```html
<html>
<head>
  <title>Mun sivu</title>
</head>

<body>
  <p> <!--> <p> on tekstielementti, ja tämä on kommentti </!-->
    Tervetuloa maailmanvalloitussivullemme! Voit kirjoittaa tähän mitä itse haluat, ei tarvitse sokkona kopioida tehtävänannon tekstiä (tämä on yliopisto)!
  </p>
</body>

</html>
```

> Voit myöhemmin vaihtaa pääsivun tiedoston nimeksi index.html, jolloin se näkyy alla annetulla osoitteella suoraan internetiin hakemistolistauksen sijaan, mutta tässä vaiheessa on toivottavaa että internet-selaimella näkee public_html -hakemistosi hakemistolistauksen.

# 2 [html-chmod]

**HUOM! Tee tehtävät CS-kotihakemistoon!**

Laita eka.html näkymään internetiin: http://cs.helsinki.fi/u/tunnus (tunnus on sinun käyttäjätunnuksesi). Tämä tehtiin jo tehtävässä [public_html]!

Paitsi: lisänä [public_html] -tehtävään, haluamme

1. index.html-tiedoston pois tieltä:

    - `mv index.html vanha_index.html`

2. public_html -hakemiston hakemistolistauksen näkyviin internetiin:

    - `chmod a+r .`  (huomaa piste, se tarkoittaa tätä hakemistoa)

Siirry päätteessä public_html -hakemistoon ja komenna vanha tuttu `ls -la` tai käytä viikolla yksi luomaasi aliasta `o`. Pohdi onko tiedosto-oikeudet riittävät laitoksen www-palvelimelle. WWW-palvelin kuuluu ryhmään o(thers). [Tutoriaali aiheesta](http://catcode.com/teachmod/). Asiaan palataan vielä kolmannella viikolla.

Siirry selaimella osoitteeseen http://cs.helsinki.fi/u/tunnus (korvaa tunnus). Pitäisi näkyä hakemistolistaus, jossa eka.html.

# 3 [html-h1]

Lisää eka.html:ään h1-otsikko, toinen tekstikappale ja tekstikappaleet p-elementtien sisään.

# 4 [html-indent]

Sisennä HTML-koodi. Tietojenkäsittelijän pitää aina sisentää, ihan kaikki! Eli näin:

```html
<html>

  <head>
    <title>Mun sivu</title>
  </head>

  <body>
    <h1>…</h1>

    <p>…</p>

    …
```

# 5 [html-doctype]

Lisää eka.html:ään [DOCTYPE](http://en.wikipedia.org/wiki/Document_type_declaration), joka kertoo sivun olevan HTML5-standardia.

Validoi: http://html5.validator.nu. Korjaa virheet! Ääkkösten aiheuttaman virhe korjataan seuraavassa tehtävässä.

# 6 [ääkköset]
Tee tämä tehtävä vaikka ääkköset toimisivatkin suoraan.

Laita ääkköset toimimaan ja niin että itse tiedät mistä on kyse.

1. Lisää eka.html:ään ääkkösiä jos ei jo ole. Voit myös lisätä läpällä [erikoismerkkejä](http://en.wikipedia.org/wiki/Miscellaneous_Symbols). Tallenna.

2. Katso mikä eka.html:n merkistökoodaus on.

    - gedit näyttää koodauksen, kun hoveroit hiirtä tiedoston tabin päällä
    - päätteessä komento [file](http://en.wikipedia.org/wiki/File_%28command%29) näyttää tiedoston tyypin ja koodauksen:

        tunnus@melkinkari:/cs/home/tunnus/public_html$ file -i *

        eka.html:  text/html; charset=utf-8

    - [curl](http://curl.haxx.se/) raportoi www-palvelimen ilmoittaman koodauksen (otsake Content-Type):
    `curl -I http://www.cs.helsinki.fi/u/tunnus/eka.html`

    - www-selain raportoi tunnistamansa merkistökoodauksen, ainakin Firefox: View > Character Encoding

3. Näkyykö ääkköset www-selaimessa oikein?

    Tällä kurssilla ja maailmassa muutenkin käytetään UTF-8 -merkistökoodausta. Ainakin gedit tallentaa oletuksena näin. Sen sijaan [HTTP-protokolla](http://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) määrittelee oletuskoodaukseksi vanhan ISO-8859-1, ja tämän johdosta pitää määritellä että käytämmekin utf-kasia.

4. Korjaa ääkköset toimimaan.

    Ääkköset voi korjata kahdella tavalla:

      1. [.htaccess](http://www.charset.org/), jonka voi laittaa vaikka CSFS-kotihakemistoon public_html -kansioon, jolloin se pätee kaikkiin html-dokumentteihisi laitoksen www-palvelimella
      2. [meta charset](http://diveintohtml5.info/semantics.html#encoding), joka täytyy laittaa jokaiseen html-dokumenttiin erikseen
      3. (oikeasti on myös [lisää vaihtoehtoja](http://en.wikipedia.org/wiki/Character_encodings_in_HTML))

# 7 [html-list]

Lisää eka.html:ään HTML-lista, jossa kerrot miksi opiskelet tietojenkäsittelytiedettä. Lisää listaa ennen h2-otsikko "Miksi opiskelen tietojenkäsittelytiedettä?" tms.

# 8 [html-img]

Lisää sivulle kuva pörhyliäisestä kissasta. Muista antaa kuvalle pakollinen alt-attribuutti. Jos ei ole omaa kuvaa, käytä [Flickriä](https://www.flickr.com) tai vaikka Googlen kuvahakua.  [SVG](http://en.wikipedia.org/wiki/Scalable_Vector_Graphics)-muotoisen kuva on kiva lisä.

Mutta! Molemmista löytyy haku (advanced search) [Creative Commons](http://creativecommons.org/) -lisensoiduille kuville. **Käytä sivullasi vain kuvia, joiden lisenssi sallii (epäkaupallisen) uudelleenkäytön!** Usein tällöin vaaditaan attribuutio, eli kuvan alkuperäisen lähteen/tekijän ilmoittaminen. Tällaiseksi riittää linkki sivulle, josta kuva alunperin on peräisin. Yliopistolla sinun odotetaan osaavan tällaiset asiat!

# 9 [css]

Lisää eka.html:n head-elementin sisään seuraava style-elementti (oikein sisennettynä):

```html
<style type="text/css">

body {
  font-family: Helvetica, Arial, sans-serif;
  background-color: #efc;
  margin-left: 4em;
  margin-right: 20%;
}

h1 {
  border-bottom: thin solid gray;
}

</style>
```

# 10 [css-p]

Lisää sivun ensimmäiseen p-elementtiin class-attribuutti:

`<p class="ingressi">…</p>`

Sekä vastaava CSS-valitsin. Löytyy HTML dogin "CSS Intermediate" -osiosta! **Aseta ingressi kursivoiduksi.** Voit toki muutenkin muutella tyylejä kuten haluat.

# 11 [html-section]

Nyt seuraa HTML5:n isoimpia uutuuksia. Rakennetta (dokumenttitasoja) ei enää tehdä pelkästään h1…h6 -elementeillä, vaan uusilla rakenne-elementeillä. Ks. [Mozilla-devin mainio artikkeli](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/Sections_and_Outlines_of_an_HTML5_document).

Sivullasi pitäisi olla ennestään ainakin yksi h1- ja h2-otsikko. Lisää sivulle section-elementtejä siten, että sivun otsikko on suoraan bodyn alla, mahdolliset loput h1-otsikot on yhden section-elementin sisällä, h2-otsikot kahden section-elementin sisällä j n e . Muista taas sisentää. Siis näin:

```html
<h1>OMAT SIVUT</h1>

<section>
  <h1>…</h1>
  …

  <section>
    <h2>…</h2>
      …
  </section>

  …
</section>
```

Muuttuiko mikään selaimessa? Onko html-koodi nyt parempi/huonompi? Validoi!

Katso myös [HTML5 outlinerilla](http://gsnedders.html5.org/outliner/), että otsikkorakenne on oikein.

> Ps. mahdollisesti article-elementti on tilanteeseen sopivampi kuin section.

# 12 [html-section-h1]

Nyt kun jaoit dokumentin osioihin sisäkkäisin section-elementein, tehdään automaattista dokumenttien generointia tukeva muutos: vaihda kaikki otsikot h1-elementeiksi.

Section-elementtien pitäisi pitää huoli siitä, että otsikkorakenne/hierarkia on oikein. Tarkista [outlinerilla HTML5](http://gsnedders.html5.org/outliner/).

Mutta! Nyt aiempi CSS-tyyli h1-otsikoille meni rikki, koska kaikki otsikot ovat h1. Korjaa CSS-tyylit niin, että ainoastaan ensimmäinen (uloin) h1-otsikko saa alareunaviivan.

# 13 [html-footer]

Lisää sivun loppuun (section-elementtien ulkopuolelle) footer-elementti (alatunniste), jonka sisällöksi "🤓 MINUN työväline-sivu 2017 🤓" tms. Ks. [footer- ja muiden elementtien merkitys](http://diveintohtml5.info/semantics.html#new-elements).

# 14 [html-time]

Lisää footer-elementtiin "viimeksi muokattu" [time-elementti](http://diveintohtml5.info/semantics.html#time-element) ja siihen sekä päiväys että kellonaika.

# 15 [inspector]

Avaa Chromen/Chromiumin/Firefoxin web inspector. Chrome: Jakoavain→Tools→Developer Tools. Tai <kbd>ctrl</kbd> + <kbd>shift</kbd> + <kbd>i</kbd>, tai <kbd>F12</kbd>. Inspectorin saa molemmissa (kaikissa) selaimissa näkyviin myös oikea-klikkaamalla mitä tahansa sivun osaa ja "Inspect Element".

Valitse inspektorista h1-elementti ja vaihda sen css-ominaisuuksista alareuna (border-bottom) pois päältä. Reunaviivan pitäisi kadota selaimessa näkyvästä dokumentista välittömästi!

# 16 [html-toka]

Tee uusi (tyhjä) HTML-tiedosto: toka.html. Kopioi nykyinen eka.html pohjaksi. Poista vanha sisältö (kaikki body-elementin sisällä oleva). Lisää tilalle vaikkapa: "Tällä sivulla listaan ja kuvailen kissani/ponikokoelmani/islanninhevoseni/pokemon-korttini/jättimäiset robottini/tähtien sota -figuurini kuvineen." **Validoi**.

# 17 [css-link]

Huomasit, että samat CSS-tyylit ovat nyt molemmissa HTML-tiedostoissa? Ei oo kivaa, tietojenkäsittelijä ei ylläpidä duplikaatteja.

Tee uusi tiedosto: tyylit.css. Poista style-elementti (alkutagista <style> lopputagiin </style>) molemmista HTML-tiedostoista ja siirrä style-elementin sisältö (alku- ja lopputagin välissä olevat rivit) tiedostoon tyylit.css. Linkitä tyylit.css molempiin HTML-tiedostoihin:

`<link rel="stylesheet" type="text/css" href="tyylit.css" />`

# 18 [html-stuff]

Lisää toka.html:ään rutosti tekstiä. Otsikko, tekstikappaleita, listoja, copy-pastea, päivän fiiliksiä. Sekä **kaksi kuvaa**. Toinen sivun (tekstin) alkuun, toinen puoleenväliin. Näyttää pseudo-html:nä noin tältä:

**section.**

**h1.** Pörhyliäiset kissat tms. sinua kiinnostava aihe

**img.**

**p.** Tällä sivulla lisää pörheitä kissoja nimineen ja kuvineen! Tsuippaduippa! Teksti jatkuu vailla päämäärää, lalalalalalalala. Älä käytä lorem ipsumia.  **img.**  Teksti jatkuu. Tarvitset vielä pikkiriikkisen tekstiä, jotta se täyttää koko selainikkunan. Sen on syytä täyttää koko selainikkuna, jotta seuraava tehtävä onnistuu. Onnea matkaan!

Ps. validoi!

# 19 [css-float]

Laita kuvat kellumaan! Lisää img-elementteihin CSS-luokkia seuraavasti. Ensimmäiseen kuvaan `<img class="vasen" … />` ja toiseen kuvaan `<img class="oikea" … />`.

Lisää vastaavat CSS-valitsimet tyylit.css:ään. Sitten kuvat kellumaan ([float](http://www.htmldog.com/reference/cssproperties/float/))!

Kelluta vasen-luokkaiset vasemmalle ja oikea-luokkaiset oikealle. Jos menee oikein, teksti rullaa kuvien välissä ja jatkuu automaattisesti kuvan alle. Jos rullaa liian lähellä kuvaa, laita enemmän marginaalia. Kuvalle vai tekstille?

# 20 [html-a]

Linkitä eka.html→toka.html, eli lisää eka.html:ään [a-elementti](http://htmldog.com/guides/html/beginner/links/), joka vie toka.html:ään. Käytä suhteellisia URL-osoitteita (eli pelkkiä tiedostonimiä, kun tiedostot ovat samassa hakemistossa).

Lisää samalla (toinen) linkki lempparisivustollesi, vaikka galtsuprofiiliisi, heppasivulle tai blogiisi. Jotta linkki on kiinnostava, sen on syytä viedä johonkin itse tuottamaasi sisältöön, tai vaihtoehtoisesti vaikeasti löydettävällä esoteeriselle herkkusivustolle.

> voit myös antaa tiedostoille merkitykselliset nimet eka/toka sijaan.

# 21 [html-kuvat]

Kopioi/siirrä eka.html:n viittaama kuva (internetistä) paikalliseen public_html -hakemistoosi, alihakemistoon nimeltä kuvat. Vaihda html-koodin kuva viittaamaan paikalliseen kopioon. Tarkista että toimii. Helpoin tapa ladata kamaa internetistä kun tiedät URLin, on päätteessä wget tai curl.

# 22 [html-table]

Lisää vielä toka.html:ään taulukko (table), jossa luettelet listaamiesi kissojen/robottien/eläinten/figuurien ominaisuudet: pituus, paino, väri, erikoisase, millaista ääntä pitää, odotettu elinikä, vaarallinen kyllä/ei, elinympäristö (aavikko, metsä, suo, kaupunki), karvaisuusaste jne.

Taulukot ovat hyödyllisiä taulukoitavalle datalle. Ne eivät ole hyödyllisiä ulkoasun asemointiin. Taulukkodatan tunnistaa siitä, että kullekin sarakkeelle (ja riville) keksii otsakkeen. Tässä otsakkeet ovat yllä luetellut roboeläin-ominaisuudet. Laita otsakkeet th-elementteihin.

# 23 [html-nav]

Lisää eka.html:n alkuun (body-elementin ensimmäiseksi sisällöksi) nav-elementti ("navigaatiopalkki"), ja sen sisällöksi linkit (a-elementit) sivuston muille sivuille (eka.html, toka.html). Eli näin:

```html
<nav>
  <a ...>Eka sivu</a>
  <a ...>Toka sivu</a>
</nav>
```

Lisää myös nav-elementille css-tyylit niin, että nav-elementillä on hieman tummempi tausta (kuin body-elementillä) ja hieman [paddingia](http://htmldog.com/guides/css/beginner/margins/), jotta tummennetun taustan reuna on sopusuhtainen. Bonus: poista nav-elementiltä marginaalit niin, että se alkaa heti sivun vasemmasta yläreunasta.

Lisää navigaatipalkki myös toka.html -sivulle. Voit halutessa helpottaa työtä seuraamalla [HTTP-SSI](#http-ssi) -tehtävän ohjeita.

Ps. jos tarkistat tämän tehtävän jälkeen [HTML5 outlinerilla](http://gsnedders.html5.org/outliner/) otsikkorakenteen, on ilmestynyt mystinen untitled section. Mistä on kyse?

# 24 [css-nav]

Lopuksi viimeistelemme tekemäsi navigaatiolinkit. Peruskäyttöliittymäopit sanoo, että valitun (nykyisen) sivun navigaatiolinkin tulee olla korostettu, jotta sivuston vierailija tietää missä on.

Jos nav-elementti olisi kopioituna kaikille sivuston sivuille (eikä eriytettynä nav.html:ään), korostuksen voisi lisätä helpommin mutta työläämmin jokaiselle sivulle erikseen. Korostuksen voisi tehdä myös SSI-komennoilla, muttei järkevästi, koska SSI sisältää ainoastaan ehtolauseen (if), ei toistolausetta (for).

Teemme ovelan [CSS-tempun](http://www.mstudiostalk.com/2008/03/11/pure-css-to-display-the-active-page-in-the-navigation/). Alla muokattuna siten, että nav-alkuiset id:t on korvattu classeilla.

1. Lisää jokaisen sivun (eka.html, toka.html) body-elementtiin id-attribuutti, jossa sivun nimi: `<body id="eka">`

2. Lisää sitten molempien sivujen navigaatiopalkin jokaiseen a-elementtiin class-attribuutti samalla nimellä  ("eka", "toka").

3. Lopuksi lisää tyylit.css:ään CSS-valitsimet, jotka täsmäävät kaikkiin (a-)elementteihin, joiden class-attribuutti on sama kuin body-elementin id-attribuutti

    ```css
    #eka .eka, ... {
      ... (tähän niitä korostuksia, ainakin lihavointi)
    }
    ```

Nyt uuden sivun lisäys (kolmas.html, …) on helpohkoa, mutta sivun lisäämisen nav.html:ään lisäksi vaatii yllä tehdyt kolme erillistä muokkausta sekä jokaisen sivun navigaatiopalkin päivittämistä.

# 25 [javascript-nav]

Käyttöliittymäopit sanovat myös, että valittu navigaatiolinkki ei saa olla linkki. Tämä ei ole yhtä vakavaa kuin valitun korostus, joten teemme linkin poiston läpällä JavaScriptillä. Tällöin se ei toimi esim. vanhoissa mobiiliselaimessa, joissa JavaScriptiä ei ole.

Kopioi seuraava valmis+toimiva JavaScript-koodi sivustollesi [sinne minne se kuuluu](http://stackoverflow.com/questions/196702/where-to-place-javascript-in-a-html-file). Omaan .js-tiedostoon laittaminen on suositeltavaa.

```javascript
document.addEventListener("DOMContentLoaded", function() {

  // dokumentin KAIKKI a-elementit
  linkit = document.getElementsByTagName("a");

  for (var a = 0; a < linkit.length; a++) {
    if (document.location.href.match(linkit[a].href)) {

      // a-elementti ilman href-attribuuttia on validi
      linkit[a].removeAttribute("href");
    }
  }
}, false);
```

Testaa että toimii. Tarkista myös Chromen web inspectorin/Firefoxin Firebugin console-välilehdeltä, ettei tule JavaScript-virheitä!

> Bonus: jos innostuit, vaihda valitun navigaatiolinkin korostus (tehtävä [css-nav]) JavaScriptin hoidettavaksi. Helppo lisätä yllä olevaan koodiin!

*Oikeasti sivustoja (ainakin isompia) tehdään template-pohjaisilla sisällönhallintajärjestelmillä (CMS), kuten [Wordpress](http://en.wikipedia.org/wiki/WordPress). Tällöin valittujen linkkien korostuksesta ja muista tärkeistä mutta pienistä asioista ei tarvitse itse huolehtia. Yliopisto tarjoaa kaikille (myös opiskelijoille) Wordpress-pohjaisen blogijärjestelmän: http://blogs.helsinki.fi.*

# 26 [html-video]

Lisää sivustoosi [HTML5 video-elementti](http://en.wikipedia.org/wiki/HTML5_video). Linkistä löytyy suora esimerkki. Laita video-elementtiin kontrollit, jotta voit play/pause/fullscreen.

Voit tuottaa videotiedoston itse tai etsiä internetistä. Esim. YouTubesta saa kopioitua videoita puolistandardissa [webm-muodossa](http://en.wikipedia.org/wiki/WebM) asentamalla selaimeen esim. YouTube Video Download -lisäosan. Videoiden latailu ei välttämättä ole YouTube käyttöehtojen mukaista toimintaa.

Videon julkaisuun pätee sama juttu kuin kuvien julkaisuun, eli sinulla täytyy olla julkaisulupa. Kyllä, verkkosivun tekeminen internetiin on julkaisemista. Tervetuloa yliopistoon!

Kun ihmettelet miksei video toimi selaimessa, tarkista [eri selainten formaattituki](http://en.wikipedia.org/wiki/HTML5_video#Browser_support). Laitoksen Chromiumissa ja Firefoxissa toimii webm.

BOOM. Alla ylimääräistä pohdintaa videon tuottamisesta.

Noniin! Jos innostuit (JA KUKA EI OIS INNOSTUNUT???), tässä ehdotuksia oman videon tuottamiseen. Ubuntulla kaikki vaihtoehdot tuottaa ogv-videoita, jotka toimivat Chromessa ja Firefoxissa.

1. Videokamera ja editointiohjelma

    1. Ubuntu: PiTiVi
    2. OS X: iMovie
    3. Windows Live Movie Maker

2. Web-kamera, tallenna video esim.

    1. Ubuntu: Cheese
    2. OS X: Photo Booth
    3. Windows: jotain tulee varmaan mukana?

3. Screencast, eli tallenna tietokoneen "näytön" tapahtumia

    1. Ubuntu: [recordmydesktop](http://www.howtogeek.com/howto/24742/record-screen-activity-in-ubuntu-with-recordmydesktop/) (laitoksella valmiina terminaalissa)
    2. OS X: [QuickTime Player](http://www.makeuseof.com/tag/quick-screencasting-using-quicktime-x-in-mac-snow-leopard/)
    3. Windows: ehkä ilmainen & vapaa [CamStudio](http://camstudio.org/)?

Tarjoa videosi ainakin mp4- ja ogv/webm-muodoissa, niin ]toimii lähes kaikissa selaimissa](http://en.wikipedia.org/wiki/HTML5_video#Browser_support). [FFmpeg](http://ffmpeg.org/ffmpeg.html) ja [MEncoder](http://www.mplayerhq.hu/DOCS/HTML/en/mencoder.html) hoitaa formaattimuunnokset (varauksin). Esim:

1. mp4→ogv: `ffmpeg -i in.mp4 -acodec libvorbis out.ogv`

    Oletuksena ffmpeg tekee surkeaa laatua videon bittinopeutena 200 k/s. Haluat ehkä määritellä bittinopeudet (lähdevideon mukaan), esim: -vb 2000k -ab 200k

2. ogv→mp4: `mencoder in.ogv -of lavf -lavfopts format=mp4 -ovc x264 -oac faac -o out.mp4`

    (mencoder osaa vähemmän kohdeformaatteja)

3. →webm: `ffmpeg -i in.xxx out.webm`

    Surkea oletuslaatu & bittinopeusjutut pätee yhä.

FFmpeg ja MEncoder osaavat myös kaiken mahdollisen muun videoiden prosessointiin liittyvän. Hyödyllisiä tässäkin tehtävässä on videotiedoston resoluution ja/tai bittinopeuden muuttaminen (yleensä pienentäminen). Ks. vaikkapa [tutoriaali aloittelijoille](http://keycorner.org/pub/text/doc/ffmpeg-tutorial.htm).

### Graafinen videon pakkaus/muunnos?

- Windows? [Miro VideoConverter](http://www.mirovideoconverter.com/).
- OS X? [MPEG Streamclip](http://www.squared5.com/), [ffmpegX](http://www.ffmpegx.com/) tai [Miro](http://www.mirovideoconverter.com/).
- Ubuntu? [Transmageddon](http://www.linuxrising.org/).

Ps. DVD:n rippaukseen HandBrake!

Tehtävät loppui. Ennen kuin merkkaat tehtävät:

1. [Tarkista sisennys](http://en.wikipedia.org/wiki/Indent_style). Tietojenkäsittelijä sisentää aina kaiken piste.
2. [Validoi sivusi](http://html5.validator.nu/). Ponit eivät hyväksy epävalidia koodia.
3. Tarkista käyttämiesi kuvien / videoiden **julkaisuluvat**!
    (Google image search ei ole lähde)
4. Myös [otsikkorakenne](http://gsnedders.html5.org/outliner/) kannattaa tarkistaa. KIITOS!

# Korvaavat tehtävät

**Seuraavilla tehtävillä voit korvata jonkin toisen tämän viikon tehtävän, tehtäviä ei lasketa kurssin viikottaiseen  maksimipistemäärään. Tekemällä molemmat tehtävät voit siis korvata kaksi muuta tehtävää.**

** LapioStatsissa maksimi näkyy 28na, joten voit tehdä kaikki tehtävät, ja siten korvata myös muilta viikoilta tehtäviä. **

# 27 [http-ssi]

Seuraavaksi haluamme navigointilinkit myös toka.html:ään, mutta! Ei oo mitään järkeä ylläpitää samaa sisältöä usealla sivulla. Kun lisäät uuden sivun sivustoon (kolmas.html), joudut päivittämään kaikki vanhat sivut. Sivun lisäyksen kuuluu olla [O(1), ei O(n)](http://rob-bell.net/2009/06/a-beginners-guide-to-big-o-notation/).

Teemme tempun. Siirrä nav-elementti (sisältöineen) uuteen tiedostoon nav.html. Lisää eka.html:ään kohtaan, jossa nav-elementti oli, seuraava rivi:

`<!--#include virtual="nav.html"-->`

Kaikille sivuille joilla käytät [SSI #include](http://en.wikipedia.org/wiki/Server_Side_Includes) -komentoa (eka.html, toka.html, kolmas.html …), pitää lisätä *suoritusoikeus* sinulle:

`chmod u+x eka.html`

Lisää include-komento ja x-oikeudet myös toka.html:lle sekä mahdollisille muille sivustosi sivuille.

> Jos ei toimi, jatka seuraavasti:
> &nbsp;

>   1. Vaihda {eka,toka,…}.html tiedostopäätteeksi .shtml. Toimiiko?

>   2. Jos ei toimi, lisää hakemistoon tiedosto .htaccess sisällöllä:

>       `AddHandler server-parsed .shtml`

>   3. Jos ei edelleenkään toimi, tarkista x-oikeudet ja raportoi ohjaajalle.

*`<!-- normaalisti tämä on HTML-kommentti, jota selain ei renderöi näkyviin -->`, mutta www-palvelin tulkitsee #-alkuiset kommentit SSI-komennoiksi, jos html-tiedostolla on suoritusoikeus (u+x). Tästä seuraa, että SSI-komennot toimivat vain www-palvelimen kautta; jos avaat html-tiedoston suoraan selaimeen (tiedostojärjestelmästä), SSI ei toimi.*

# 28 [http-telnet]

Hupitehtävä: lataa eka.html laitoksen internetistä telnet-ohjelmalla.

Komenna seuraava päätteessä. Pitää olla nopea, tai laitoksen www-palvelin katkaisee yhteyden, joten copy-pastea telnet-komennon jälkeen syötettävät kaksi riviä tekstieditoriin, korvaa tunnus ja kopioi leikepöydälle. Tilaisuuden tullen pastea päätteeseen!

```
telnet cs.helsinki.fi 80
GET /u/tunnus/eka.html HTTP/1.1
Host: www.cs.helsinki.fi
(2x enter)
```

Siistiäkö? No on! Näin www-selain hakee sivut. Nyt voit tehdä oman www-selaimen!

Ps. oikeasti jos haluat hakea http-sivuja komentorivillä, käytä [curlia](http://curl.haxx.se/) tai [wgetiä](http://www.gnu.org/software/wget/).
