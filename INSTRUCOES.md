# 📚 Instruções de Uso - Tradutor de Artigos Técnicos

## 🚀 Início Rápido

### 1. Configuração Inicial

1. **Instale as dependências**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Configure o Azure Translator**:
   - Acesse o [Portal do Azure](https://portal.azure.com)
   - Crie um recurso "Translator"
   - Copie as credenciais

3. **Crie o arquivo .env**:
   ```env
   AZURE_TRANSLATOR_KEY=sua_chave_aqui
   AZURE_TRANSLATOR_ENDPOINT=https://seu-recurso.cognitiveservices.azure.com/
   AZURE_TRANSLATOR_REGION=sua_regiao_aqui
   SECRET_KEY=sua_chave_secreta_aqui
   ```

4. **Execute a aplicação**:
   ```bash
   python run.py
   ```

### 2. Usando o Tradutor

#### Interface Principal

1. **Selecione os idiomas**:
   - **Idioma de Origem**: Escolha o idioma do texto original
   - **Idioma de Destino**: Escolha para qual idioma traduzir

2. **Insira o texto**:
   - Cole o artigo técnico na área "Texto Original"
   - Ou use o botão de upload para carregar um arquivo

3. **Configure as opções**:
   - ✅ **Preservar Formatação**: Mantém código, markdown, etc.
   - ⚙️ **Configurações avançadas** (em desenvolvimento)

4. **Traduza**:
   - Clique em "Traduzir" ou use `Ctrl + Enter`
   - Aguarde o processamento
   - Veja o resultado na área "Texto Traduzido"

#### Funcionalidades Avançadas

##### 📋 Upload de Arquivos
- Clique no botão de upload (📤)
- Selecione arquivos `.txt` ou `.md`
- O conteúdo será carregado automaticamente

##### 📊 Estatísticas
- **Caracteres**: Contagem em tempo real
- **Palavras**: Número de palavras no texto
- **Tempo de Tradução**: Duração do processo

##### 📋 Ações do Texto
- **Colar**: `Ctrl + V` ou botão de colar
- **Copiar**: Botão de copiar no texto traduzido
- **Download**: Salvar tradução em arquivo `.txt`
- **Limpar**: Limpar todos os textos (`Ctrl + K`)

#### Atalhos de Teclado

| Atalho | Ação |
|--------|------|
| `Ctrl + Enter` | Traduzir texto |
| `Ctrl + K` | Limpar todos os textos |
| `Ctrl + V` | Colar texto |
| `Ctrl + C` | Copiar texto traduzido |

## 🔧 Configuração Detalhada

### Variáveis de Ambiente

| Variável | Descrição | Exemplo |
|----------|-----------|---------|
| `AZURE_TRANSLATOR_KEY` | Chave de API do Azure | `abc123def456...` |
| `AZURE_TRANSLATOR_ENDPOINT` | URL do serviço | `https://meu-recurso.cognitiveservices.azure.com/` |
| `AZURE_TRANSLATOR_REGION` | Região do recurso | `brazilsouth` |
| `SECRET_KEY` | Chave secreta Flask | `minha-chave-secreta` |
| `DEFAULT_SOURCE_LANGUAGE` | Idioma padrão origem | `en` |
| `DEFAULT_TARGET_LANGUAGE` | Idioma padrão destino | `pt` |

### Idiomas Suportados

| Código | Idioma |
|--------|--------|
| `pt` | Português |
| `en` | Inglês |
| `es` | Espanhol |
| `fr` | Francês |
| `de` | Alemão |
| `it` | Italiano |
| `ru` | Russo |
| `ja` | Japonês |
| `ko` | Coreano |
| `zh` | Chinês |
| `ar` | Árabe |

## 🛠️ Solução de Problemas

### Problemas Comuns

#### ❌ "Azure Translator não configurado"
**Solução**:
1. Verifique se o arquivo `.env` existe
2. Confirme se as variáveis estão corretas
3. Teste as credenciais no portal do Azure

#### ❌ "Erro na tradução"
**Possíveis causas**:
- Texto muito longo (>50.000 caracteres)
- Idioma não suportado
- Problema de conectividade

**Solução**:
1. Divida textos longos em partes menores
2. Verifique se os idiomas estão corretos
3. Teste sua conexão com a internet

#### ❌ "Erro ao carregar arquivo"
**Solução**:
- Use apenas arquivos `.txt` ou `.md`
- Verifique se o arquivo não está corrompido
- Tente copiar e colar o conteúdo manualmente

### Logs e Debug

Para ver logs detalhados:
```bash
python app.py
```

Logs importantes:
- ✅ "Azure Translator inicializado"
- ✅ "Tradução concluída"
- ❌ "Erro na tradução: [detalhes]"

## 📈 Dicas de Uso

### Para Melhores Resultados

1. **Textos bem estruturados**:
   - Use parágrafos claros
   - Mantenha formatação consistente
   - Evite texto muito denso

2. **Terminologia técnica**:
   - O sistema já preserva termos comuns
   - Termos específicos podem ser adicionados ao dicionário
   - Use aspas para destacar termos importantes

3. **Formatação**:
   - ✅ Marque "Preservar Formatação" para código
   - ✅ Use markdown para melhor estrutura
   - ✅ Blocos de código são preservados automaticamente

### Casos de Uso Ideais

- 📄 **Documentação técnica**
- 📚 **Artigos acadêmicos**
- 💻 **Tutoriais de programação**
- 📖 **Manuais de software**
- 🔬 **Papers científicos**

## 🔒 Segurança e Privacidade

### Dados Processados
- ✅ Textos são processados apenas durante a tradução
- ✅ Nenhum dado é armazenado permanentemente
- ✅ Comunicação segura com Azure (HTTPS)

### Recomendações
- ⚠️ Não traduza informações confidenciais
- ⚠️ Verifique traduções importantes manualmente
- ⚠️ Mantenha suas chaves de API seguras

## 📞 Suporte

### Recursos de Ajuda
- 📖 [Documentação completa](README.md)
- 🐛 [Reportar problemas](link-para-issues)
- 💬 [Discussões da comunidade](link-para-discussions)

### Contato
- 📧 Email: suporte@exemplo.com
- 💬 Discord: [Link do servidor]
- 📱 WhatsApp: [Número de contato]

---

**🎉 Agora você está pronto para usar o Tradutor de Artigos Técnicos!**

Para dúvidas específicas, consulte a documentação completa ou entre em contato com o suporte.
