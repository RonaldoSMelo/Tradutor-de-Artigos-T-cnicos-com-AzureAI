# Tradutor de Artigos Técnicos com Azure AI

Um tradutor avançado de artigos técnicos que utiliza os serviços de IA do Azure para preservar terminologia técnica e formatação durante a tradução.

## 🚀 Funcionalidades

- **Tradução Inteligente**: Utiliza o Azure AI Translator para traduções precisas
- **Preservação de Terminologia**: Mantém termos técnicos específicos durante a tradução
- **Preservação de Formatação**: Mantém blocos de código, formatação Markdown e estrutura do texto
- **Interface Web Intuitiva**: Interface moderna e responsiva
- **Múltiplos Idiomas**: Suporte para diversos idiomas de origem e destino
- **Upload de Arquivos**: Suporte para upload de arquivos de texto (.txt, .md)
- **Estatísticas em Tempo Real**: Contagem de caracteres, palavras e tempo de tradução
- **Atalhos de Teclado**: Suporte para atalhos para maior produtividade

## 🛠️ Tecnologias Utilizadas

- **Backend**: Python Flask
- **IA/ML**: Azure AI Translator
- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Framework CSS**: Bootstrap 5
- **Ícones**: Font Awesome 6

## 📋 Pré-requisitos

- Python 3.8 ou superior
- Conta no Azure com serviço Translator ativo
- Chaves de API do Azure Translator

## ⚙️ Instalação

1. **Clone o repositório**:
   ```bash
   git clone <url-do-repositorio>
   cd "Tradutor de Artigos Técnicos com AzureAI"
   ```

2. **Instale as dependências**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure as variáveis de ambiente**:
   - Copie o arquivo `.env.example` para `.env`
   - Preencha as configurações do Azure:
   ```env
   AZURE_TRANSLATOR_KEY=sua_chave_aqui
   AZURE_TRANSLATOR_ENDPOINT=https://seu-recurso.cognitiveservices.azure.com/
   AZURE_TRANSLATOR_REGION=sua_regiao_aqui
   SECRET_KEY=sua_chave_secreta_aqui
   ```

4. **Execute a aplicação**:
   ```bash
   python app.py
   ```

5. **Acesse a aplicação**:
   Abra seu navegador e acesse `http://localhost:5000`

## 🔧 Configuração do Azure

### Criando um recurso de Tradução no Azure

1. Acesse o [Portal do Azure](https://portal.azure.com)
2. Crie um novo recurso "Translator"
3. Anote a chave e o endpoint fornecidos
4. Configure a região apropriada

### Variáveis de Ambiente Necessárias

| Variável | Descrição | Exemplo |
|----------|-----------|---------|
| `AZURE_TRANSLATOR_KEY` | Chave de API do Azure Translator | `abc123def456...` |
| `AZURE_TRANSLATOR_ENDPOINT` | Endpoint do serviço | `https://meu-recurso.cognitiveservices.azure.com/` |
| `AZURE_TRANSLATOR_REGION` | Região do recurso | `brazilsouth` |
| `SECRET_KEY` | Chave secreta para Flask | `minha-chave-secreta` |

## 📖 Como Usar

### Interface Principal

1. **Selecione os idiomas**: Escolha o idioma de origem e destino
2. **Insira o texto**: Cole ou digite o artigo técnico na área de texto
3. **Configure opções**: Marque "Preservar Formatação" se necessário
4. **Traduza**: Clique em "Traduzir" ou use Ctrl+Enter

### Atalhos de Teclado

- `Ctrl + Enter`: Traduzir texto
- `Ctrl + K`: Limpar todos os textos

### Upload de Arquivos

- Clique no botão de upload
- Selecione arquivos .txt ou .md
- O conteúdo será carregado automaticamente

### Funcionalidades Avançadas

- **Preservação de Código**: Blocos de código são mantidos intactos
- **Terminologia Técnica**: Dicionário personalizável de termos técnicos
- **Estatísticas**: Contagem em tempo real de caracteres e palavras
- **Exportação**: Download do texto traduzido

## 🏗️ Estrutura do Projeto

```
Tradutor de Artigos Técnicos com AzureAI/
├── app.py                 # Aplicação principal Flask
├── config.py             # Configurações da aplicação
├── translator_service.py # Serviço de tradução
├── requirements.txt      # Dependências Python
├── .env.example         # Exemplo de variáveis de ambiente
├── README.md            # Documentação
├── templates/           # Templates HTML
│   └── index.html       # Interface principal
├── static/              # Arquivos estáticos
│   ├── css/
│   │   └── style.css    # Estilos personalizados
│   └── js/
│       └── app.js       # JavaScript da aplicação
└── data/                # Dados da aplicação
    └── technical_terms.json # Dicionário de termos técnicos
```

## 🔒 Segurança

- As chaves de API são armazenadas em variáveis de ambiente
- Não há armazenamento permanente de textos traduzidos
- Comunicação segura com os serviços do Azure

## 🚀 Deploy

### Local com Gunicorn

```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:5000 app:app
```

### Azure App Service

1. Configure as variáveis de ambiente no portal
2. Deploy via Git ou ZIP
3. Configure o startup command: `gunicorn -w 4 -b 0.0.0.0:8000 app:app`

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

## 🆘 Suporte

Para suporte e dúvidas:

- Abra uma issue no GitHub
- Consulte a documentação do [Azure Translator](https://docs.microsoft.com/en-us/azure/cognitive-services/translator/)
- Verifique os logs da aplicação para erros detalhados

## 📊 Monitoramento

A aplicação inclui:

- Endpoint de health check: `/health`
- Logs de erro detalhados
- Métricas de tempo de tradução
- Status da configuração do Azure

## 🔄 Atualizações Futuras

- [ ] Suporte a mais formatos de arquivo
- [ ] API REST completa
- [ ] Integração com outros serviços de IA
- [ ] Cache de traduções
- [ ] Interface de administração
- [ ] Suporte a tradução em lote
