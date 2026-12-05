# LUMINA Tech — E-commerce de Eletrônicos

A **LUMINA Tech** é uma plataforma moderna de e-commerce especializada em eletrônicos, desenvolvida com **Angular 19** e integrada à API pública **DummyJSON**. O projeto foi criado como uma solução completa para demonstrar as melhores práticas de desenvolvimento web moderno.

> **Demo / site:** https://erickrochanascimento.github.io/HTMLCSS-SPRINT4/

## Sobre

O projeto foca em oferecer uma experiência de compra intuitiva e segura, utilizando uma arquitetura modular e escalável. A plataforma permite que os usuários naveguem por catálogos, realizem buscas avançadas e acompanhem estatísticas através de um dashboard administrativo robusto.

### Diferenciais técnicos

- **Arquitetura Modular:** organização limpa e eficiente dos componentes.
- **Gerenciamento de Estado:** controle fluido dos dados da aplicação.
- **Segurança:** proteção de rotas administrativas e controle de sessão.
- **Visualização de Dados:** gráficos interativos para análise de vendas.

## Funcionalidades

### Catálogo de Produtos

Navegação completa por categorias como smartphones, laptops e tablets. Inclui filtros por marca (Samsung, Apple) e um sistema de busca em tempo real integrado à API DummyJSON.

### Autenticação e Cadastro

Sistema completo de login e cadastro com persistência em `LocalStorage`, validação de credenciais e controle rigoroso de sessão.

### Painel de Pedidos

Área exclusiva "Meus Pedidos" para usuários autenticados, permitindo a visualização do histórico de compras com detalhes de produtos, preços e datas.

### Dashboard Administrativo

Painel de vendas avançado com gráficos interativos via **Chart.js**, exibindo:

- Receita total.
- Produtos mais vendidos.
- Análise detalhada por categoria e marca.

### Controle de Acesso

Implementação de **Route Guards (AdminGuard)** para proteger áreas sensíveis, garantindo que apenas administradores autorizados (`admin@email.com`) acessem o dashboard.

### Design Responsivo

Interface adaptável para qualquer dispositivo, utilizando componentes reutilizáveis como Header, Footer e Cards de Produto.

## Tecnologias

| Tecnologia | Descrição |
| :--- | :--- |
| **Angular 19.2.19** | Framework principal para o desenvolvimento SPA. |
| **TypeScript** | Linguagem base para um código mais seguro e tipado. |
| **RxJS** | Programação reativa para lidar com fluxos de dados. |
| **CSS3** | Estilização modular e design responsivo. |
| **Chart.js** | Biblioteca para criação de gráficos dinâmicos. |
| **DummyJSON** | API externa para consumo de dados reais de produtos. |

## Pré-requisitos

- Node.js 20+ e npm
- Angular CLI 19

## Como rodar / visualizar

Para visualizar a versão publicada, acesse: https://erickrochanascimento.github.io/HTMLCSS-SPRINT4/

Para rodar localmente:

```bash
git clone https://github.com/ErickRochaNascimento/LUMINA_Tech.git
cd LUMINA_Tech
npm install
ng serve
```

Depois, acesse `http://localhost:4200` no navegador.

## Autor

**Erick Rocha Luciano Nascimento** — Análise e Desenvolvimento de Sistemas (IFBA)
- GitHub: https://github.com/ErickRochaNascimento
- LinkedIn: https://www.linkedin.com/in/erickrochanascimento
