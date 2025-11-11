# 🏗️ Arquitetura e Tecnologias

## 🧡 Tecnologias Principais
- **Flutter** (Dart)
- **Firebase Authentication**
- **Firestore Database**
- **Firebase Hosting / Storage (futuro)**

---

## 🗐 Arquitetura
O app utiliza uma arquitetura modular baseada em:

- **Provider / Riverpod** (dependendo do projeto)
- **Camadas separadas:**
  - UI
  - Services
  - Models
  - Firebase Integration
  - Repositories (futuro)

---

## 🔥 Firestore
- Estrutura normalizada para rotas e usuários  
- Coleções principais:
  - `/users`
  - `/rides`
  - `/reviews`

---

## 📲 Fluxo Geral

Login → Home → Lista de Caronas → Detalhe da Carona → Contato

---

## 🔒 Segurança
- Regras do Firestore permitindo apenas alterações no próprio usuário
- Verificação do domínio institucional no login