Fiz um README bem curtinho e salvei como **`README.md`** na pasta **MVP_2**, do lado do CSV. Pra subir, é o mesmo caminho de antes: **Add file → Upload files**, arrasta o `README.md` e clica em **Commit changes**.

Se preferir criar direto no GitHub, vai em **Add file → Create new file**, coloca o nome `README.md`, cola o texto abaixo e dá Commit:

````markdown
# Amostras do SAML-D · MVP Análise PLD (PUC-Rio)

Amostras do dataset sintético **SAML-D** (Kaggle: `berkanoztas/synthetic-transaction-monitoring-dataset-aml`), usadas para treinar o modelo que classifica remessas de câmbio como normais ou suspeitas de lavagem.

| Arquivo | Linhas | Conteúdo |
|---|---|---|
| `saml_d_internacional.csv` | 18.480 | **Usado no modelo final.** Só transações internacionais (moeda diferente ou banco em outro país): todas as 3.696 lavagens + normais sorteadas (20% de lavagem). |
| `saml_d_amostra.csv` | 49.365 | Primeira versão, com transações domésticas e internacionais (20% de lavagem). Mantida para comparação. |

Alvo: `Is_laundering` (1 = lavagem). Dados sintéticos, sem informação de pessoas reais.

```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/MauriHenrique/saml_d_amostra/main/saml_d_internacional.csv")
```
````
