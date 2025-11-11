# 🔥 Firestore – Estrutura e Regras

## 📁 Estrutura Atual

/users/{uid}
name
email
isDriver
rating
createdAt

/rides/{rideId}
driverUid
origin
destination
time
seats
createdAt

/reviews/{reviewId}
ratedUserUid
authorUid
score
comment
rideId

---

## 🔒 Regras Básicas (exemplo)

```json
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    match /users/{uid} {
      allow read: if request.auth != null;
      allow write: if request.auth.uid == uid;
    }

    match /rides/{rideId} {
      allow read: if true;
      allow write: if request.auth != null;
    }

    match /reviews/{reviewId} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```
