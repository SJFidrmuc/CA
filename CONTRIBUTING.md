# Jak se na CertiFlow pracuje

1. Každá změna vzniká ve vlastní větvi a do `main` se dostane přes pull request, který schvaluje autor projektu.
2. CI (workflow **Kontrola**) hlídá, že v repozitáři nejsou soukromé klíče, soubory PKCS#12, hesla ani tokeny a že jméno autora je vždy „Mgr. Stanislav Jan Fidrmuc“. S kódem v Rustu přibude formát, clippy a testy jako v LogicFlow.
3. **Komentáře v kódu česky i anglicky** jako v LogicFlow: každý komentář má českou část a anglickou část uvozenou `[en]`.
4. Každý PR s viditelnou změnou připíše řádek do `CHANGELOG.md` i `CHANGELOG.en.md` (sekce Nevydáno).
5. **Tajemství nikdy do repozitáře.** Testy používají jen klíče vytvořené za běhu testu a fiktivní údaje (žádná skutečná rodná čísla, IČO osob ani e-maily).
6. Profil certifikátu se mění jen spolu s dokumentem `docs/profily-certifikatu.md` a testy, které profil ověří OpenSSL a pkilint.

**[en]** Every change goes through a pull request approved by the project author. CI checks for secrets and the author's name with the title. Comments are bilingual (Czech, then English after `[en]`). Each visible change adds a line to both changelogs. Secrets are never committed; tests use keys generated at test time and fictitious data. A certificate profile changes only together with `docs/profily-certifikatu.md` and tests checking it with OpenSSL and pkilint.
