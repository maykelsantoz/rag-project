# RAG Project - Sistema de Recuperação Aumentada por Geração

Este projeto implementa um sistema de **Retrieval-Augmented Generation (RAG)** simples em Python, utilizando LangChain, OpenAI e FAISS para processar documentos PDF e responder perguntas de forma inteligente baseada no conteúdo dos documentos.

## 🚀 Funcionalidades

- **Carregamento de PDFs**: Suporte para carregar e processar documentos PDF usando PyPDFLoader.
- **Divisão de Texto**: Fragmentação inteligente do texto em chunks menores para melhor processamento.
- **Embeddings com OpenAI**: Geração de embeddings vetoriais usando modelos da OpenAI.
- **Banco Vetorial FAISS**: Armazenamento e busca eficiente de vetores similares.
- **Respostas Contextuais**: Sistema de perguntas e respostas que utiliza apenas o contexto relevante do documento.
- **Interface Simples**: Funções `train()` para indexar documentos e `retrieval(pergunta)` para consultar.

## 📋 Pré-requisitos

- **Python 3.13+**
- **Chave da API OpenAI**: Você precisa de uma chave válida da OpenAI para usar os modelos de embeddings e chat.
- **Arquivo PDF**: Um documento PDF chamado `trt.pdf` deve estar na raiz do projeto (ou ajuste o caminho no código).

## 🛠️ Instalação

### Usando UV (Recomendado)

Este projeto utiliza [UV](https://github.com/astral-sh/uv) para gerenciamento de dependências e ambientes virtuais.

1. **Instale o UV** (se não tiver):
   ```bash
   # No Windows (PowerShell)
   winget install astral-sh.uv
   # Ou via pip
   pip install uv
   ```

2. **Clone ou baixe o repositório**:
   ```bash
   git clone https://github.com/seu-usuario/rag-project.git
   cd rag-project
   ```

3. **Instale as dependências**:
   ```bash
   uv sync
   ```

### Usando Pip (Alternativo)

Se preferir usar pip diretamente:

1. **Crie um ambiente virtual**:
   ```bash
   python -m venv .venv
   # No Windows
   .venv\Scripts\activate
   # No Linux/Mac
   source .venv/bin/activate
   ```

2. **Instale as dependências**:
   ```bash
   pip install -r requirements.txt
   ```

## ⚙️ Configuração

1. **Configure sua chave da OpenAI**:

   Crie um arquivo `.env` na raiz do projeto:
   ```
   OPENAI_API_KEY=sua-chave-aqui
   ```

2. **Adicione seu PDF**:

   Coloque seu documento PDF na raiz do projeto com o nome `trt.pdf`, ou modifique a variável `caminho_pdf` no código.

## 📖 Uso

### Execução Básica

Para usar o sistema, importe as funções do `app.py`:

```python
from app import train, retrieval

# Primeiro, treine o modelo com seu PDF
train()

# Depois, faça perguntas
resposta = retrieval("Qual é o conteúdo principal do documento?")
print(resposta)
```

### Exemplo Completo

```python
import os
from app import train, retrieval

# Verificar se o banco já existe
if not os.path.exists("banco_faiss"):
    print("Treinando o modelo...")
    train()
    print("Treinamento concluído!")

# Fazer uma pergunta
pergunta = "Resuma os pontos principais sobre direitos trabalhistas."
resposta = retrieval(pergunta)
print(f"Pergunta: {pergunta}")
print(f"Resposta: {resposta}")
```

### Usando UV para Executar

```bash
# Executar diretamente
uv run python app.py

# Ou executar um script personalizado
uv run python -c "from app import train, retrieval; train(); print(retrieval('Sua pergunta aqui'))"
```

## 🏗️ Estrutura do Projeto

```
rag-project/
├── app.py                 # Código principal do sistema RAG
├── pyproject.toml         # Configuração do projeto (UV)
├── requirements.txt       # Dependências (para pip)
├── .env                   # Arquivo de configuração (não versionado)
├── trt.pdf               # Documento PDF para processamento
├── banco_faiss/          # Banco vetorial FAISS (gerado automaticamente)
│   └── index.faiss
└── README.md             # Este arquivo
```

## 🔧 Arquivos de Configuração

- **pyproject.toml**: Define as dependências e configurações do projeto para UV.
- **requirements.txt**: Lista de dependências para instalação via pip.
- **.env**: Arquivo de variáveis de ambiente (adicione à .gitignore).

## 📚 Dependências Principais

- **langchain**: Framework para aplicações de IA
- **langchain-openai**: Integração com OpenAI
- **langchain-community**: Componentes comunitários
- **faiss-cpu**: Biblioteca de busca vetorial
- **pypdf**: Leitor de PDFs
- **python-dotenv**: Gerenciamento de variáveis de ambiente
- **tiktoken**: Tokenização para OpenAI

## 🤝 Contribuição

Contribuições são bem-vindas! Sinta-se à vontade para:

1. Abrir issues para reportar bugs ou sugerir melhorias
2. Enviar pull requests com correções ou novas funcionalidades
3. Melhorar a documentação

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo LICENSE para mais detalhes.

## ⚠️ Avisos

- **Custos da OpenAI**: O uso deste sistema gera custos na API da OpenAI. Monitore seu uso.
- **Privacidade**: Não envie documentos sensíveis, pois são processados pela API da OpenAI.
- **Limitações**: O sistema responde apenas com base no contexto do documento carregado.

---

Desenvolvido com ❤️ usando Python, LangChain e OpenAI.
