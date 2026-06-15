# Nexus TOPSIS — Proximidade à Solução Ideal

Este repositório é o módulo independente do ecossistema **NEXUS MCDM**, configurado para operar exclusivamente com o método **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)**.

---

## 🎨 Identidade Visual e Branding
- **Nome Oficial:** Nexus TOPSIS
- **Cores Oficiais:** Safira (`#2563EB`) e Platina/Prata (`#E2E8F0`)
- **Conceito Visual:** Vetores de distância apontando para polos ideais (Solução Ideal Positiva e Solução Ideal Negativa).
- **Copyright:** Direitos Reservados © 2026 NEXUS-MCDM.

---

## 🌟 Recursos e Matemática

- **Normalização Vetorial:**
  - `r_ij = x_ij / sqrt( Sum_{k=1}^m ( x_kj^2 ) )`
- **Distância Euclidiana:** Calcula a proximidade geométrica de cada alternativa em relação ao polo ideal positivo ($A^+$) e ao ideal negativo ($A^-$):
  - `S_i+ = sqrt( Sum (v_ij - A_j+)^2 )`
  - `S_i- = sqrt( Sum (v_ij - A_j-)^2 )`
- **Pontuação Global (C_i):**
  - `C_i = S_i- / (S_i+ + S_i-)`
- **Relatório PDF & Sensibilidade Monte Carlo:** Resultados com rankings e exportação de PDF completa.

---

## 🚀 Instalação e Execução
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```
