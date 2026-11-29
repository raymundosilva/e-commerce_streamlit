# 📊 Dashboard de Vendas: E-commerce

Painel interativo para análise de vendas de um e-commerce, feito com **Streamlit** e **Plotly**.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)

## 🧠 Sobre

O dashboard carrega uma base de pedidos (a incluída no projeto ou um CSV enviado pelo usuário) e permite explorar:

- **Filtro por período** (data inicial e final do pedido)
- **Filtros por região, estado e cidade**
- Vendas por **categoria** e por **região**
- **Série temporal** das vendas
- Tabela resumo e tabela de **subcategorias mês a mês**

## 🚀 Como rodar

```bash
git clone https://github.com/raymundosilva/e-commerce_streamlit.git
cd e-commerce_streamlit
pip install -r requirements.txt
streamlit run Dashboard.py
```

> O app formata valores em reais e nomes de meses em português, por isso precisa do locale `pt_BR.UTF-8` instalado no sistema.
> No Linux: `sudo locale-gen pt_BR.UTF-8`.

## 📁 Estrutura

```
├── Dashboard.py      # Aplicação Streamlit
├── dataset.csv       # Base de vendas usada por padrão
├── image.png         # Logo da barra lateral
└── requirements.txt
```
