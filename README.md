# 🤖 API Manus - Integração iPhone via Siri

**Controle financeiro por voz que atualiza planilha automaticamente**

## 🎯 **O que faz**

Esta API permite que você anote gastos financeiros usando apenas a voz através da Siri do iPhone. Os dados são processados automaticamente e inseridos na sua planilha de controle financeiro.

### ✨ **Funcionalidades**

- 🗣️ **Reconhecimento de voz** via Siri
- 🧠 **Processamento inteligente** de linguagem natural
- 🏷️ **Categorização automática** de gastos
- 📊 **Inserção direta** na planilha Excel
- 🔒 **Backup automático** de segurança

## 🚀 **Como usar**

### 📱 **No iPhone:**

1. **Configure o atalho** da Siri (instruções abaixo)
2. **Fale com a Siri**: "Ei Siri, Comando Manus"
3. **Diga o gasto**: "Gastei 100 reais no mercado"
4. **Confirmação**: "Pronto, anotado via Manus! ✅"

### 🎤 **Exemplos de comandos:**

- `"Gastei 100 reais no mercado"` → MORADIA
- `"Gasolina 250 reais"` → TRANSPORTE  
- `"Beckercard 150 reais"` → LUCAS
- `"Luz 200 reais dia 10"` → MORADIA (dia 10)

## 🏷️ **Categorias automáticas**

| Palavra-chave | Categoria | Exemplos |
|---------------|-----------|----------|
| mercado, supermercado | MORADIA | "mercado 100 reais" |
| gasolina, combustível | TRANSPORTE | "gasolina 250 reais" |
| beckercard, becker | LUCAS | "beckercard 150 reais" |
| bradescocard, bradesco | LUCAS | "bradesco 200 reais" |
| nubank | LUCAS | "nubank 300 reais" |
| luz, energia | MORADIA | "luz 180 reais" |
| faculdade | EDUCAÇÃO | "faculdade 183 reais" |
| farmácia, remédio | SAÚDE | "farmácia 50 reais" |

## 🔗 **Endpoints da API**

### `GET /`
Página inicial com informações da API

### `POST /webhook`
Endpoint principal para receber comandos do iPhone

**Exemplo de uso:**
```json
{
  "comando": "gastei 100 reais no mercado"
}
```

**Resposta:**
```json
{
  "success": true,
  "message": "Pronto, anotado via Manus! ✅",
  "detalhes": {
    "descricao": "Mercado",
    "categoria": "MORADIA",
    "valor": "R$ 100,00",
    "data": "20/09/2025"
  }
}
```

### `GET /status`
Verificar status da API

### `POST /test`
Testar processamento sem salvar na planilha

## 📱 **Configuração no iPhone**

### 1️⃣ **Abrir o App "Atalhos"**
- Procure por "Shortcuts" ou "Atalhos" no iPhone

### 2️⃣ **Criar Novo Atalho**
1. Toque em **"+"** (Criar Atalho)
2. Toque em **"Adicionar Ação"**

### 3️⃣ **Configurar Entrada de Voz**
1. Pesquise por **"Texto"**
2. Adicione **"Pedir Entrada"**
3. Configure:
   - **Prompt**: "Qual foi o gasto?"
   - **Tipo de Entrada**: Texto

### 4️⃣ **Configurar Chamada da API**
1. Pesquise por **"Web"**
2. Adicione **"Obter Conteúdo de URL"**
3. Configure:
   - **URL**: `https://sua-api.onrender.com/webhook`
   - **Método**: POST
   - **Cabeçalhos**: `Content-Type: application/json`
   - **JSON**:
     ```json
     {
       "comando": "[Texto Fornecido]"
     }
     ```

### 5️⃣ **Configurar Resposta**
1. Adicione **"Obter Valor do Dicionário"**
   - **Chave**: `message`
2. Adicione **"Falar Texto"**
   - **Texto**: Valor do Dicionário

### 6️⃣ **Configurar Siri**
1. **Nome**: "Comando Manus"
2. **Adicionar à Siri**: "Comando Manus"

## 🛠️ **Deploy**

### **Render.com (Recomendado)**

1. **Fork este repositório**
2. **Conecte no Render.com**
3. **Deploy automático** ativado
4. **Configure variáveis** se necessário

### **Heroku**

```bash
git clone https://github.com/seu-usuario/manus-api-iphone.git
cd manus-api-iphone
heroku create sua-app
git push heroku main
```

### **Local**

```bash
git clone https://github.com/seu-usuario/manus-api-iphone.git
cd manus-api-iphone
pip install -r requirements.txt
python app.py
```

## 🔧 **Desenvolvimento**

### **Estrutura do projeto:**

```
manus-api-iphone/
├── app.py              # Aplicação principal
├── requirements.txt    # Dependências Python
├── README.md          # Este arquivo
└── .gitignore         # Arquivos ignorados pelo Git
```

### **Tecnologias utilizadas:**

- **Flask** - Framework web Python
- **Flask-CORS** - Suporte a CORS
- **openpyxl** - Manipulação de planilhas Excel
- **Gunicorn** - Servidor WSGI para produção

## 📊 **Monitoramento**

### **Logs da aplicação:**
```bash
# Ver logs no Render
render logs -s seu-servico

# Ver logs localmente
tail -f app.log
```

### **Teste de saúde:**
```bash
curl https://sua-api.onrender.com/status
```

## 🤝 **Contribuição**

1. **Fork** o projeto
2. **Crie** uma branch para sua feature
3. **Commit** suas mudanças
4. **Push** para a branch
5. **Abra** um Pull Request

## 📄 **Licença**

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

## 🆘 **Suporte**

- **Issues**: [GitHub Issues](https://github.com/seu-usuario/manus-api-iphone/issues)
- **Documentação**: Este README
- **Exemplos**: Pasta `examples/`

---

**🎯 Desenvolvido com ❤️ pela equipe Manus**

*Transformando controle financeiro em uma conversa simples com a Siri!* 📱✨
