# 🧠 Jornada ML Avançado - Semana 5: Boosting Profundo e XGBoost

Nesta semana, deixamos de focar em instâncias e passamos a focar em residuais, desconstruindo a arquitetura do eXtreme Gradient Boosting.

## 📌 Tópicos Abordados

### 1. Filosofia Sequencial e Taylor Expansion
* **Boosting vs. Bagging:** Diferente da Random Forest que reduz Variância, o Boosting foca em reduzir o Viés treinando árvores fracas que corrigem os erros das anteriores.
* O uso da aproximação de **Segunda Ordem de Taylor** (Gradiente e Hessiana) para uma otimização rápida e direcionada da função de perda.

### 2. Controle de Complexidade Matemático
* **Shrinkage (Learning Rate):** Como passos fracionários evitam que a árvore memorize o resíduo prematuramente.
* **Early Stopping:** Monitoramento simultâneo do erro de treino e validação para interromper o crescimento antes do Overfitting escalar.
* **Pruning (Gamma):** O mecanismo de poda prévia que aborta divisões de nós se a redução do erro (Gain) não superar a penalidade imposta pela complexidade.

## 🎯 Análise Crítica e Arquitetura de Negócio
1. **Trade-off de Hiperparâmetros:** Compreensão estratégica de que reduzir o `learning_rate` exige mandatoriamente o aumento do número máximo de árvores e da tolerância do early stopping.
2. **Feature Gain:** Interpretação de quais variáveis mais reduziram a incerteza do modelo (LogLoss/MSE).
3. **Threshold de Negócio:** Desvinculação da probabilidade estatística ($0.5$) para a adoção do **Valor Esperado**. Ajuste do ponto de corte (ex: $0.10$) baseado na assimetria de custos financeiros entre Falsos Positivos e Falsos Negativos.