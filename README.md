# Triagem inteligente de currículos com IA

Projeto de estudo prático sobre o uso de LLMs no departamento de Recursos Humanos. O notebook processa currículos em PDF, compara os candidatos com uma descrição de vaga e gera uma análise estruturada para apoiar a triagem.

> Este projeto é um apoio à decisão. A análise final deve sempre considerar revisão humana, critérios objetivos e requisitos legais de uso de dados pessoais.

## Visão geral

O fluxo transforma documentos não estruturados em informações reutilizáveis:

- extrai texto de currículos em PDF;
- interpreta perfil, formação, habilidades e experiência;
- compara cada candidato com os requisitos da vaga;
- calcula uma pontuação de aderência;
- gera perguntas de entrevista;
- identifica pontos fortes, pontos de desenvolvimento e fatores relevantes;
- organiza os resultados em JSON e apresenta uma tabela comparativa.

## Tecnologias utilizadas

- Python
- Jupyter Notebook
- LangChain
- Groq
- Streamlit
- PyMuPDF
- Docling
- Pandas
- python-dotenv

## Arquivos do projeto

| Arquivo | Descrição |
|---|---|
| `LLMs para empresas e negócios - Recursos Humanos.ipynb` | Notebook principal com todo o fluxo de processamento e análise |
| `Currículo1.pdf`, `Currículo2.pdf`, `Currículo3.pdf` | Currículos de exemplo utilizados no estudo |
| `vagas.csv` | Dados da vaga usada como referência |
| `curriculos.json` | Resultado estruturado da análise dos candidatos |
| `app03.py` | Interface web em Streamlit para enviar e analisar currículos |
| `utils_proj03.py` | Funções auxiliares de processamento, análise e persistência dos resultados |
| `.env.example` | Modelo de variável de ambiente para a chave da Groq |

## Como executar

### Opção 1: VS Code ou Jupyter

No Windows, crie e ative um ambiente virtual:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install langchain-groq langchain-community langchain-core pymupdf docling pandas jupyter
```

Abra o notebook no VS Code ou pelo Jupyter:

```powershell
jupyter notebook
```

### Opção 2: Interface web com Streamlit

Instale as dependências da interface:

```powershell
python -m pip install streamlit python-dotenv langchain-groq langchain-core docling pandas
```

Execute a aplicação na raiz do projeto:

```powershell
streamlit run app03.py
```

### Opção 3: Google Colab

Envie o notebook, os PDFs e o arquivo `vagas.csv` para o ambiente do Colab. No início do notebook, execute a célula de instalação das dependências e informe sua chave da Groq quando solicitado.

## Configuração da API

Crie uma chave em [console.groq.com](https://console.groq.com/) e configure-a no notebook ou em uma variável de ambiente:

```text
GROQ_API_KEY=sua_chave_aqui
```

No PowerShell, a configuração temporária pode ser feita com:

```powershell
$env:GROQ_API_KEY="sua_chave_aqui"
```

Não envie a chave real para o repositório. O arquivo `.env.example` contém apenas o nome da variável esperada.

## Uso

1. Adicione os currículos em PDF na raiz do projeto.
2. Ajuste o caminho dos arquivos no notebook, se necessário.
3. Revise os dados da vaga em `vagas.csv`.
4. Execute as células na ordem.
5. Consulte o resultado em `curriculos.json`.

O notebook organiza cada candidato com informações como:

- nome e área profissional;
- resumo do perfil;
- competências técnicas;
- formação;
- perguntas sugeridas para entrevista;
- pontos fortes;
- áreas de desenvolvimento;
- considerações importantes;
- recomendação final;
- pontuação de aderência à vaga.

## Exemplo de resultado

O projeto já inclui uma análise de exemplo para o candidato Thomas A. Anderson. O resultado mostra aderência à vaga de Desenvolvedor(a) Full Stack e registra, entre outros dados:

- habilidades técnicas extraídas;
- perguntas personalizadas para entrevista;
- pontos fortes e desalinhamentos;
- recomendações e considerações para contratação.

Os exemplos presentes nos arquivos são dados fictícios ou de demonstração.

## Estrutura do projeto

A estrutura atual da raiz do projeto é:

```text
proj03-rh/
├── LLMs para empresas e negócios - Recursos Humanos.ipynb
├── app03.py
├── utils_proj03.py
├── curriculos.json
├── vagas.csv
├── Currículo1.pdf
├── Currículo2.pdf
├── Currículo3.pdf
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

- `app03.py`: interface web em Streamlit.
- `utils_proj03.py`: funções compartilhadas de leitura de PDFs, integração com a LLM e persistência dos dados.
- `LLMs para empresas e negócios - Recursos Humanos.ipynb`: execução principal do estudo e análise dos currículos.
- `curriculos.json`: resultados estruturados gerados pela aplicação.
- `vagas.csv`: dados da vaga utilizados pela interface.
- `Currículo1.pdf`, `Currículo2.pdf` e `Currículo3.pdf`: currículos de exemplo.
- `package.json` e `package-lock.json`: dependências Node.js usadas para o túnel local `localtunnel`.
- `.env.example`: modelo da variável de ambiente da chave da Groq.

Os diretórios locais `venv/`, `node_modules/` e `__pycache__/` são ambientes ou caches gerados durante a execução e não representam a organização dos arquivos-fonte do projeto.

## Cuidados e boas práticas

- revise os dados pessoais antes de compartilhar resultados;
- evite decisões automatizadas sem validação humana;
- use critérios transparentes e auditáveis;
- confirme conformidade com a LGPD e as políticas internas;
- não armazene credenciais em notebooks ou arquivos versionados;
- monitore vieses e limitações dos modelos de linguagem.
