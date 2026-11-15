# Robo_extrator

> Robô com interface gráfica que baixa os dados de estações meteorológicas de um portal Streamlit, corrige falhas e ruído e entrega planilhas e gráficos prontos.

![Python](https://img.shields.io/badge/python-3.10%2B-blue) ![Selenium](https://img.shields.io/badge/Selenium-Edge-informational) ![SciPy](https://img.shields.io/badge/SciPy-Akima%20%2B%20Savitzky--Golay-orange) ![Plataforma](https://img.shields.io/badge/plataforma-Windows-0078D6)

## Sumário

- [Sobre](#sobre) · [Funcionalidades](#funcionalidades) · [Arquitetura](#arquitetura) · [Requisitos](#requisitos)
- [Instalação](#instalação) · [Uso](#uso) · [Configuração](#configuração) · [Estrutura do projeto](#estrutura-do-projeto) · [Licença](#licença)

## Sobre

Estações remotas têm falhas de transmissão, ruído nos sensores de radiação e vento e quedas de
link. O Robo_extrator substitui o download manual e o tratamento feito à mão: escolhe-se as
estações e o período numa janela, e o robô navega no portal, baixa os CSVs, valida, interpola,
suaviza e gera Excel e gráficos comparativos.

## Funcionalidades

- Baixa os dados pelo Microsoft Edge com Selenium, com esperas explícitas e novas tentativas quando o Streamlit demora.
- Corrige limites físicos (radiação nunca negativa, umidade entre 0 e 100%).
- Preenche lacunas curtas com interpolação **Akima 1D** (sem as oscilações artificiais de splines cúbicas).
- Suaviza ruído com filtro **Savitzky-Golay** (janela 21, polinômio de grau 3), preservando picos reais.
- Gera planilha `_TRATADO.xlsx` por estação e gráficos bruto × tratado em PNG.
- Registra cada execução em log e guarda capturas de tela quando algo falha.

## Arquitetura

```mermaid
flowchart TD
    GUI["Janela Tkinter<br/>estações + período"] --> SEL["Selenium (Edge)<br/>portal Streamlit"]
    SEL --> ORI["saida/ORIGINAL<br/>CSV bruto"]
    ORI --> VAL["Validação física"] --> COR["saida/CORRIGIDO"]
    COR --> AK["Akima 1D<br/>preenche lacunas"] --> SG["Savitzky-Golay<br/>suaviza"]
    SG --> XL["saida/EXCEL_TRATADO<br/>.xlsx"]
    SG --> GR["saida/GRAFICOS<br/>bruto × tratado"]
```

## Requisitos

- Windows com **Microsoft Edge** instalado.
- Python 3.10 ou superior.
- Acesso de rede ao portal das estações.

## Instalação

1. Clone o repositório (branch `master`):

   ```bash
   git clone https://github.com/VituColombo0/Robo_extrator.git
   ```

2. Instale as dependências:

   ```bash
   pip install selenium webdriver-manager pandas numpy scipy matplotlib openpyxl
   ```

A pasta `_internal/` traz as bibliotecas empacotadas (PyInstaller) usadas pela versão executável.

## Uso

1. Abra a interface:

   ```bash
   python robo_extrator.py
   ```

2. Em **Filtro de Período**, escolha a data inicial e a final.
3. Em **Seleção de Estações**, marque as estações (ou "Selecionar Todas as Estações").
4. Clique em **🚀 INICIAR EXTRAÇÃO** e acompanhe o **Log de Execução**.

## Configuração

Constantes no início de `robo_extrator.py`:

| Constante | Descrição |
| :--- | :--- |
| `ROBO_EXTRATOR_URL` (ou `portal_url.txt`) | Endereço do portal Streamlit das estações; fica fora do Git |
| `ESTACOES_FIXAS` / `ESTACOES_SCROLL` | Lista de estações disponíveis |
| `PASTA_SAIDA` | Pasta raiz das saídas |
| `ORGANIZAR_GRAFICOS_POR_ESTACAO` | `True` cria uma subpasta de gráficos por estação |

## Estrutura do projeto

```text
Robo_extrator/
├── robo_extrator.py   # interface, navegação, tratamento e gráficos
├── _internal/         # bibliotecas empacotadas (PyInstaller)
└── saida/             # criada na execução
    ├── ORIGINAL/      # CSV bruto do portal
    ├── CORRIGIDO/     # após a validação física
    ├── EXCEL_TRATADO/ # planilhas finais
    ├── GRAFICOS/      # bruto × tratado
    └── LOGS/          # log de cada execução
```

## Equipe

Desenvolvido por Victor Colombo.

## Licença

Todos os direitos reservados. Projeto de automação de coleta de dados ambientais.
