# Medalion_Fabric - Esquema Medalhão no Microsoft Fabric

Repositório com um projeto de demonstração do **Esquema Medalhão (Medallion Architecture)** utilizando dados fictícios no ecossistema **Microsoft Fabric**.

O projeto ilustra a organização de dados em três camadas (Bronze, Silver e Gold), aplicando transformações e enriquecimento para gerar insights prontos para análise.

---

## 🧱 O que é o Esquema Medalhão?

O **Esquema Medalhão** é uma arquitetura de dados que organiza as informações em três camadas:

| Camada | Descrição |
|--------|-----------|
| 🥉 **Bronze** | Dados **brutos** (raw data), como foram extraídos das fontes, sem transformações. |
| 🥈 **Silver** | Dados **limpos e validados**, com padronização, remoção de duplicatas e tratamento de nulos. |
| 🥇 **Gold** | Dados **enriquecidos e agregados**, prontos para consumo em relatórios, dashboards e análises. |

---

## 📂 Estrutura do Repositório

### 📓 Notebooks Jupyter (.ipynb)

| Arquivo | Descrição |
|---------|-----------|
| `Camada Bronze.ipynb` | **Ingestão de dados:** Carrega os dados brutos (fictícios) e os armazena na camada Bronze, sem alterações. |
| `Camada_Silver.ipynb` | **Transformação e limpeza:** Aplica regras de negócio, trata valores nulos, remove duplicatas e padroniza formatos, gerando a camada Silver. |
| `Camada Gold.ipynb` | **Agregação e enriquecimento:** Cria visões consolidadas, métricas e indicadores (KPIs) para análises avançadas, formando a camada Gold. |

---

## 🚀 Como utilizar

1. Clone o repositório:
   ```bash
   git clone https://github.com/michelmachado1985/Medalion_Fabric.git
