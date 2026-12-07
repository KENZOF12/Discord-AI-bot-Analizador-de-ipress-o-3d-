<div align="center">

# 🖨️ 3D Print Analyzer Bot
**Seu assistente de Visão Computacional no Discord para diagnosticar impressões 3D em segundos.**

![Status](https://img.shields.io/badge/Status-Em_Desenvolvimento-brightgreen?style=for-the-badge)
![Discord](https://img.shields.io/badge/Discord-Bot-5865F2?style=for-the-badge&logo=discord&logoColor=white)
![AI](https://img.shields.io/badge/Teachable_Machine-Vision-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)

</div>

---

## 💡 O que ele faz?

Mandou a foto da impressão no chat? O bot analisa a imagem automaticamente com IA e classifica o resultado em **4 categorias**, enviando na hora um **checklist de solução** caso algo tenha dado errado:

| Status | Categoria | O que o bot detecta |
| :---: | :--- | :--- |
| ✅ | **Impressão Perfeita** | Camadas lisas, boa adesão e zero defeitos visíveis. |
| 🍝 | **Spaghetti** | A peça descolou da mesa e virou um "ninho de macarrão". |
| 🕸️ | **Stringing** | Fios finos de plástico ("teias") entre as partes da peça. |
| 📐 | **Warping** | Cantos da base levantando ou empenando por variação térmica. |


---

## ⚡ Como usar no servidor
anexe a imagem e digite $check
```text
1. Envie a foto da sua impressão 3D no canal monitorado 📸
2. Aguarde ~2 segundos pela análise da IA 🤖
3. Receba o diagnóstico + nível de confiança (%) + dicas de ajuste 🛠️
