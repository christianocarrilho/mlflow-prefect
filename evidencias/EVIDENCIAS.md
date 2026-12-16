# Evidências — Laboratório Encontro 06: MLflow e Prefect

**Autor:** Christiano Henrique Carrilho Lopes da Silva\
Código de pessoa: 1691353\
Matrícula: 262987

Execução completa do roteiro *Laboratório Encontro 06 — MLflow e Prefect*, do Passo 1 ao 11, começando de um ambiente vazio (sem `.venv`, `mlflow.db`, `mlartifacts/` e `prefect_home/`).

- **Data:** 15/12/2026, das 20:31 às 20:38
- **Máquina:** macOS, Python 3.12.14, MLflow 3.18.1, Prefect 3.7.6
- **Prints de terminal:** gerados a partir da saída real de cada comando. O texto completo está no `.txt` de mesmo nome em [terminal/](terminal/).
- **Prints de navegador:** feitos com o Playwright (Chromium headless, 1440×900).

## Adaptações em relação ao roteiro

| Item | Roteiro | Executado | Motivo |
|---|---|---|---|
| Porta do MLflow | 5000 | **5050** | O AirPlay Receiver do macOS ocupa a 5000, como o próprio roteiro alerta. A porta foi trocada nos 5 scripts `.py` (`http://127.0.0.1:5050`). |
| Porta do Prefect | 4200 | **4201** | A 4200 está ocupada pelo Prefect de outro trabalho, que roda em Docker. |
| Criação do `.venv` | `python3 -m venv .venv` | `uv venv --seed --python 3.12 .venv` | O `python3` da máquina é o 3.14. O roteiro indica o `uv` com Python 3.12 como alternativa. |

Nos passos abaixo, o **comando do roteiro** aparece exatamente como está no PDF. Quando o comando executado foi diferente, isso aparece logo depois.

---

## Passo 1 — Preparar o ambiente Python

**Objetivo:** criar um `.venv` só para o laboratório, com MLflow, scikit-learn, Pandera e Prefect, e com o `PREFECT_HOME` dentro da pasta do projeto.

**Comando do roteiro (Terminal 1):**
```bash
python3 -m venv .venv
echo 'export PREFECT_HOME="$VIRTUAL_ENV/../prefect_home"' >> .venv/bin/activate
source .venv/bin/activate
pip install -r requirements.txt
mlflow --version
echo $PREFECT_HOME
```

**Executado:** na primeira linha, `uv venv --seed --python 3.12 .venv` (alternativa indicada pelo roteiro).

**Saída esperada:** `mlflow, version 3.18.1` e `.../mlflow-encontro06/.venv/../prefect_home`.

**Resultado:** ✅ igual ao esperado.

![Passo 1 — terminal](terminal/passo01_ambiente.png)

---

## Passo 2 — Subir o MLflow server

**Objetivo:** subir o servidor que guarda runs, métricas e o Model Registry (no SQLite `mlflow.db`) e mostra tudo numa interface web.

**Comando do roteiro (Terminal 1):**
```bash
mlflow server --host 127.0.0.1 --port 5000 --backend-store-uri sqlite:///mlflow.db
```

**Executado:** `mlflow server --host 127.0.0.1 --port 5050 --backend-store-uri sqlite:///mlflow.db`

**Saída esperada:** `Uvicorn running on http://127.0.0.1:5000`. A interface abre em "Welcome to MLflow", só com o experimento Default.

**Resultado:** ✅ `Uvicorn running on http://127.0.0.1:5050`. A interface mostra apenas o experimento Default.

![Passo 2 — terminal](terminal/passo02_mlflow_server.png)

![Passo 2 — tela inicial do MLflow](navegador/passo02_mlflow_home.png)

---

## Passo 3 — Treinar 3 modelos com tracking

**Objetivo:** treinar LogisticRegression, RandomForest e GradientBoosting. Cada execução vira um run pai `pipeline` com um run filho por modelo, guardando parâmetros, métricas (accuracy e f1) e o modelo treinado.

**Comando do roteiro (Terminal 2):**
```bash
python pipeline_ml.py
```

**Saída esperada:** `Treino: 142 amostras | Teste: 36 amostras`, LogisticRegression 1.000, RandomForest 1.000 e GradientBoosting 0.944. O WARNING sobre o formato pickle é esperado.

**Resultado:** ✅ igual ao esperado.

![Passo 3 — terminal](terminal/passo03_pipeline_ml.png)

---

## Passo 4 — Explorar e comparar os runs na interface

**Objetivo:** comparar os 3 modelos lado a lado, com parâmetros e métricas, direto na interface.

**Ações do roteiro:**
1. Experiments › wine-classification › Model training › Runs, e expandir o `pipeline` no `[+]`.
2. Columns: marcar `accuracy` e `f1_score` e desmarcar Dataset, Source e Models.
3. Marcar os 3 filhos e clicar em **Compare**.
4. Recolher **Visualizations** para ver as tabelas.
5. Abrir o run filho **RandomForest**.

**Saída esperada:** o pai sem métricas (`-`); LogisticRegression e RandomForest com 1; GradientBoosting com 0.944. No RandomForest: `n_estimators=100`, `max_depth=5` e `accuracy=1`.

**Resultado:** ✅ igual ao esperado.

![Passo 4 — runs com accuracy e f1_score](navegador/passo04a_runs_accuracy_f1.png)

![Passo 4 — 3 filhos marcados](navegador/passo04b_tres_filhos_marcados.png)

![Passo 4 — Compare: gráfico de coordenadas paralelas](navegador/passo04c_compare_graficos.png)

![Passo 4 — Compare: parâmetros lado a lado](navegador/passo04d_compare_tabelas.png)

![Passo 4 — run filho RandomForest](navegador/passo04e_run_randomforest.png)

---

## Passo 5 — Registrar o melhor modelo com o alias @champion

**Objetivo:** buscar no servidor o run de maior accuracy, registrá-lo no Model Registry como `wine-classifier` e apontar o alias `@champion` para essa versão.

**Comando do roteiro (Terminal 2):**
```bash
python registrar_modelo.py
```

**Saída esperada:** `Melhor run: RandomForest` (ou LogisticRegression, que empata), `Registrado 'wine-classifier' versão 1` e `Alias @champion -> versão 1`. O WARNING `has no artifacts at artifact path 'model'` é inofensivo.

**Resultado:** ✅ melhor run RandomForest, versão 1 com `@champion`.

![Passo 5 — terminal](terminal/passo05_registrar_modelo.png)

![Passo 5 — Model registry: versão 1 com @champion](navegador/passo05_model_registry.png)

---

## Passo 6 — Validar os dados com Pandera

**Objetivo:** validar os dados com um schema antes de treinar. O script roda uma vez com dados corretos e outra com `alcohol = 99`, fora da faixa de 8 a 16.

**Comando do roteiro (Terminal 2):**
```bash
python validar_dados.py
```

**Saída esperada:** `✓ Dados válidos` e `✗ Schema rejeitou os dados (esperado)`, com `failure cases: 99.0`. Na interface aparecem os runs `data-validation` (passed) e `data-validation-failed` (failed).

**Resultado:** ✅ igual ao esperado.

**Observação:** o print do navegador foi feito depois do Passo 7. Por isso aparece também o `RF-autolog` e o rodapé mostra 7 runs, em vez dos 6 citados no roteiro.

![Passo 6 — terminal](terminal/passo06_validar_dados.png)

![Passo 6 — runs com o parâmetro data_validation](navegador/passo06_runs_data_validation.png)

---

## Passo 7 — Autolog

**Objetivo:** mostrar que o `mlflow.sklearn.autolog()` registra sozinho todos os hiperparâmetros, as métricas de treino e o modelo.

**Comando do roteiro (Terminal 2):**
```bash
python autolog_demo.py
```

**Ação do roteiro:** marcar `RF-autolog` e o filho `RandomForest`, clicar em Compare e recolher Visualizations.

**Saída esperada:** `Run 'RF-autolog' concluído...`. No Compare, o RF-autolog mostra todos os parâmetros do RandomForestClassifier e as métricas `training_*`, enquanto `accuracy` e `f1_score` aparecem como NaN no RF-autolog.

**Resultado:** ✅ igual ao esperado.

![Passo 7 — terminal](terminal/passo07_autolog_demo.png)

![Passo 7 — RF-autolog e RandomForest marcados](navegador/passo07a_rf_autolog_e_randomforest_marcados.png)

![Passo 7 — Compare: parâmetros](navegador/passo07b_compare_parametros.png)

![Passo 7 — Compare: métricas](navegador/passo07c_compare_metricas.png)

---

## Passo 8 — Empacotar com MLflow Projects

**Objetivo:** rodar o projeto pelo arquivo `MLproject`, passando parâmetros com `-P`.

**Comando do roteiro (Terminal 2):**
```bash
cat MLproject
export MLFLOW_TRACKING_URI=http://127.0.0.1:5000
mlflow run . -P n_estimators=200 -P max_depth=8 --experiment-name wine-classification --env-manager local
```

**Executado:** `export MLFLOW_TRACKING_URI=http://127.0.0.1:5050`

**Saída esperada:** `Running command 'python pipeline_ml.py --n_estimators 200 --max_depth 8'` e, no fim, `Run (ID '...') succeeded`. Na interface, um `pipeline` novo com 200/8 e o rodapé com 11 runs.

**Resultado:** ✅ igual ao esperado, com 11 runs.

![Passo 8 — terminal](terminal/passo08_mlflow_run.png)

![Passo 8 — pipeline novo com n_estimators=200 e max_depth=8](navegador/passo08_runs_pipeline_200_8.png)

---

## Passo 9 — Servir o @champion como API

**Objetivo:** subir uma API REST com o modelo pedido pelo alias `models:/wine-classifier@champion` e testá-la com um vinho do `exemplo.json`.

**Comando do roteiro (Terminal 3):**
```bash
export MLFLOW_TRACKING_URI=http://127.0.0.1:5000
mlflow models serve -m "models:/wine-classifier@champion" --port 5001 --env-manager local
```

**Executado:** `export MLFLOW_TRACKING_URI=http://127.0.0.1:5050`

**Comando do roteiro (Terminal 2):**
```bash
curl -X POST http://127.0.0.1:5001/invocations -H "Content-Type: application/json" -d @exemplo.json
```

Depois a API foi parada com Ctrl+C, como manda o roteiro.

**Saída esperada:** `{"predictions": [0]}`

**Resultado:** ✅ `{"predictions": [0]}`

![Passo 9 — Terminal 3: API no ar](terminal/passo09a_api_serve.png)

![Passo 9 — Terminal 2: chamada à API](terminal/passo09b_curl.png)

---

## Passo 10 — Prefect + MLflow: o flow que treina e promove

**Objetivo:** colocar o treino sob orquestração do Prefect: carregar, validar, treinar os 3 modelos em paralelo (`.map`) e só promover o melhor a `@champion` se ele passar no limiar (quality gate).

**Comando do roteiro (Terminal 3):**
```bash
prefect config set PREFECT_API_URL=http://127.0.0.1:4200/api
prefect server start
```

**Executado:** `prefect config set PREFECT_API_URL=http://127.0.0.1:4201/api` e `prefect server start --port 4201`

**Comando do roteiro (Terminal 2):**
```bash
python flow_treino.py
python flow_treino.py --limiar 1.01
```

**Saída esperada:**

- Limiar 0.95: `Melhor: LogisticRegression (accuracy=1.000)` e `APROVADO: wine-classifier versão 2 agora é o @champion`.
- Limiar 1.01: `REPROVADO: abaixo do limiar. O @champion continua onde estava.`
- No Prefect, as 2 runs de `treino-wine` como Completed, com as 3 tasks `treinar` em paralelo.
- No MLflow, `wine-prefect` com 6 runs e a versão 2 com `@champion`.

**Resultado:** ✅ igual ao esperado.

![Passo 10 — Terminal 3: Prefect server](terminal/passo10a_prefect_server.png)

![Passo 10 — flow com limiar 0.95 (APROVADO)](terminal/passo10b_flow_limiar_095.png)

![Passo 10 — flow com limiar 1.01 (REPROVADO)](terminal/passo10c_flow_limiar_101.png)

![Passo 10 — Prefect: 2 runs Completed](navegador/passo10a_prefect_runs.png)

![Passo 10 — Prefect: 3 tasks treinar em paralelo](navegador/passo10b_prefect_flow_run_timeline.png)

![Passo 10 — MLflow: wine-prefect com 6 runs](navegador/passo10c_mlflow_wine_prefect_6_runs.png)

![Passo 10 — MLflow: versão 2 com @champion](navegador/passo10d_model_registry_v2_champion.png)

---

## Passo 11 — Encerrar

**Objetivo:** parar os servers sem perder dados.

**Ação do roteiro:** Ctrl+C no Terminal 3 (Prefect) e no Terminal 1 (MLflow).

**Saída esperada:** os dois terminais voltam ao prompt. Os dados ficam em `mlflow.db`, `mlartifacts/` e `prefect_home/`.

**Resultado:** ✅ o Prefect mostrou `Server stopped!` e o MLflow `Received SIGINT, exiting`. Os dados continuam na pasta.

![Passo 11 — encerramento](terminal/passo11_encerrar.png)
