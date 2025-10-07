#  FinTrack — Sistema de Gestão Financeira

FinTrack é uma aplicação web inovadora para **gestão financeira pessoal**, desenvolvida com **Supabase (back-end e banco de dados)** e **Lovable (front-end visual)**.  
O sistema permite que o usuário registre **ganhos e gastos**, visualize **resumos financeiros automáticos** e acompanhe suas finanças de forma prática e segura.

---

##  Tecnologias Utilizadas

| Camada | Ferramenta | Descrição |
|---------|-------------|-----------|
|  Back-end | **Supabase** | Banco de dados PostgreSQL + API REST automática |
|  Lógica de Negócio | **Funções e Views SQL** | Cálculo de saldos, médias e inserções seguras |
|  Front-end | **Lovable** | Construtor visual para interface e conexão via API |
|  Deploy | **Lovable Cloud** | Publicação e hospedagem do site conectado ao Supabase |

---

##  Estrutura do Banco de Dados (Supabase)

O banco foi modelado em conformidade com a **3ª Forma Normal (3FN)**, garantindo integridade e eficiência.

### Tabela `users`
| Campo | Tipo | Descrição |
|--------|------|------------|
| id | UUID (PK) | Identificador do usuário |
| name | text | Nome completo |
| email | text | E-mail de login |
| created_at | timestamp | Data de criação da conta |

---

### Tabela `transactions`
| Campo | Tipo | Descrição |
|--------|------|------------|
| id | serial (PK) | Identificador da transação |
| user_id | UUID (FK) | Referência ao usuário |
| type | text | Tipo da transação: `ganho` ou `gasto` |
| category | text | Categoria (ex: salário, alimentação) |
| amount | numeric | Valor da transação |
| date | date | Data da transação |

**Relacionamento:**  
`users (1) --- (N) transactions`

---

## View: `finance_summary`

A view `finance_summary` resume automaticamente os dados financeiros de cada usuário.

```sql
CREATE OR REPLACE VIEW finance_summary AS
SELECT 
  u.id AS user_id,
  u.name,
  SUM(CASE WHEN t.type='ganho' THEN t.amount ELSE 0 END) AS total_ganhos,
  SUM(CASE WHEN t.type='gasto' THEN t.amount ELSE 0 END) AS total_gastos,
  (SUM(CASE WHEN t.type='ganho' THEN t.amount ELSE 0 END) -
   SUM(CASE WHEN t.type='gasto' THEN t.amount ELSE 0 END)) AS saldo,
  AVG(CASE WHEN t.type='ganho' THEN t.amount END) AS media_ganhos,
  AVG(CASE WHEN t.type='gasto' THEN t.amount END) AS media_gastos
FROM users u
LEFT JOIN transactions t ON u.id = t.user_id
GROUP BY u.id, u.name;

Função RPC: insert_transaction

A função insert_transaction é chamada pelo Lovable para inserir transações no banco.

CREATE OR REPLACE FUNCTION insert_transaction(
  p_user_id UUID,
  p_type TEXT,
  p_category TEXT,
  p_amount NUMERIC,
  p_date DATE
)
RETURNS void AS $$
BEGIN
  IF p_amount <= 0 THEN
    RAISE EXCEPTION 'O valor deve ser maior que zero';
  END IF;

  INSERT INTO transactions (user_id, type, category, amount, date)
  VALUES (p_user_id, p_type, p_category, p_amount, p_date);
END;
$$ LANGUAGE plpgsql;

onexão Lovable → Supabase

O front-end do Lovable consome os endpoints REST do Supabase:

Operação	Endpoint	Método	Descrição
Listar transações	/rest/v1/transactions	GET	Lista registros
Criar transação	/rest/v1/rpc/insert_transaction	POST	Insere via função RPC
Resumo financeiro	/rest/v1/finance_summary	GET	Mostra totais e médias
Headers obrigatórios
Authorization: Bearer <SUA_ANON_KEY>
Content-Type: application/json

Telas do Sistema (Lovable)

Dashboard principal: cards de saldo, ganhos e gastos

Nova transação: formulário conectado à função insert_transaction

Resumo por categoria: gráfico conectado à view finance_summary

Estrutura do Repositório
fintrack-supabase-lovable/
│
├── README.md
├── schema.sql         # Script de criação das tabelas, view e função
├── seed.sql           # Script opcional para popular dados de exemplo
└── /prints            # Prints das telas do Lovable

Deploy

Banco e API: hospedados no Supabase

Front-end: publicado via Lovable Cloud

Link do deploy:https://coin-compass-tech.lovable.app/

Autor

Desenvolvido por João Victor Vilarinho
💼 Projeto acadêmico — integração Supabase + Lovable
📅 2025<img width="727" height="803" alt="Captura de tela 2025-10-07 193831" src="https://github.com/user-attachments/assets/c719d673-870f-464c-94d3-a6469bbd1e3c" />
<img width="1418" height="664" alt="Captura de tela 2025-10-07 193814" src="https://github.com/user-attachments/assets/ccb0caf4-4368-41a3-9838-bb3f36cf0e15" />
<img width="1424" height="882" alt="Captura de tela 2025-10-07 193751" src="https://github.com/user-attachments/assets/ecf99416-b6cc-4fda-afde-fa7cc27de57a" />
<img width="1919" height="863" alt="Captura de tela 2025-10-07 193606" src="https://github.com/user-attachments/assets/decc6070-ec79-4980-98b2-09fb3b20e371" />

