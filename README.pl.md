# Deskryptory Biblioteki Narodowej (DBN) dla DSpace 10

[English](README.md)

Dodatek do DSpace 10, który w formularzu wprowadzania pozycji podpowiada
**Deskryptory Biblioteki Narodowej** (DBN), czyli hasła przedmiotowe katalogu
Biblioteki Narodowej i większości polskich katalogów bibliotecznych. Dzięki
temu repozytorium opisuje prace tym samym słownikiem co katalog biblioteki.
Słowa kluczowe podawane przez autorów zostają osobnym, dowolnym polem.

- **Cały DBN:** ok. 103 000 deskryptorów tematycznych, formy/gatunku
  i chronologicznych, pobranych z [data.bn.org.pl](https://data.bn.org.pl/)
  (licencja danych CC0 1.0). Deskryptory geograficzne (ok. 68 000) można
  dołączyć, budując listę samodzielnie (niżej).
- **Najlepsze dopasowania na początku listy:** najpierw hasło równe
  wpisanemu tekstowi, potem hasła, które się od niego zaczynają, potem hasła,
  w których każde wpisane słowo zaczyna któreś słowo hasła (w dowolnej
  kolejności: *kryzysowe zarządzanie* znajduje *Zarządzanie kryzysowe*), a na
  końcu hasła, które wpisany tekst zawierają. Dalej idą trafienia w innych
  formach hasła (odsyłaczach „zob.”): *Absorbcja* znajduje *Absorpcja*,
  *Bezpieczeństwo pożarowe* znajduje *Ochrona przeciwpożarowa*. Wielkość liter
  i polskie znaki nie mają znaczenia (*pozar* znajduje *Pożar*).
- **Szybko:** lista jest trzymana w pamięci (ok. 100 MB). Wczytuje się przy
  pierwszym wyszukiwaniu po starcie, w ok. sekundę, a potem jedno
  wyszukiwanie trwa kilka setnych sekundy. Wbudowane słowniki XML DSpace
  podają trafienia w kolejności pliku i przy każdym wyszukiwaniu czytają plik
  od nowa (dla tej listy ok. 0,4 s).
- **Bez zmian w bazie i interfejsach:** pole `dc.subject.dbn` przechowuje samo
  hasło, bez klucza. Filtr *Temat* (*Subject*), przeglądanie według tematu
  i OAI-PMH (`oai_dc`, jako `dc:subject`) obejmują w standardowej konfiguracji
  `dc.subject.*`, więc deskryptory są wyszukiwane tak jak słowa kluczowe.
  Reindeks nie jest potrzebny.

W [dspace-iplweb](https://github.com/iplweb/dspace-iplweb) (dystrybucja
DSpace w Dockerze) dodatek jest wbudowany: wystarczy `SUBJECT_DBN=true`
w `.env`. Ta instrukcja dotyczy instalacji DSpace 10 zbudowanej ze źródeł.

## Instalacja

Oznaczenia: `[dspace-source]` to katalog ze źródłami DSpace, a `[dspace]` to
katalog instalacji (np. `/dspace`).

1. **Kod.** Skopiuj katalog `src/main/java/pl` do
   `[dspace-source]/dspace/modules/additions/src/main/java/`, tak aby pliki
   leżały w `.../additions/src/main/java/pl/iplweb/dspace/authority/`.
   Zbuduj i zainstaluj DSpace jak po każdej zmianie w `additions`:

       cd [dspace-source] && mvn package
       cd dspace/target/dspace-installer && ant update

2. **Lista deskryptorów.** Skopiuj `config/dbn/dbn.tsv` do
   `[dspace]/config/dbn/dbn.tsv`. Inne miejsce wskażesz kluczem
   `iplweb.dbn.file`.

3. **Konfiguracja.** Dopisz do `[dspace]/config/local.cfg` zawartość pliku
   `config/local.cfg.dbn`:

       plugin.named.org.dspace.content.authority.ChoiceAuthority = pl.iplweb.dspace.authority.DbnAuthority = dbn

4. **Pole w rejestrze metadanych** (jednorazowo):

       [dspace]/bin/dspace registry-loader -metadata config/registries/dbn-types.xml

   Możesz też dodać pole `dc.subject.dbn` w interfejsie: *Rejestry → Metadane
   → dc*.

5. **Pole w formularzu.** W `[dspace]/config/submission-forms.xml` wstaw
   wiersz z pliku `config/submission-forms-field.xml`, np. zaraz po wierszu
   `dc.subject` w formularzach `traditionalpagetwo`
   i `openairePublicationPagetwoForm`. `<vocabulary closed="true">dbn</vocabulary>`
   sprawia, że pole przyjmuje tylko hasła z listy. Bez `closed="true"` można
   wpisać też inne hasła.

6. **Polskie etykiety w dspace-angular** (opcjonalnie): dopisz dwa wiersze
   z `config/i18n-pl.json5` do `src/assets/i18n/pl.json5` (albo do
   tłumaczeń swojego motywu) i zbuduj interfejs.

7. Uruchom ponownie backend (Tomcat albo `server-boot.jar`).

**Sprawdzenie:**
`https://<repozytorium>/server/api/submission/vocabularies/dbn/entries?filter=pożar`
zwraca deskryptory, na początku *Pożar* i *Pożarnictwo*. W formularzu nowej
pozycji pole *Deskryptory Biblioteki Narodowej* podpowiada hasła podczas
pisania. W logu backendu pojawia się wpis
`DBN descriptors: 103428 from …/dbn.tsv in … ms`.

**Strona pozycji.** Standardowa strona pozycji w dspace-angular pokazuje
`dc.subject.dbn` w pełnym rekordzie. Żeby deskryptory były widoczne na
skróconej stronie, dodaj pole do szablonu strony pozycji swojego motywu
(`ds-generic-item-page-field` z `[fields]="['dc.subject.dbn']"`).

## Odświeżanie listy

Biblioteka Narodowa codziennie uzupełnia swoje rekordy, ale odświeżanie listy
kilka razy w roku w zupełności wystarczy:

    scripts/dbn-vocabulary.py harvest       # ok. pół godziny, można przerwać i wznowić
    scripts/dbn-vocabulary.py build -o [dspace]/config/dbn/dbn.tsv

Skrypt potrzebuje tylko Pythona 3, bez dodatkowych bibliotek. Pobiera dane
przez API data.bn.org.pl i trzyma je w `~/.cache/dbn` (usuń ten katalog, aby
pobrać wszystko od nowa). Działający backend wczytuje zmieniony plik przy
następnym wyszukiwaniu. Z deskryptorami geograficznymi:
`harvest --kinds unknown,geography`, potem `build --kinds unknown,geography`.
Pamięć i czas wyszukiwania rosną wtedy mniej więcej dwukrotnie.

Hasło, które BN zmieniła, zostaje w dawnej postaci w pozycjach opisanych
wcześniej, a nowa postać pojawia się na liście.

## Format listy

Plik tekstowy UTF-8, jeden deskryptor w wierszu, pola rozdzielone tabulatorem:
numer rekordu wzorcowego BN (np. `a0000003575888`), hasło, dziedzina DBN, a po
nich dowolnie wiele innych form hasła. Wiersze zaczynające się od `#` to
komentarze. Własną listę w tym samym formacie też można podpiąć.

## Licencja

Kod: BSD-3-Clause ([LICENSE](LICENSE)). Dane w `config/dbn/dbn.tsv`:
Biblioteka Narodowa, CC0 1.0 (<https://data.bn.org.pl/databases>).

Autor: [IPLweb](https://dspace.iplweb.pl). Wdrożenia i opieka nad
repozytoriami DSpace.
