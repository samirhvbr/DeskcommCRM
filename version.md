# Versões do Deskcomm e deste fork

```json
{
  "forkVersion": "0.3.0",
  "upstreamVersion": "1.174.1",
  "forkRepository": "samirhvbr/DeskcommCRM",
  "upstreamRepository": "melgarafael/DeskcommCRM",
  "upstreamCommit": "07c7ae0f16eb2bfc0818394c2274dba63185d37c",
  "upstreamReleaseCommit": "42d07dd0313f8ed0a8a8016c38f2a14212ba1808",
  "syncedAt": "2026-12-23"
}
```

O primeiro SemVer deste arquivo é a **nossa versão**. O bloco JSON acima é a
fonte única dos números e das referências; o identificador combinado é derivado
por `node scripts/fork-version.mjs`.

- **`upstreamVersion`** identifica a última release do Deskcomm na base importada.
- **`upstreamCommit`** fixa o código importado da `main`, incluindo alterações
  posteriores à release. Esta base está 65 commits depois da tag `v1.174.1`.
- **`forkVersion`** identifica a entrega das nossas modificações sobre essa base.
  A atualização da base também é uma entrega do fork.
- Arquivos locais ainda não commitados são trabalho em andamento e não integram
  a versão publicada. O comando também mostra o commit do checkout e se há
  alterações locais.

As regras e o procedimento de atualização estão em
[docs/fork/README.md](docs/fork/README.md). O conteúdo de cada entrega está no
[changelog do fork](docs/fork/CHANGELOG.md).
