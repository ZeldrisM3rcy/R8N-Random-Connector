# 🎲 Random Connector for n8n

Este projeto implementa um **conector personalizado (Custom Node)** para o [n8n](https://n8n.io/), que gera números aleatórios usando a API do [Random.org](https://www.random.org/).

O node se chama **Random** e possui uma única operação:  
👉 **True Random Number Generator**

---

## 📋 Funcionalidades
- Recebe dois parâmetros: **Min** e **Max** (números inteiros).
- Gera um número aleatório no intervalo `[Min, Max]` (inclusive).
- Usa a API oficial do Random.org.
- Inclui **ícone SVG personalizado**.
- Suporte a execução em ambiente **Docker + PostgreSQL**.

---

## ⚙️ Pré-requisitos
- [Node.js 22 LTS](https://nodejs.org/)
- [Docker](https://docs.docker.com/get-docker/) + [Docker Compose](https://docs.docker.com/compose/)
- Git (para clonar o repositório)

---

## 🚀 Como rodar localmente

### 1. Clonar o repositório
```bash
git clone https://github.com/seu-usuario/n8n-random-connector.git
cd n8n-random-connector
```

### 2. Instalar dependências
```bash
npm install
```

### 3. Subir o ambiente com Docker
```bash
docker compose up -d
```

### 4. Acessar o n8n
Abra no navegador:
```
http://localhost:5678
```

---

## 🧩 Como usar o Node Random
1. Dentro do n8n, crie um **novo workflow**.
2. Procure pelo node **Random**.
3. Configure os parâmetros:
   - **Min** → valor mínimo.
   - **Max** → valor máximo.
4. Execute o workflow → será retornado um número aleatório.

Exemplo de retorno:
```json
{
  "randomNumber": 42,
  "min": 1,
  "max": 100
}
```

---

## 🛠️ Estrutura do projeto
```
.
├── docker-compose.yml     # Infraestrutura do n8n + Postgres
├── nodes/
│   └── Random/
│       ├── Random.node.ts # Implementação do conector
│       └── random.svg     # Ícone SVG
├── README.md              # Documentação
└── package.json           # Configurações do Node.js
```

---

## 🧪 Testes
Atualmente o node pode ser testado diretamente dentro do **n8n**, criando workflows que utilizem o conector.

Para validar:
1. Defina `Min = 1` e `Max = 10`.
2. Execute várias vezes → verifique que os números variam e sempre estão dentro do intervalo.

---

## 📦 Publicação
Caso queira empacotar o node:
```bash
npm run build
```
E publique no npm ou repositório privado conforme necessidade.

---

## 📝 Observações
- O conector foi implementado em **TypeScript** seguindo as melhores práticas da documentação oficial do n8n.
- Utiliza a API `https://www.random.org/integers/` com parâmetros dinâmicos.

---

## 👨‍💻 Autor
- Nome: *[Seu Nome]*  
- Email: *[Seu Email]*  
- GitHub: [@seu-usuario](https://github.com/seu-usuario)
