# AGENTS.md

Furnica 3: rescrierea în Rust a programului „Furnica” (Ant v2.00), executant pentru învățarea
algoritmilor: furnica execută programul elevului pe o tabelă cu litere. Limba proiectului:
română (commituri, comentarii, documentație).

## Comenzi

```sh
cargo test                                   # limbajul, fișierele .ant, tabela, interfața, licențele
cargo clippy --all-targets -- -D warnings    # ca în CI
python3 -m unittest discover -s site/tests   # pagina de prezentare
node --test 'site/tests/*.test.mjs'
FURNICA_SHOTS=docs/assets cargo test site_screenshots    # capturile din README/site
FURNICA_DEMO=<dosar cu voice.json și voice.mp3> cargo test --release demo -- --ignored --nocapture
python3 assets/icon.py                       # iconițele, redesenate după src/ant.rs
```

## Ce trebuie știut

- Codul: `src/lang.rs` (lexer, parser tolerant la erori, compilator), `src/check.rs` (avertismente,
  sugestii), `src/vm.rs` (execuția pe pași), `src/world.rs` (tabela și regulile de împingere),
  `src/antfile.rs` (fișierele `.ant`), `src/table_edit.rs` (editarea tabelei), `src/ant.rs`
  (furnica desenată vectorial), `src/app.rs` (interfața), `src/i18n.rs` (textele RO/RU/EN).
- Compatibilitatea cu programul vechi e regula principală: fișierele `.ant` (formatul descris în
  `src/antfile.rs`, codificările vechi) se deschid neschimbate, iar exemplele originale din
  `examples/` dau exact rezultatul de atunci (`check::tests::original_examples_are_clean`,
  `app::tests::examples_are_clean_and_finish`).
- Deciziile luate unde originalul greșea sau nu era documentat (`E_MARGINE` spre stânga și dreapta
  corectat, `*` pe celula furnicii, furnica rămâne pe loc la eroare) sunt descrise în README;
  nu le schimba fără motiv.
- Programul vechi înțelege doar cuvintele-cheie fără diacritice, tabele de 10 × 10 și blocuri
  neincluse unul în altul.
- Glifele din etichete trebuie să existe în fonturi (egui panichează altfel; testele de UI prind asta).
- `UpgradeCode` din `packaging/windows/furnica.wxs` nu se schimbă niciodată și nu se copiază în
  alt program: după el, o versiune nouă o înlocuiește pe cea veche.
- Build-ul pentru Windows 7 se face fără feature-ul `accessibility` (cere Windows 8+).
- Versiunea e doar în `Cargo.toml` (`packaging/version.sh set <versiune>`); un push pe `main` cu
  o versiune nepublicată face release-ul (`docs/releasing.md`).

## Git

- Commituri în română, propoziții simple.
- `main` e protejat pe GitHub printr-un ruleset („Protect main”): push-ul direct, force-push-ul și
  ștergerea lui sunt respinse (`GH013: Repository rule violations found`). Orice modificare merge
  doar prin PR, de pe un branch separat (`git switch -c <tip>/<nume>`, `gh pr create --base main`).
  Nu împinge direct pe `main` și nu propune `--force`.
