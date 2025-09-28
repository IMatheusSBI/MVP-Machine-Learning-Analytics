<h1 align="center">💳 Online Payments Fraud Detection</h1>
<p align="center"><em>Resumo do Projeto</em></p>

<hr/>

<blockquote>
    <p><strong>Matheus S. Barroso</strong><br>
    Engenheiro da Computação / Analista de BI<br>
    Centro de Monitoramento de Ativos – Vale</p>
  </blockquote>

<h2>🔎 1) Visão geral</h2>
<ul>
  <li><strong>Tarefa:</strong> Classificação binária de transações (<code>fraude=1</code> vs <code>legítima=0</code>).</li>
  <li><strong>Modelo final:</strong> <code>BalancedRandomForest</code> (imblearn) com pré-processamento v2.1.</li>
  <li><strong>Objetivo:</strong> Maximizar <strong>recall</strong> com boa precisão, reduzindo fraudes perdidas.</li>
  <li><strong>Métrica principal:</strong> <code>PR-AUC</code> (Precisão-Recall).</li>
</ul>

<h2>📊 2) Dados</h2>
<ul>
  <li><strong>Fonte:</strong> Dataset sintético público (<code>DATA_URL</code> no notebook).</li>
  <li><strong>Formato:</strong> Tabular: <code>type</code>, <code>amount</code>, <code>step</code>, saldos <code>oldbalance*/newbalance*</code>.</li>
  <li><strong>Nota:</strong> Dataset balanceado (50/50), diferente do cenário real onde fraude é rara.</li>
</ul>

<h2>⚙️ 3) Pipeline de features (v2.1)</h2>
<ul>
  <li><code>log_amount</code> = log1p(amount).</li>
  <li><code>delta_org</code>, <code>delta_dest</code>, resíduos <code>err_orig</code>, <code>err_dest</code>.</li>
  <li>Codificação temporal: <code>hour</code>, <code>sin/cos</code>, <code>part_of_day</code>.</li>
  <li>Flags: <code>zerou_origem</code>, <code>dest_no_change</code>.</li>
  <li>Categóricas → One-Hot.</li>
  <li>Pré-processamento numérico: imputação + padronização.</li>
</ul>

<h2>🧪 4) Treinamento & validação</h2>
<ul>
  <li>Split 80/20 estratificado (TR/VAL/TESTE).</li>
  <li>Candidatos: <code>LogisticRegression</code>, <code>RandomForest</code>, <code>BalancedRF</code>.</li>
  <li><strong>Vencedor:</strong> BalancedRF_RS (PR-AUC CV ≈ 0.999334).</li>
  <li><strong>Limiar:</strong> 0.4872 (garantindo recall ≥ 0,90).</li>
</ul>

<h2>📈 5) Métricas (TESTE)</h2>
<div align="center">

| Métrica | Valor |
|---------|-------|
| **PR-AUC** | 0.99941 |
| **ROC-AUC** | 0.99929 |
| **Precisão (fraude)** | 0.9927 |
| **Recall (fraude)** | 0.9951 |
| **Accuracy** | 0.9939 |

</div>

<p align="center"><em>Matriz de confusão:</em> TN=1633, FP=10, FN=8, TP=1635</p>

---

<h2>💡 6) Por que funciona</h2>
<ul>
  <li>Invariantes contábeis revelam fraudes (ex.: “zerar origem”).</li>
  <li>Ensembles de árvores → robustos a não-linearidades e outliers.</li>
</ul>

<h2>⚠️ 7) Limitações & riscos</h2>
<ul>
  <li>Dados sintéticos → podem superestimar cenários reais.</li>
  <li>Uso de <code>newbalance*</code> (não disponível em pré-autorização).</li>
  <li>Necessidade de recalibrar threshold periodicamente.</li>
</ul>

<h2>🤝 8) Uso responsável</h2>
<ul>
  <li>Casos críticos → revisão humana.</li>
  <li>Sem IDs → menor risco de viés.</li>
  <li>Transparência: modelo treinado em dados sintéticos.</li>
</ul>

<h2>📡 9) Monitoramento & manutenção</h2>
<ul>
  <li>Métricas-chave: PR-AUC, precisão, recall, precision@N.</li>
  <li>Monitorar drift de features (<code>amount</code>, <code>delta*</code>).</li>
  <li>Recalibrar probabilidades periodicamente.</li>
</ul>

<h2>📂 10) Versões & artefatos</h2>
<ul>
  <li>Seed: 42</li>
  <li>Ambiente: <code>artefatos/requirements.txt</code></li>
  <li>Modelo: <code>artefatos/model_balancedrf_v2_1.joblib</code></li>
  <li>Metadados: <code>artefatos/meta.json</code></li>
</ul>

<h2>🚀 11) Próximos passos</h2>
<ul>
  <li>Treinar modelo pré-autorização (sem <code>newbalance*</code>).</li>
  <li>Limiar adaptativo por tipo (TRANSFER/CASH_OUT).</li>
  <li>Explicabilidade via SHAP.</li>
  <li>Validação com dados reais.</li>
</ul>

<h2>✅ 12) Checklist do MVP</h2>

### Definição do Problema
- **Descrição:** detectar fraudes em pagamentos online (`isFraud` binário).  
- **Premissas/hipóteses:** valores altos, **zerar saldo de origem**, inconsistências contábeis; `type` (TRANSFER/CASH_OUT) é chave.  
- **Restrições/seleção:** dataset público/sintético; evitar vazamento; reprodutibilidade (seeds, versões, URL pública).  
- **Descrição do dataset:** colunas (`step`, `type`, `amount`, `oldbalance*`, `newbalance*`, `isFraud`), tipos, sem NAs/duplicadas; distribuição por `type` e por classe; EDA (hist/box/PR por tipo).

### Preparação de Dados
- **Split:** train/test (80/20, estratificado); depois train -> **TR/VAL** (seleção de modelo e limiar).  
- **Validação cruzada:** **StratifiedKFold(3)** no **RandomizedSearchCV** (*scoring* `average_precision`), justificado por custo/tempo.  
- **Transformações adequadas:** imputação (mediana/frequente), **padronização**, **One-Hot**, `log1p`, engenharia v2.1 (deltas/resíduos assinados, flags, hora sin/cos) **dentro do Pipeline** (anti-vazamento).  
- **Visões do dataset:** materializada **amostra pós-engenharia** via `Pipeline` (ex.: `Xt_tr_dbg = preprocess_eng.fit_transform(X_tr)`) para auditoria/reprodutibilidade.  
- **Feature selection:** **remoção de IDs** (`nameOrig`, `nameDest`) por alta cardinalidade/risco de *leakage*. Seleção automática (RFE/L1) **não aplicada** por baixa dimensionalidade e robustez de árvores; impacto validado por PR-AUC.

### Modelagem e treinamento
- **Algoritmos e justificativa:** `LogisticRegression` (baseline forte e leve), `RandomForest_bal`, **`BalancedRandomForest`** (excelentes em tabular com interações e sinais contábeis).  
- **Ajustes iniciais:** LR (`class_weight='balanced'`, `max_iter`), RF/BRF (`n_estimators` etc.).  
- **Treinamento adequado / underfitting:** **não observado** (métricas altas e estáveis em VAL/TEST).  
- **Otimização:** **RandomizedSearchCV** (n_iter=10, CV=3, `average_precision`) - `BalancedRF_RS` venceu (best CV PR-AUC ≈ **0.999334**).  
- **Método avançado possível:** opções futuras (TabNet/SAINT/Transformers temporais; GBDTs como XGBoost/LightGBM) - esperado ganho **marginal** dado o teto atual.  
- **Comitê/ensembles:** o modelo final já é um ensemble (BRF). **Stacking** (LogReg + RF/BRF + GBDT) citado como **próximo passo** experimental.

### Avaliação de Resultados
- **Métricas e justificativa:** **PR-AUC** como principal; também ROC-AUC, precisão, recall, F1; **threshold** escolhido **na VAL** (0.4872).  
- **Treinar em toda base de treino e testar:** modelo final treinado em **TR+VAL** e avaliado **uma única vez** no TESTE.  
- **Resultados fazem sentido:** fraudes concentradas em `TRANSFER`/`CASH_OUT`; erros de borda coerentes com EDA/invariantes.  
- **Overfitting:** **não observado** - métricas de **VAL** e **TESTE** praticamente iguais (PR-AUC ~0,9994; recall ~0,995).  
- **Comparação de modelos:** Dummy vs LR vs RF vs BRF (tabelas e ranking por PR-AUC).  
- **Melhor solução e justificativa:** **BalancedRF_RS + preprocess v2.1**, limiar **0.4872** (meta de recall ≥ 0,90), métricas **state-of-the-art** no TESTE.
