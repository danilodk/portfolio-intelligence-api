# 📊 API Inteligência de Portfólio

> **Plataforma de Gestão de Portfólio & Análise de Segurança**
>
> API REST Full Stack pronta para produção. Rastreamento em tempo real de investimentos, análise de risco e auditoria de segurança dos mercados financeiros brasileiros (FIIs, ações, CDI).

---

## 🎯 Principais Características

✅ **Rastreamento de Portfólio em Tempo Real** - Monitoramento de FIIs, ações e investimentos de renda fixa
✅ **Motor de Análise de Risco** - Avaliação completa de portfólio com métricas de risco
✅ **Auditoria de Segurança** - Varredura de vulnerabilidades e verificação de conformidade
✅ **Foco no Mercado Brasileiro** - Rastreamento de CDI, gestão de FII, otimização de ações
✅ **API RESTful** - Endpoints prontos para produção com documentação completa
✅ **Otimização de Banco de Dados** - Consultas SQL eficientes para grande volume de dados
✅ **Boas Práticas de Segurança** - Validação de entrada, proteção contra XSS, autenticação segura

---

## 🛠️ Stack Tecnológico

### Backend
- **Node.js** + **Express.js** - Framework para API RESTful
- **Python** - Análise de dados e varredura de segurança
- **SQLite / MySQL** - Armazenamento de dados persistente

### Segurança & Deploy
- **SSL/TLS** - Comunicações criptografadas
- **JWT** - Autenticação baseada em token
- **CORS** - Validação de requisições entre origens

---

## 📈 Endpoints da API

### Gestão de Portfólio
```bash
GET    /api/portfolio          # Obter portfólio do usuário
POST   /api/portfolio          # Adicionar investimento
PUT    /api/portfolio/:id      # Atualizar investimento
DELETE /api/portfolio/:id      # Remover investimento
```

### Dados de Mercado
```bash
GET /api/market/fii/:ticker    # Informações sobre FII
GET /api/market/stock/:symbol  # Dados de ação
GET /api/market/cdi            # Taxas de CDI
```

### Análise de Segurança
```bash
POST /api/security/scan        # Auditoria de segurança do portfólio
GET  /api/security/report      # Relatório de conformidade
```

---

## 🚀 Início Rápido

### Pré-requisitos
- Node.js 14+
- Python 3.8+
- MySQL/SQLite3

### Instalação
```bash
# Clonar repositório
git clone https://github.com/danilodk/portfolio-intelligence-api.git
cd portfolio-intelligence-api

# Instalar dependências
npm install

# Configurar variáveis de ambiente
cp .env.example .env
# Editar .env com suas credenciais do banco de dados

# Executar migrações do banco de dados
npm run migrate

# Iniciar o servidor
npm start
```

### Variáveis de Ambiente
```env
DATABASE_URL=mysql://user:password@localhost:3306/portfolio_db
JWT_SECRET=sua_chave_secreta_super_segura
NODE_ENV=production
PORT=3000
```

---

## 💡 Exemplos de Uso

### Adicionar Ação ao Portfólio
```javascript
POST /api/portfolio
Content-Type: application/json
Authorization: Bearer SEU_TOKEN

{
  "type": "stock",
  "symbol": "ITSA4",
  "quantity": 100,
  "purchase_price": 10.50,
  "purchase_date": "2025-01-15"
}
```

### Obter Análise de Risco do Portfólio
```javascript
GET /api/portfolio/risk-assessment
Authorization: Bearer SEU_TOKEN

Resposta:
{
  "total_value": 15234.50,
  "risk_level": "médio",
  "diversification_score": 7.5/10,
  "recommendations": [...]
}
```

---

## 🔒 Segurança

- ✅ Validação de entrada em todos os endpoints
- ✅ Prevenção de injeção SQL com consultas parametrizadas
- ✅ Proteção contra XSS com escape de HTML
- ✅ Tokens CSRF para operações que modificam dados
- ✅ Limite de taxa para prevenir abuso
- ✅ Auditorias de segurança regulares

---

## 📊 Estrutura do Banco de Dados

```sql
CREATE TABLE portfolios (
  id INT PRIMARY KEY AUTO_INCREMENT,
  user_id INT NOT NULL,
  total_value DECIMAL(12,2),
  last_updated TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE investments (
  id INT PRIMARY KEY AUTO_INCREMENT,
  portfolio_id INT NOT NULL,
  type ENUM('stock', 'fii', 'fixed_income'),
  symbol VARCHAR(10),
  quantity INT,
  purchase_price DECIMAL(10,2),
  current_price DECIMAL(10,2),
  FOREIGN KEY (portfolio_id) REFERENCES portfolios(id)
);
```

---

## 🧪 Testes

```bash
# Executar testes unitários
npm test

# Executar testes de integração
npm run test:integration

# Gerar relatório de cobertura
npm run test:coverage
```

---

## 📈 Otimização de Performance

- Cache de consultas no banco de dados com Redis
- Compressão de respostas da API (gzip)
- Paginação para conjuntos grandes de dados
- Pool de conexões para eficiência do banco de dados
- Operações assíncronas para não bloquear requisições

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Por favor:

1. Faça fork do repositório
2. Crie uma branch para sua feature (`git checkout -b feature/MinhaFeature`)
3. Confirme suas mudanças (`git commit -m 'Adiciona MinhaFeature'`)
4. Envie para a branch (`git push origin feature/MinhaFeature`)
5. Abra um Pull Request

---

## 📝 Licença

Licença MIT - sinta-se livre para usar em seus projetos

---

## 👨‍💻 Autor

**Danilo Araujo** | Desenvolvedor Full Stack
- 🔗 [LinkedIn](https://www.linkedin.com/in/danilo-ara%C3%BAjo-3592501b8/)
- 🐙 [GitHub](https://github.com/danilodk)
- 📧 damdanilo2020@icloud.com
- 📱 (11) 99682-2641

---

**⭐ Se achou este projeto útil, considere dar uma estrela!**
