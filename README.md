# VigiTrop

**Observatório aberto de doenças tropicais negligenciadas no Brasil.** Mostra casos, incidência e tendência de 9 doenças notificadas ao SINAN desde 2007, por estado, município, sexo, idade e raça/cor. Os dados são atualizados todo mês.

**App:** [vigitrop.unifesp.br](https://vigitrop.unifesp.br), hospedado pelo Departamento de Medicina Preventiva da UNIFESP.

Apresentado na Reunião Anual da RBras (Região Brasileira da Sociedade Internacional de Biometria).

[English summary](#english-summary)

## Doenças

Dengue, febre chikungunya, doença de Chagas aguda, esquistossomose, hanseníase, leishmaniose visceral, leishmaniose tegumentar americana, envenenamento por picada de cobra e raiva humana.

## O que o app mostra

- **Mapas:** incidência ou casos por UF e por município, com o ranking ao lado e busca por município.
- **Série temporal:** anual, mensal ou semanal, com filtro por UF, sexo, faixa etária e raça/cor.
- **Pirâmide etária:** casos ou incidência específica por faixa etária e sexo.
- **Sexo e raça/cor:** a distribuição dos casos ao longo dos anos.
- **UFs por ano:** mapa de calor com todas as UFs e anos na mesma escala.
- **Tendência:** a variação anual da incidência (APC e AAPC) pelo método do Joinpoint (NCI).

## Dados e método

- **Fontes:** os microdados do SINAN (DataSUS) são baixados com o [PySUS](https://github.com/AlertaDengue/PySUS). A população vem da projeção do IBGE (revisão 2024) e, nos municípios, dos Censos e das estimativas do IBGE.
- **Definições de caso:** seguem os indicadores do Ministério da Saúde. Por exemplo, a hanseníase conta só os casos novos, e a dengue conta os casos prováveis. Cada definição é uma expressão SQL em [`pipeline/config/doencas.yaml`](pipeline/config/doencas.yaml). A pesquisa por trás de cada uma está em [`docs/investigacao_definicoes.md`](docs/investigacao_definicoes.md).
- **Validação:** o pipeline refaz a Tabela 1 do TCC que originou o projeto. Nos arquivos que o DataSUS não revisou desde então, a incidência bate exatamente.
- **Atualização:** todo dia 3, um [workflow do GitHub Actions](.github/workflows/atualizar_dados.yml) roda o pipeline e publica os dados prontos como [release](https://github.com/gabrielgraciano/VigiTrop/releases). O servidor da UNIFESP baixa a release mais recente.
- **Privacidade:** o app e as releases têm só contagens agregadas. Nenhum registro individual é publicado.

## Como rodar

Precisa de Docker. O jeito mais rápido usa os dados prontos da última release:

```bash
mkdir -p data
curl -fsSL https://github.com/gabrielgraciano/VigiTrop/releases/latest/download/gold.tar.gz | tar -xz -C data
docker compose up -d --build app            # app em http://localhost:3838
```

Para gerar os dados do zero, rode o pipeline antes de subir o app:

```bash
docker compose build pipeline
docker compose run --rm pipeline executar   # baixa e prepara os dados em data/ (~0,8 GB na 1ª vez)
```

```mermaid
graph LR;
    SINAN["SINAN (DataSUS), via PySUS"]-->Pipeline["Pipeline Python + DuckDB"];
    IBGE["População (IBGE)"]-->Pipeline;
    Pipeline-->Gold["Parquet agregados (release mensal)"];
    Gold-->App["App R/Shiny"];
```

## Estrutura do repositório

| Pasta | O que tem |
|---|---|
| [`pipeline/`](pipeline/README.md) | Coleta e preparo dos dados (Python, DuckDB, testes). |
| `shiny/` | O app. Os cálculos ficam em `shiny/dados.R`. |
| `docs/` | [Deploy na VM](docs/deploy_vm.md), [pesquisa das definições de caso](docs/investigacao_definicoes.md) e o [método original do TCC](docs/metodo_tcc_2024.md). |
| `scripts/` | Atualização mensal dos dados no servidor. |
| `Dicionarios/` | Dicionários de dados do SINAN usados no projeto. |
| [`BACKLOG.md`](BACKLOG.md) | Decisões tomadas e questões em aberto. |

## Origem

O VigiTrop nasceu como Trabalho de Conclusão de Curso em Biomedicina na UNIFESP (2024), de Gabriel Graciano Dias, com orientação da Prof.ª Dra. Camila Bertini Martins, coorientação da Prof.ª Dra. Thaís Cláudia Roma de Oliveira Konstantyner e apoio técnico da Dra. Alessandra A. S. Menezes. Em 2026, o pipeline e o app foram reescritos para serem reproduzíveis e se atualizarem sozinhos.

## Licença e contato

Código sob a [licença MIT](LICENSE). Sugestões e erros: abra uma [issue](https://github.com/gabrielgraciano/VigiTrop/issues) ou escreva para gabriel.graciano@unifesp.br.

## English summary

VigiTrop is an open-source observatory for 9 neglected tropical diseases in Brazil: dengue, chikungunya, acute Chagas disease, schistosomiasis, leprosy, visceral and cutaneous leishmaniasis, snakebite envenoming and human rabies. It turns the national notifiable disease records (SINAN, 2007 onward) into maps, time series, age pyramids and joinpoint trend analyses. You can break each disease down by state, municipality, sex, age and race. Case definitions follow the Brazilian Ministry of Health indicators. A GitHub Actions workflow rebuilds the data every month and publishes it as a release. The app runs at [vigitrop.unifesp.br](https://vigitrop.unifesp.br), hosted by the Department of Preventive Medicine at the Federal University of São Paulo (UNIFESP). The project was presented at the annual meeting of RBras, the Brazilian Region of the International Biometric Society. The stack is a Python + DuckDB pipeline, an R/Shiny app and Docker, and the code is under the MIT license.
