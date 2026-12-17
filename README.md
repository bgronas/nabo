# nabo.bengt.no

Offentlig informasjonsside for naboer rundt utbyggingen i Sandakerveien 121, Nydalen, Oslo. Siden forklarer Rapporteringslogg Nydalen (en Google Apps Script-nettapp) og lenker til skjemaet og den skrivebeskyttede loggen.

Dette er et uformelt nabo-initiativ, ikke en side fra OBOS, Veidekke, Oslo kommune eller bydelen.

- Ren HTML og CSS, ingen build, ingen sporing, ingen eksterne fonter.
- Siden ligger på webhotellet hos Gigahost. GitHub er mellomstasjon: hver push til `main` lastes opp med GitHub Actions over FTPS (`.github/workflows/deploy.yml`).
- Bare endrede filer lastes opp. `README.md`, `CNAME`, `.nojekyll` og `.github/` lastes ikke opp.
- Siden har `noindex` og `robots.txt` som ber søkemotorer la den være.
- Ikke legg inn lenken til regnearket, e-post, telefon, passord eller tokens i dette repoet.

## Publisering

Legges inn under **Settings → Secrets and variables → Actions** i repoet:

| Type | Navn | Innhold |
| --- | --- | --- |
| Secret | `DEPLOY_HOST` | FTP-vertsnavnet, `ftp.bengt.no` |
| Secret | `DEPLOY_USER` | FTP-brukeren |
| Secret | `DEPLOY_PASSWORD` | Passordet til FTP-brukeren |
| Variable | `DEPLOY_PORT` | Valgfri. Standard `21`. |
| Variable | `DEPLOY_REMOTE_DIR` | Valgfri. Standard `/domains/nabo.bengt.no/public_html`. `/` på slutten legges til automatisk. |

Bruk helst en egen FTP-konto som bare har tilgang til `nabo.bengt.no`. Da settes `DEPLOY_REMOTE_DIR` til `/`.

Mangler secrets, hoppes opplastingen over med en advarsel. Workflowen kan også kjøres for hånd under **Actions → Publiser til nabo.bengt.no → Run workflow**.
