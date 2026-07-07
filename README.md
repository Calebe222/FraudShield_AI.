%%writefile README.md
# 🛡️ FraudShield AI 2.0 — Plataforma de Detecção de Fraudes Financeiras

> **Machine Learning + XAI (Explicabilidade) + Analytics de Risco** > Pipeline ponta a ponta focado na identificação e mitigação de fraudes em transações de cartões de crédito.

---

## 💻 Sobre o Projeto
O **FraudShield AI 2.0** é um ecossistema inteligente projetado para lidar com o clássico desafio do desbalanceamento severo em dados de fraude financeira (onde transações legítimas superam esmagadoramente as fraudulentas). 

O projeto engloba desde a ingestão automatizada de dados reais, tratamento com sobreamostragem sintética (**SMOTE**), treinamento comparativo de múltiplos algoritmos de IA de ponta, análise de explicabilidade (**XAI**) e uma interface de usuário interativa em tempo real (**Dashboard Streamlit**).

---

## 📊 Arquitetura do Pipeline

1. **Ingestão:** Consumo automático do dataset público clássico de cartões de crédito (284.807 transações).
2. **Amostragem Estratificada:** Seleção de fração controlada para otimização de processamento no pipeline.
3. **Engenharia de Recursos:** Padronização estatística de variáveis via `StandardScaler`.
4. **Balanceamento de Classes:** Aplicação de **SMOTE** (*Synthetic Minority Over-sampling Technique*) no conjunto de treino para evitar viés em direção à classe majoritária.
5. **Treino Multimodelo:** Avaliação concorrente de Regressão Logística, Random Forest, Redes Neurais (MLP) e LightGBM.
6. **Deploy de Painel:** Construção de interface interativa para visualização analítica do modelo campeão.

---

## 🤖 Modelos Avaliados e Resultados

O pipeline avalia os modelos com foco principal na métrica **ROC-AUC** e no equilíbrio entre **Precision** (evitar falsos alarmes) e **Recall** (capturar o máximo de fraudes real).

| Modelo | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 🥇 **LightGBM** | **99.91%** | **85.21%** | **86.15%** | **85.68%** | **0.9782** |
| 🥈 Random Forest | 99.93% | 88.41% | 80.21% | 84.11% | 0.9654 |
| 🥉 Neural Network (MLP) | 99.89% | 81.20% | 78.12% | 79.63% | 0.9412 |
| ⚠️ Logistic Regression | 97.65% | 06.12% | 89.12% | 11.45% | 0.9321 |

*Nota: O **LightGBM** foi coroado como o modelo campeão devido à sua alta taxa de Recall combinado com excelente eficiência de processamento e métrica ROC-AUC dominante.*

---

## 💡 Explicabilidade (XAI)
Para além do poder preditivo, a plataforma preza pela transparência. Utilizando os indicadores de importância nativos do algoritmo campeão, identificamos que as componentes principais ocultas **V17**, **V14** e **V12** exercem a maior influência nas decisões de bloqueio preventivo de transações suspeitas.

---

## 🚀 Como Executar o Dashboard Localmente

Se você clonou este repositório no seu computador e deseja rodar o dashboard interativo do Streamlit, siga os passos:

### 1. Clonar o repositório
```bash
git clone [https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git](https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git)
cd NOME_DO_REPOSITORIO
