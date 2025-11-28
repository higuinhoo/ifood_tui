<div align="center">

# 🍔 iFood TUI

### Interface de terminal em C para simular o fluxo completo do iFood

[![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)](https://en.wikipedia.org/wiki/C_(programming_language))

*Projeto TUI (Text User Interface) com persistência em arquivos binários*

[Começar](#-como-executar) • [Funcionalidades](#-funcionalidades) • [Estrutura](#-estrutura-do-projeto)

</div>

---

## 📋 Sumário

- [Visão Geral](#-visão-geral)
- [Funcionalidades](#-funcionalidades)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Como Executar](#-como-executar)
- [Fluxo do Cliente](#-fluxo-do-cliente)
- [Fluxo do Restaurante](#-fluxo-do-restaurante)
- [Persistência de Dados](#-persistência-de-dados)
- [Equipe](#-equipe)

---

## 🎯 Visão Geral

Sistema completo de pedidos de comida via terminal, simulando funcionalidades do iFood com:
- ✅ Cadastro e autenticação de clientes e restaurantes
- ✅ Gestão de cardápios e estoque
- ✅ Sistema de carrinho e favoritos
- ✅ Gerenciamento de pedidos em tempo real
- ✅ Persistência em arquivos binários (sem banco de dados)

> **⚠️ Importante**: Desenvolvido para ser compilado no Dev-C++. Adicione todos os arquivos `.c` e `.h` ao projeto via `Project → Add to Project`.

---

## ⚙️ Funcionalidades

### 👤 Para Clientes
- 🔐 Login e cadastro com gestão de perfil
- 🔍 Exploração de restaurantes por proximidade
- 🛒 Carrinho de compras inteligente
- ❤️ Sistema de favoritos
- 📍 Múltiplos endereços de entrega
- 📦 Histórico completo de pedidos
- 💳 Diversas formas de pagamento

### 🍽️ Para Restaurantes
- 🔑 Autenticação e perfil com localização
- 🍕 Cadastro e gestão de pratos
- 📊 Controle automático de estoque
- 🕒 Horários de funcionamento personalizáveis
- 📋 Acompanhamento de pedidos em tempo real
- 🔄 Atualização de status de entrega

---

## 📁 Estrutura do Projeto

```
ifood_tui/
├── 📄 main.c              # Menu principal e autenticação
├── 📄 structs.h           # Definições de estruturas
├── 📄 usuario.c/h         # Lógica completa do cliente
├── 📄 restaurante.c/h     # Gestão de restaurantes e pratos
├── 📄 horario.c/h         # Sistema de horários
├── 📄 arquivo.c/h         # Utilitários (geração de IDs)
├── 📄 Makefile.win        # Build para Windows
├── 🔨 ifood.exe           # Executável compilado
└── 💾 *.dat               # Arquivos de persistência
```

### 🔧 Módulos Principais

| Arquivo | Responsabilidade |
|---------|------------------|
| **main.c** | Menu inicial, login e cadastros |
| **usuario.c/h** | Todo fluxo do cliente (carrinho, pedidos, favoritos) |
| **restaurante.c/h** | Gestão de pratos e estoque |
| **horario.c/h** | Configuração de horários de funcionamento |
| **arquivo.c/h** | Geração de IDs e utilitários |
| **structs.h** | Todas as estruturas de dados |

---

## 🚀 Como Executar

### Pré-requisitos
- Dev-C++ 5.11+ ou MinGW com GCC
- Windows (ou ambiente compatível)

### Compilação

**Opção 1: Via Dev-C++**
1. Abra o Dev-C++
2. Crie um novo projeto
3. Adicione todos os arquivos `.c` e `.h` via `Project → Add to Project`
4. Compile com `Execute → Compile` (F9)

**Opção 2: Via Terminal (MinGW)**
```bash
mingw32-make -f Makefile.win
```

### Execução
```bash
./ifood.exe
```

---

## 🛒 Fluxo do Cliente

### 1️⃣ **Acesso**
- Login com credenciais existentes
- Cadastro de nova conta

### 2️⃣ **Menu Principal**
```
┌─────────────────────────────────┐
│   MENU DO CLIENTE               │
├─────────────────────────────────┤
│ 1 - Explorar restaurantes       │
│ 2 - Ver carrinho                │
│ 3 - Finalizar compra            │
│ 4 - Favoritos                   │
│ 5 - Meus pedidos                │
│ 6 - Gerenciar endereços         │
│ 7 - Restaurantes próximos       │
│ 0 - Sair                        │
└─────────────────────────────────┘
```

### 3️⃣ **Exploração e Compra**
- Navegue por restaurantes disponíveis
- Visualize cardápios com preços e disponibilidade
- Adicione itens ao carrinho (apenas um restaurante por vez)
- Escolha endereço de entrega
- Selecione forma de pagamento
- Confirme o pedido

### 4️⃣ **Recursos Adicionais**
- ❤️ **Favoritar pratos** para acesso rápido
- 📍 **Múltiplos endereços** com apelidos personalizados
- 📦 **Histórico** com status atualizado em tempo real
- 📍 **Proximidade** calculada por lat/long das regiões

---

## 🍽️ Fluxo do Restaurante

### 1️⃣ **Cadastro**
- Crie conta com localidade fixa (Taguatinga, Guará, Ceilândia, etc.)
- Localização usada para cálculo de proximidade

### 2️⃣ **Menu do Restaurante**
```
┌─────────────────────────────────┐
│   MENU DO RESTAURANTE           │
├─────────────────────────────────┤
│ 1 - Cadastrar pratos            │
│ 2 - Listar meus pratos          │
│ 3 - Definir horários            │
│ 4 - Ver horários                │
│ 5 - Acompanhar pedidos          │
│ 0 - Sair                        │
└─────────────────────────────────┘
```

### 3️⃣ **Gestão de Pratos**
- Cadastre: nome, descrição, preço e quantidade
- Estoque debitado automaticamente em cada pedido
- Visualize todos os pratos cadastrados

### 4️⃣ **Horários**
- Preenchimento rápido por lote (ex: Seg-Sex)
- Ajustes finos por dia individual
- Salvos em `horarios_<id>.dat`

### 5️⃣ **Pedidos**
- Visualize pedidos recebidos
- Atualize status: `Em preparo` → `Saiu para entrega` → `Entregue`

---

## 💾 Persistência de Dados

Arquivos `.dat` gerados automaticamente:

| Arquivo | Conteúdo |
|---------|----------|
| `usuarios.dat` | Dados de clientes |
| `produtos.dat` | Catálogo de pratos |
| `pedidos.dat` | Histórico de pedidos |
| `favoritos.dat` | Itens favoritados |
| `enderecos_<id>.dat` | Endereços por cliente |
| `horarios_<id>.dat` | Horários por restaurante |

> 💡 **Dica**: Delete os arquivos `.dat` para resetar todos os dados do sistema.

---

## 🧪 Como Testar

1. **Cadastre um restaurante**
   - Adicione 3-5 pratos variados
   - Configure horários de funcionamento

2. **Cadastre um cliente**
   - Crie 2-3 endereços de teste
   - Explore restaurantes disponíveis

3. **Faça um pedido completo**
   - Adicione itens ao carrinho
   - Escolha endereço e pagamento
   - Finalize a compra

4. **Teste recursos extras**
   - Favoritar pratos
   - Ver histórico de pedidos
   - Listar restaurantes por proximidade

---

## 👥 Equipe

- JOÃO GABRIEL DA CRUZ VIANA
- HELENNA SALES TEIXEIRA ALVES
- IGOR VENDRAMINI PERINI
- HIGOR SAMUEL FERREIRA SILVA

---

## 📝 Observações Técnicas

### Compatibilidade
- ✅ Desenvolvido e testado em ambiente Windows
- ✅ Padrão C90 para compatibilidade com compiladores antigos
- ⚠️ Requer Dev-C++ ou MinGW para compilação

### Limitações Conhecidas
- Sistema usa arquivos binários simples (não é um SGBD)
- Sem criptografia de senhas (projeto educacional)
- Interface apenas via terminal (TUI)

---

<div align="center">

### 🌟 Desenvolvido com dedicação para a disciplina de Algoritmos

</div>
