# National Library of Poland descriptors (DBN) for DSpace 10

[Polski](README.pl.md)

An add-on for DSpace 10 that suggests the **descriptors of the National Library
of Poland** (Deskryptory Biblioteki Narodowej, DBN), the subject headings of
the BN catalogue and of most Polish library catalogues, in the submission
form. A repository then describes works with the same vocabulary as its
library's catalogue; the authors' free keywords stay a field of their own.

- **The whole DBN:** about 103 000 subject, form/genre and chronological
  descriptors from [data.bn.org.pl](https://data.bn.org.pl/) (data licence
  CC0 1.0). The geographic ones (about 68 000) can be added by building the
  list yourself (below).
- **Best match first:** the heading equal to what was typed, then headings
  starting with it, headings with a word starting with every typed word (any
  order), headings containing it; then the same for the other forms of a
  heading ("see" references). Case and Polish letters do not matter.
- **Fast:** the list is kept in memory (about 100 MB), read on the first
  search after a start (about a second), then a few hundredths of a second a
  search. DSpace's XML vocabularies list matches in file order and read the
  file again on every search (about 0.4 s for this list).
- **No change to the database or the interfaces:** `dc.subject.dbn` stores the
  heading, without an authority key; the *Subject* filter, the subject browse
  and OAI-PMH (`oai_dc`, as `dc:subject`) cover `dc.subject.*` in the stock
  configuration. No reindex.

[dspace-iplweb](https://github.com/iplweb/dspace-iplweb) (DSpace in Docker) has
it built in: `SUBJECT_DBN=true` in `.env`. This guide is for a DSpace 10
installation built from source.

## Installation

`[dspace-source]` is the DSpace source tree, `[dspace]` the installation
directory.

1. **Code:** copy `src/main/java/pl` into
   `[dspace-source]/dspace/modules/additions/src/main/java/`, then build and
   install as after any change to `additions`:

       cd [dspace-source] && mvn package
       cd dspace/target/dspace-installer && ant update

2. **The list:** copy `config/dbn/dbn.tsv` to `[dspace]/config/dbn/dbn.tsv`
   (elsewhere: key `iplweb.dbn.file`).
3. **Configuration:** append `config/local.cfg.dbn` to `[dspace]/config/local.cfg`.
4. **Registry field** (once):
   `[dspace]/bin/dspace registry-loader -metadata config/registries/dbn-types.xml`.
5. **Form field:** put the row of `config/submission-forms-field.xml` into
   `[dspace]/config/submission-forms.xml`, e.g. right after the `dc.subject`
   row of `traditionalpagetwo` and `openairePublicationPagetwoForm`.
   `closed="true"` accepts only descriptors from the list.
6. **Polish labels in dspace-angular** (optional): the two lines of
   `config/i18n-pl.json5` in `src/assets/i18n/pl.json5`.
7. Restart the backend.

**Check:** `https://<repository>/server/api/submission/vocabularies/dbn/entries?filter=pożar`
lists descriptors, *Pożar* and *Pożarnictwo* first; the backend log says
`DBN descriptors: 103428 from …/dbn.tsv in … ms`. dspace-angular's simple item
page does not list `dc.subject.dbn` (the full record does): add it to your
theme's item page if wanted.

## Refreshing the list

    scripts/dbn-vocabulary.py harvest       # about half an hour, resumable
    scripts/dbn-vocabulary.py build -o [dspace]/config/dbn/dbn.tsv

Python 3 only, no libraries; kept in `~/.cache/dbn`. A running backend reads a
changed file on the next search. With geographic descriptors:
`--kinds unknown,geography` for both commands.

## Format

UTF-8, one descriptor a line, tab-separated: BN authority record number,
heading, DBN domain, other forms of the heading; `#` starts a comment.

## Licence

Code: BSD-3-Clause ([LICENSE](LICENSE)). Data in `config/dbn/dbn.tsv`: National
Library of Poland, CC0 1.0 (<https://data.bn.org.pl/databases>).

By [IPLweb](https://dspace.iplweb.pl): DSpace repositories, deployed and maintained.
