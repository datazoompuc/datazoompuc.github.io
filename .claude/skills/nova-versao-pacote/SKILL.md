---
name: nova-versao-pacote
description: O que fazer a cada nova versão de um pacote R do Data Zoom (datazoom.saude, datazoom.amazonia, datazoom.social) aceita no CRAN — atualizar o CITATION.cff, gerar de novo o manual online (pkgdown) e atualizar a versão e a data no site datazoom.com.br (fichas JSON-LD, llms.txt, llms-full.txt, ecossistema e guia do saude). Use sempre que uma versão nova de um desses pacotes for publicada no CRAN.
---

# Nova versão de um pacote R do Data Zoom

Este roteiro vale para **datazoom.saude**, **datazoom.amazonia** e **datazoom.social**, e começa **depois que o CRAN publicar a versão nova**. O pacote Stata não está no CRAN e fica de fora.

São duas partes, cada uma com um PR:

1. **Repositório do pacote:** atualizar o `CITATION.cff` e gerar de novo o manual online.
2. **Este repositório (site):** atualizar a versão e a data nas páginas e nos arquivos lidos por buscadores e assistentes de IA.

Nenhuma das duas partes altera funções do pacote.

## Antes de começar: versão e data oficiais

Use a versão e a data de publicação que o **CRAN** mostra, não as do `DESCRIPTION` da branch principal, que costuma estar numa versão de desenvolvimento (por exemplo, `0.1.1.9000`).

```r
db <- tools::CRAN_package_db()
db[db$Package == "datazoom.saude", c("Package", "Version", "Date/Publication")]
```

Ou abra `https://cran.r-project.org/package=<pacote>` e veja os campos **Version** e **Published**.

Nos passos abaixo, `X.Y.Z` é a versão nova, `AAAA-MM-DD` é a data de publicação no CRAN e `A.B.C` é a versão anterior.

| Pacote | Branch principal | Manual online |
|---|---|---|
| datazoom.saude | `main` | https://datazoom.com.br/datazoom.saude/ |
| datazoom.amazonia | `master` | https://datazoom.com.br/datazoom.amazonia/ |
| datazoom.social | `master` | https://datazoom.com.br/datazoom.social/ |

## Parte 1: repositório do pacote

Numa branch nova, criada a partir da branch principal atualizada:

1. **`CITATION.cff`:** trocar `version: "A.B.C"` por `version: "X.Y.Z"` e `date-released` por `"AAAA-MM-DD"`. O `inst/CITATION` usa `meta$Version` e não precisa de ajuste.
2. **`NEWS.md`:** conferir se a seção da versão lançada tem um título no formato `# <pacote> X.Y.Z`. O pkgdown usa esses títulos para separar as versões na página de novidades.
3. **Gerar o manual de novo**, no RStudio, com o projeto do pacote aberto:

   ```r
   pkgdown::build_site(examples = FALSE)
   ```

   O `examples = FALSE` evita rodar os exemplos das funções, que baixariam dados das fontes.
4. **Conferir a pasta `docs/` antes do commit:**
   - **Todos:** o `docs/sitemap.xml` deve usar endereços completos (`https://datazoom.com.br/<pacote>/...`). Se aparecerem endereços relativos, confira o campo `url:` do `_pkgdown.yml`.
   - **Todos:** a home do manual (`docs/index.html`) deve mostrar a versão `X.Y.Z` ou a de desenvolvimento correspondente.
   - **datazoom.saude:** o arquivo vazio `docs/.nojekyll` precisa continuar existindo. Sem ele, o GitHub Pages não publica o manual, porque lê a citação BibTeX da página de autores como código do Jekyll (datazoom.saude#93).
   - **datazoom.amazonia:** a página de `load_ips()` precisa se chamar `docs/reference/load_ips.html`, em minúsculas. Se o pkgdown gerar `load_IPS.html`, renomeie o arquivo, porque o índice e o sitemap usam o nome em minúsculas e o GitHub Pages diferencia os dois (datazoom.amazonia#392).
5. Abrir o PR com o `CITATION.cff`, o `NEWS.md` (se mudou) e a pasta `docs/`.
6. **Depois do merge:** abrir o manual online e conferir se a versão nova aparece. A publicação leva alguns minutos.

## Parte 2: site datazoom.com.br (este repositório)

Numa branch nova, criada a partir da `main` atualizada.

### Arquivos com a versão e a data

| Arquivo | O que trocar |
|---|---|
| `_includes/jsonld/software-<pacote>.jsonld` | `"softwareVersion": "X.Y.Z"` e `"datePublished": "AAAA-MM-DD"` |
| `llms.txt` | a frase "The R packages are on CRAN...", com versão e data (`X.Y.Z (AAAA-MM-DD)`) |
| `llms-full.txt` | a linha do pacote na tabela do início (`CRAN X.Y.Z (AAAA-MM-DD)`) e os títulos que citam a versão, como "Function signatures (CRAN X.Y.Z)" e "Functions by theme (exported in release X.Y.Z)" |
| `pt/ecossistema.md` e `en/ecosystem.md` | a linha do pacote na tabela (`CRAN X.Y.Z (mês/ano)`) e a data no título da coluna "Situação" / "Status" |
| **Só datazoom.saude:** `pt/dz_saude/guia.md` e `en/dz_saude/guide.md` | a frase com a versão no CRAN, a "Última atualização" / "Last updated", a seção que compara a versão do CRAN com a de desenvolvimento e o campo `note = {R package version X.Y.Z}` da citação BibTeX |

### Conteúdo que pode ter mudado

A troca do número não basta quando a versão nova muda funções. Leia o `NEWS.md` da versão e, se for o caso, atualize também:

- a lista de funções e argumentos do pacote no `llms-full.txt`;
- as perguntas frequentes em `_data/package_faqs.yml`;
- o arquivo de uso do pacote em `skills/<pacote>/SKILL.txt`, publicado em `https://datazoom.com.br/skills/<pacote>/SKILL.md`;
- no datazoom.saude, os exemplos e a comparação entre versões do guia, nas duas línguas.

### Conferência antes do PR

```bash
# 1. Nenhum resto da versão anterior (troque A.B.C; o resultado deve ficar vazio
#    ou mostrar só menções históricas intencionais)
grep -rn 'A\.B\.C' --exclude-dir=.git --exclude-dir=_site --exclude-dir=assets .

# 2. As fichas JSON-LD continuam sendo JSON válido
python -c "import json,glob; [json.load(open(f, encoding='utf-8')) for f in glob.glob('_includes/jsonld/*.jsonld')]; print('JSON-LD ok')"
```

Atenção: datazoom.saude e datazoom.social podem estar na mesma versão (hoje, ambos na 0.1.1). Ao trocar o número de um, confira a linha antes de substituir, para não mudar o do outro.

### Depois do merge

- [ ] `https://datazoom.com.br/llms.txt` mostra a versão nova.
- [ ] `https://datazoom.com.br/pt/ecossistema/` mostra a versão nova na tabela.
- [ ] Opcional: validar a página do pacote (por exemplo, `https://datazoom.com.br/pt/dz_saude/`) em https://validator.schema.org/ e conferir o `softwareVersion`.
