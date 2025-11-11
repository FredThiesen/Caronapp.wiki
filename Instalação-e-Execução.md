# ⚙️ Instalação e Execução

## ✅ Requisitos
- Flutter 3.x+  
- Dart 3.x+  
- Conta Firebase configurada  
- Google Services JSON inserido

---

## ▶️ Como rodar o projeto

```bash
git clone https://github.com/SEU-USUARIO/caronapp.git
cd caronapp
flutter pub get
flutter run
```

---

🔥 Configurar Firebase  
    1. Criar projeto no Firebase  
    2. Ativar Authentication  
    3. Configurar Firestore  
    4. Baixar o arquivo:  
    • google-services.json (Android)  
    • GoogleService-Info.plist (iOS)  
    5. Colocar nas pastas indicadas no Flutter  
    6. Habilitar e-mail/senha  
    7. (Opcional) Restringir logins ao domínio institucional  

---

✅ Testar no Emulador

```bash
flutter emulators
flutter emulators --launch <id>
flutter run
```
