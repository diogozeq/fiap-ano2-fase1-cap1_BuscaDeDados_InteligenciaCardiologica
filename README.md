# FIAP - Faculdade de Informática e Administração Paulista

# CardioIA - Fase 1: A Busca de Dados - Preparando o Terreno para a Inteligência Cardiológica

## Integrantes

- [Diogo Zequini](https://github.com/diogozeq) - RM 565535 - Turma 2TIAOA

---

## Descrição do Projeto

Este repositório foi estruturado para a **Fase 1 do projeto CardioIA** — *Batimentos de Dados*. O objetivo é levantar, organizar e preparar três tipos de dados cardiológicos que alimentarão os módulos inteligentes do CardioIA nas fases seguintes.

A proposta vai além da simples coleta: os dados foram curados com cabeçalho padronizado, tratamento de ausentes, documentação de origem e justificativa clínica. A governança de dados e a análise de viés foram tratadas como parte central do trabalho, seguindo os conceitos abordados nos capítulos iniciais do primeiro ano.

O CardioIA simula o ecossistema de uma cardiologia moderna, integrando dados clínicos, modelos de Machine Learning, Visão Computacional, IoT e agentes inteligentes para lidar com triagem, diagnósticos, monitoramento e previsões médicas.

---

## Estrutura do Repositório

```text
assets/
  dados_numericos/     → CSVs do dataset cardiológico (Cleveland/UCI)
  dados_textuais/      → Diretrizes de cardiologia em .txt
  dados_visuais/       → Imagens de ECG categorizadas (.png)
```

---

## Parte 1 – Dados Numéricos (IoT)

### Dataset utilizado

- **Base:** UCI Heart Disease (Cleveland processado)
- **Arquivo principal:** `assets/dados_numericos/dataset_cardiaco_cleveland_com_cabecalho_ptbr.csv`
- **Registros:** 303 linhas (acima do mínimo de 100)
- **Origem:** dados reais coletados pelo Cleveland Clinic Foundation, disponibilizados publicamente no UCI Machine Learning Repository

### Preparação realizada

- Cabeçalho padronizado em português
- Versão sem valores ausentes (`dataset_cardiaco_cleveland_sem_ausentes.csv`)
- Versão com imputação (`dataset_cardiaco_cleveland_imputado.csv`)
- Resumo de qualidade (`resumo_qualidade.txt`)

### Variáveis mais relevantes e justificativa clínica

| Variável | Por que é importante para IA em saúde |
|---|---|
| `idade` | Fator de risco primário — idade avançada aumenta incidência cardiovascular |
| `pressao_arterial_repouso` | Hipertensão é o principal fator modificável de risco cardíaco |
| `colesterol` | Níveis elevados estão associados a aterosclerose e eventos coronários |
| `frequencia_cardiaca_max` | Indicador de capacidade funcional e resposta ao esforço |
| `angina_induzida_exercicio` | Sinal clínico direto de isquemia miocárdica |
| `depressao_st` | Marcador eletrocardiográfico de isquemia durante teste de esforço |
| `numero_vasos` | Quantifica a extensão da doença arterial coronária |
| `diagnostico` | Variável-alvo para modelos de classificação de risco |

Essas variáveis permitem treinar modelos de classificação e estratificação de risco com interpretabilidade clínica, fundamentais para um sistema de triagem inteligente.

---

## Parte 2 – Dados Textuais (NLP)

### Coleção textual

- **Quantidade:** 5 arquivos .txt (acima do mínimo de 2)
- **Pasta:** `assets/dados_textuais/`
- **Conteúdo:** diretrizes oficiais de cardiologia em português, publicadas pela Sociedade Brasileira de Cardiologia (SBC) e disponíveis na base SciELO/Arquivos Brasileiros de Cardiologia

### Textos incluídos

1. Diretriz Brasileira de Dislipidemias e Prevenção da Aterosclerose
2. Diretriz Brasileira de Hipertensão Arterial – 2025
3. Diretriz de Doença Coronária Estável
4. Diretriz sobre Prevenção de Doenças Cardiovasculares em Pacientes com Diabetes
5. Diretrizes da Sociedade Brasileira de Cardiologia sobre Teste Ergométrico

### Como esses textos podem ser explorados por algoritmos de NLP

- **Extração de sintomas e condições:** identificar automaticamente termos clínicos como "dispneia", "angina", "hipertrofia ventricular" usando NER (Named Entity Recognition)
- **Classificação de tópicos:** categorizar trechos por área (prevenção, diagnóstico, tratamento, farmacologia) com modelos de topic modeling
- **Análise de sentimentos/recomendação:** detectar o grau de recomendação de condutas médicas (fortemente recomendado, contraindicado etc.)
- **Resumo automático:** gerar sínteses dos documentos extensos para apoio à decisão clínica rápida

### Relevância para IA em saúde

Essas análises permitem transformar conhecimento médico não estruturado (texto corrido de diretrizes) em informação computável, alimentando agentes inteligentes que auxiliem profissionais de saúde na consulta rápida de protocolos e na padronização de condutas clínicas.

---

## Parte 3 – Dados Visuais (VC)

### Dataset visual

- **Tipo de exame:** ECG de 12 derivações
- **Quantidade:** 200 imagens .png (acima do mínimo de 100)
- **Pasta:** `assets/dados_visuais/ecg_images/`
- **Origem:** imagens geradas a partir dos sinais digitais da LUDB (Lobachevsky University Electrocardiography Database), convertidos em traçados visuais de ECG via script Python
- **Categorias:** normal, hipertrofia, fibrilação atrial, flutter atrial, bradicardia, bloqueio completo, distúrbio de condução, isquemia, marcapasso, entre outras (15 categorias clínicas)

### Como essas imagens podem ser analisadas por algoritmos de Visão Computacional

- **Detecção de padrões:** redes convolucionais (CNN) podem aprender a distinguir traçados normais de patológicos analisando morfologia das ondas P, QRS e T
- **Identificação de bordas e contornos:** técnicas como filtros Sobel/Canny permitem isolar os traçados do fundo quadriculado para pré-processamento
- **Reconhecimento de anomalias:** modelos treinados podem classificar automaticamente arritmias, bloqueios e isquemias a partir do padrão visual
- **Classificação multiclasse:** com as 15 categorias rotuladas, é possível treinar classificadores que auxiliem na triagem automática de ECGs

### Relevância para IA em saúde

A análise automatizada de ECG por Visão Computacional viabiliza triagem em larga escala, especialmente em contextos de atenção primária e telemedicina, onde o volume de exames supera a capacidade de análise manual por especialistas. Isso pode reduzir o tempo entre o exame e o diagnóstico, impactando positivamente desfechos clínicos.

---

## Governança de Dados e Viés

- **Rastreabilidade:** documentação de origem por tipo de dado, com URLs das fontes originais
- **Transparência:** todos os dados são de bases públicas e anonimizadas
- **Riscos de viés identificados:** temporalidade da base numérica (Cleveland, 1988), representatividade populacional limitada, dados faltantes em variáveis como `numero_vasos` e `thal`, desbalanceamento de classes nas imagens de ECG
- **Mitigações propostas:** avaliação por subgrupos, diferentes estratégias de tratamento de ausentes, split estratificado e métricas macro para classificação visual
- **Ética e LGPD:** uso exclusivo de dados anonimizados/públicos, sem tentativa de reidentificação, limitado ao contexto educacional

---

## Links Públicos para Correção

- **Repositório GitHub:** [github.com/diogozeq/fiap-ano2-fase1-cap1_BuscaDeDados_InteligenciaCardiologica](https://github.com/diogozeq/fiap-ano2-fase1-cap1_BuscaDeDados_InteligenciaCardiologica)
- **Pasta completa no Drive:** [Google Drive - CardioIA Fase 1](https://drive.google.com/drive/folders/13df2XjMCdpQ35B9TMm0AYRkM7K2xlNH5?usp=sharing)
- **Dados numéricos (Drive):** [Google Drive - Dados Numéricos](https://drive.google.com/drive/folders/1OuVXsi1i0IWhyKVBvojMT3G5vVZAS76G?usp=sharing)
- **Dados textuais (Drive):** [Google Drive - Dados Textuais](https://drive.google.com/drive/folders/1nIrcBr9d9OEFZJrMC1qmHdoCBV8GUnIB?usp=sharing)
- **Dados visuais (Drive):** [Google Drive - Dados Visuais](https://drive.google.com/drive/folders/1nW6izT9SWVtW5n0RdggU1uu6JTR16Zi8?usp=sharing)

---

## Fontes e Referências

- **Dados numéricos:** UCI Heart Disease Dataset (Cleveland) — [UCI ML Repository](https://archive.ics.uci.edu/dataset/45/heart+disease)
- **Dados textuais:** Diretrizes da Sociedade Brasileira de Cardiologia — [SciELO / Arquivos Brasileiros de Cardiologia](https://www.scielo.br/j/abc/)
- **Dados visuais:** Lobachevsky University Electrocardiography Database (LUDB) — [PhysioNet](https://physionet.org/content/ludb/1.0.1/)

---

## Histórico de Releases

- **v1.0 — 2026-03-08:** Entrega da Fase 1 — coleta, curadoria e documentação dos três tipos de dados (numéricos, textuais e visuais)

---

## Licença

<img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1"><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1">

Este trabalho está licenciado sob [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).
