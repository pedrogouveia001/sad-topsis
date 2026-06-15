# Nexus TOPSIS — Proximidade à Solução Ideal

Este repositório é o módulo independente do ecossistema **NEXUS MCDM**, configurado para operar exclusivamente com o método **TOPSIS**.

---

## 🎨 Identidade Visual e Branding
- **Nome Oficial:** Nexus TOPSIS
- **Cores Oficiais:** Safira (`#2563EB`) e Platina/Prata (`#E2E8F0`)
- **Conceito Visual:** Vetores de distância apontando para polos ideais (Solução Ideal Positiva e Solução Ideal Negativa).
- **Copyright:** Direitos Reservados © 2026 NEXUS-MCDM. Todos os direitos reservados.

---

## 🧠 Formulação Matemática e Funcionamento

O método **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)** fundamenta-se no conceito de que a alternativa selecionada deve ter a menor distância euclidiana em relação à Solução Ideal Positiva (ideal de máximo benefício) e a maior distância da Solução Ideal Negativa (ideal de máximo custo/prejuízo).

### Passos Matemáticos do Processo:

#### 1. Normalização Vetorial da Matriz de Decisão
Diferente dos métodos aditivos simples que usam normalização linear, o TOPSIS projeta as alternativas em um espaço vetorial dividindo o valor de consequência pela sua norma euclidiana:
$$r_{ij} = \frac{x_{ij}}{\sqrt{\sum_{k=1}^m x_{kj}^2}}$$
Onde $x_{ij}$ representa o desempenho físico da alternativa $i$ no critério $j$.

#### 2. Matriz de Decisão Ponderada e Normalizada
Aplica-se o peso dos critérios $w_j$ sobre a matriz normalizada:
$$v_{ij} = w_j \cdot r_{ij}$$

#### 3. Determinação dos Pontos Ideais
* **Solução Ideal Positiva ($A^+$):**
  $$A^+ = (v_1^+, v_2^+, \dots, v_n^+)$$
  Onde $v_j^+ = \max_i v_{ij}$ (se o critério $j$ for benefício/maximização) e $v_j^+ = \min_i v_{ij}$ (se o critério $j$ for custo/minimização).
* **Solução Ideal Negativa ($A^-$):**
  $$A^- = (v_1^-, v_2^-, \dots, v_n^-)$$
  Onde $v_j^- = \min_i v_{ij}$ (se $j$ for benefício) e $v_j^- = \max_i v_{ij}$ (se $j$ for custo).

#### 4. Cálculo das Distâncias Euclidianas
Para cada alternativa $i$, calcula-se a distância euclidiana multidimensional em relação aos polos:
* **Distância do Ideal Positivo ($S_i^+$):**
  $$S_i^+ = \sqrt{\sum_{j=1}^n (v_{ij} - v_j^+)^2}$$
* **Distância do Ideal Negativo ($S_i^-$):**
  $$S_i^- = \sqrt{\sum_{j=1}^n (v_{ij} - v_j^-)^2}$$

#### 5. Coeficiente de Proximidade Relativa ($C_i$)
Calcula-se o índice de similaridade global de cada alternativa. O valor varia estritamente no intervalo $[0, 1]$:
$$C_i = \frac{S_i^-}{S_i^+ + S_i^-}$$

A ordenação final das alternativas é construída de forma decrescente a partir do valor de $C_i$. A alternativa ótima é aquela com $C_i$ mais próximo de $1.0$.

---

## 🚀 Instalação e Execução
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```
Acesse: `http://127.0.0.1:5000`
