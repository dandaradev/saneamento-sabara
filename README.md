# Esgotamento sanitário em Sabará/MG: análise por setor censitário

Trabalho final da disciplina de Ciência de Dados (IFMG – Campus Sabará).
**Grupo:** Bruna G. Ribeiro, Dandara V. Pimenta e Lucas Magalhães.

O notebook reproduz todas as tabelas, testes, figuras e números do artigo *"Inteligência de dados aplicada ao saneamento básico de Sabará/MG"* usando apenas dados públicos do Censo Demográfico 2022 (IBGE).

## Conteúdo

```
notebooks/
  01_saneamento_sabara_reprodutivel.ipynb   análise completa, do download dos dados aos mapas
resultados/                                 saídas geradas pelo notebook (tabelas .csv e figuras .png)
requirements.txt                            bibliotecas necessárias
```

## Como executar

### Opção 1 — Google Colab (recomendado)
1. Abra o [Google Colab](https://colab.research.google.com/) e use *Arquivo → Fazer upload de notebook* para enviar `notebooks/01_saneamento_sabara_reprodutivel.ipynb`, ou abra o arquivo pela aba *GitHub*.
2. Use *Ambiente de execução → Executar tudo*.
3. Ao final, as tabelas e figuras ficam na pasta `resultados/`, e o Colab oferece o download de um `.zip` com tudo.

O Colab já tem todas as bibliotecas necessárias. A execução completa leva de 7 a 10 minutos, quase todo esse tempo gasto na leitura da Parte 1 do Censo, que é um `.xlsx` nacional.

### Opção 2 — Ambiente local
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate   |   Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
cd notebooks
jupyter notebook 01_saneamento_sabara_reprodutivel.ipynb
```
É preciso ter cerca de 2 GB de memória livre e 1 GB de disco para os arquivos do IBGE.

**Versões testadas** (execução completa sem erros em 01/12/2026): Python 3.13.14, pandas 3.1.2, numpy 2.5.5, geopandas 1.2.0, shapely 2.2.0, pyogrio 0.13.0, scipy 1.18.1, matplotlib 3.11.2, openpyxl 3.1.5 e requests 2.34.2. O notebook também roda no Google Colab, com as versões que ele já traz.

## Dados

Os dados **não estão no repositório** porque são grandes (cerca de 330 MB compactados). O notebook baixa tudo automaticamente das fontes oficiais do IBGE para a pasta `dados/` e reaproveita os arquivos se eles já existirem.

| Arquivo | Fonte oficial |
|---|---|
| Agregados por setores censitários – Características dos domicílios, Parte 1 (V00001–V00089), versão de 21/10/2026 | `https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Agregados_por_Setores_Censitarios/Agregados_por_Setor_xlsx/Agregados_por_setores_caracteristicas_domicilio1_BR_20261021.zip` |
| Agregados por setores censitários – Características dos domicílios, Parte 2 (V00090–V00495), versão de 17/04/2025 | `https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Agregados_por_Setores_Censitarios/Agregados_por_Setor_xlsx/Agregados_por_setores_caracteristicas_domicilio2_BR_20250417.zip` |
| Dicionário de dados dos agregados por setores | `https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Agregados_por_Setores_Censitarios/dicionario_de_dados_agregados_por_setores_censitarios_20261113.xlsx` |
| Malha de setores censitários de MG – Censo 2022 | `https://geoftp.ibge.gov.br/organizacao_do_territorio/malhas_territoriais/malhas_de_setores_censitarios__divisoes_intramunicipais/censo_2022/setores/shp/UF/MG_setores_CD2022.zip` |

Se o servidor `geoftp.ibge.gov.br` não responder por HTTPS, o notebook tenta o mesmo endereço por FTP.

**Recorte:** município de Sabará (código IBGE `3156700`), com 307 setores censitários.

## Etapas do notebook

1. Download e extração dos arquivos do IBGE.
2. Filtragem de Sabará pelos 7 primeiros dígitos do código do setor e integração das Partes 1 e 2 (307 setores × 496 colunas).
3. Variáveis de destino do esgoto (V00309–V00316) e três grupos analíticos.
4. Diagnóstico dos valores suprimidos (`X`), mantidos como ausentes, sem troca por zero, e conferência dos totais com V00001.
5. Comparação entre setores completos e incompletos (Mann-Whitney).
6. Distribuição dos destinos do esgoto nos 135 setores completos.
7. Indicador de destinações potencialmente precárias, (V00312 + … + V00316) / V00001 × 100, calculado em 175 setores, com classes por tercis dos valores positivos.
8. Mapa do indicador por setor censitário.
9. Indicador complementar de ausência de canalização interna de água, (V00200 + V00201) / V00001 × 100, calculado em 225 setores, com mapa.
10. Comparação integrada dos dois indicadores (144 setores; correlação de Spearman).
11. Exportação dos resultados.

## Principais resultados

| Resultado | Valor |
|---|---|
| Setores com as 8 categorias de esgoto completas | 135 de 307 (43,97%) |
| Mann-Whitney, nº de domicílios (completos × incompletos) | U = 12641; p = 0,128 |
| Domicílios ligados à rede geral ou pluvial (135 setores completos) | 91,54% |
| Setores com o indicador de destinações precárias | 175 (média de 13,18%; máximo de 97,94%) |
| Classes: Sem registro / Baixa / Intermediária / Alta | 99 / 25 / 25 / 26 |
| Correlação de Spearman entre os dois indicadores (144 setores) | ρ = 0,386 |

## Limitações e ética

- Os valores marcados com `X` são suprimidos pelo IBGE para proteger o sigilo. Eles foram mantidos como ausentes, o que limita os indicadores aos setores com dados disponíveis.
- Os dados são agregados por setor censitário e públicos. Não há dados pessoais nem identificação de domicílios.
- As classes são relativas ao município e servem só para comparação. Não são padrões técnicos de adequação sanitária.

## Uso de ferramentas de IA

Ferramentas de IA generativa foram usadas como apoio na revisão do código, na organização deste notebook e na preparação dos materiais. Todas as etapas, decisões e resultados foram verificados pelo grupo, que executou o notebook do início ao fim com os dados oficiais.
