# Caronapp — Visão Geral do Projeto

## 🧭 1. O que é o Caronapp
O **Caronapp** é um aplicativo mobile desenvolvido em **Flutter** com o objetivo de facilitar o compartilhamento de caronas entre estudantes e trabalhadores que percorrem trajetos similares diariamente.  
Ele oferece uma forma **rápida, organizada e centralizada** de conectar motoristas e passageiros, eliminando a dependência de grupos de WhatsApp e conversas dispersas.

O app funciona como um pequeno “marketplace interno de viagens”, no qual:
- motoristas cadastram viagens com horário, destino e número de vagas  
- passageiros enviam pedidos de carona  
- motoristas podem aceitar ou recusar solicitações  
- tudo fica salvo e sincronizado via **Firebase** (Auth + Firestore)

---

## 🚩 2. Problema que o Caronapp Resolve
Atualmente, a maioria das caronas entre colegas é combinada de forma **manual** usando:
- grupos de WhatsApp  
- mensagens privadas  
- prints de horários  
- avisos improvisados  

Esse processo apresenta vários problemas:

### ❌ Ineficiência  
As mensagens se perdem no chat e é difícil saber quem tem vaga disponível.

### ❌ Retrabalho  
Motoristas respondem manualmente a cada passageiro, repetindo explicações.

### ❌ Falta de organização  
Não há estrutura para listar rotas, horários ou vagas.

### ❌ Pouca clareza logística  
Passageiros não veem rapidamente quem está oferecendo carona naquele momento.

### ❌ Comunicação fragmentada  
Cada combinação depende de diálogos repetitivos, gerando demora e confusão.

---

## 🎯 3. Objetivo Geral
Desenvolver um aplicativo mobile simples, intuitivo e eficiente para **organizar e gerenciar caronas**, conectando motoristas e passageiros de forma estruturada e rápida.

---

## 🥅 4. Objetivos Específicos
- Permitir o **cadastro de viagens** com origem, destino, horário e vagas.  
- Exibir uma lista de **viagens disponíveis**.  
- Permitir que passageiros **solicitem carona**.  
- Fornecer ao motorista uma interface para **aceitar ou recusar** pedidos.  
- Centralizar e organizar a comunicação.  
- Utilizar **Firebase Authentication** para login seguro.  
- Usar **Firestore** para salvar viagens e pedidos em tempo real.  
- Criar uma interface consistente usando **Flutter + MVVM**.  
- Reduzir dependência de grupos de WhatsApp.  

---

## 👥 5. Público-Alvo
O Caronapp foi projetado para:
- Estudantes que frequentam a mesma instituição.  
- Colegas de trabalho que fazem deslocamentos diários semelhantes.  
- Motoristas que querem dividir custos.  
- Passageiros que buscam caronas seguras e organizadas.

---

## 📱 6. Principais Funcionalidades
- Criar viagens com horário, destino e vagas  
- Ver detalhes da viagem  
- Solicitar carona  
- Aceitar/recusar solicitações  
- Exibir informações básicas do usuário autenticado  
- Abrir WhatsApp ou ligação com o motorista via `url_launcher`  
- Autenticação com Firebase Auth  
- Sincronização em tempo real com Firestore  
- Estrutura MVVM (ViewModel + Repository)  
- Temas customizados com `AppColors`

---

## 🧱 7. Arquitetura e Tecnologias
**Linguagem:** Dart  
**Framework:** Flutter  
**Arquitetura:** MVVM  
**Backend:** Firebase  
- Firebase Authentication  
- Cloud Firestore  

**Principais pacotes:**
- `cloud_firestore`  
- `firebase_auth`  
- `provider`  
- `url_launcher`

**Estrutura geral do projeto:**
- `/shared/models`  
- `/shared/repos`  
- `/core/theme`  
- `/screens/trips`  
- `/screens/requests`  

---

## 🧩 8. Escopo do MVP
O MVP contém:
- Tela de login  
- Lista de viagens  
- Cadastro de viagens  
- Solicitação de carona  
- Aceite/recusa de pedidos  
- Lock básico de usuário autenticado  

Funcionalidades futuras:
- Notificações push  
- Chat interno  
- Histórico de viagens  
- Avaliações  
- Sugestão de rotas  
- Compartilhamento de localização  

---

## 📌 9. Benefícios Esperados
- Menos dependência de WhatsApp  
- Melhor organização para motoristas e passageiros  
- Economia de tempo  
- Redução de custos de deslocamento  
- Processo mais claro e estruturado  
- Facilidade no dia a dia de faculdade e trabalho  

---

## 📄 10. Resumo Executivo
O Caronapp oferece uma solução digital organizada para o problema comum de combinar caronas de forma informal.  
Com interface simples e sincronização em tempo real, transforma um processo desestruturado em um sistema eficiente, prático e confiável.