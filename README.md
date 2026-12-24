# Funko Pop Store for Android

A native Android store for collectible figures, written in Java with Firebase. Two of us built it in 2020 for a course at Unicamp, the University of Campinas in Brazil.

*Loja de miniaturas para Android, feita em Java com Firebase.*

## Features

- **Sign in with Google**, through Firebase Authentication.
- **Live catalog.** Products and prices come from the Firebase Realtime Database and update on screen when they change.
- **Checkout** in two steps, with a sample *boleto* (a Brazilian payment slip) number copied to the clipboard at the end. No real payment is made.
- **Order history**, which shows each user their own purchases.
- **Push messages** through Firebase Cloud Messaging.
- **Portuguese and English** text, although some messages are only in Portuguese.

## How it works

```mermaid
flowchart LR
    S[SignInActivity] --> A[Firebase Authentication]
    M[MainActivity<br>navigation drawer] --> P[Product list]
    M --> B[Purchase] --> C[Payment] --> F[Confirmation]
    M --> H[Order history]
    P --> D[(Realtime Database)]
    B --> D
    C --> D
    H --> D
```

The app has one main activity, and each screen is a fragment connected by the Navigation component. The code is in [`app/src/main/java`](app/src/main/java/br/unicamp/ft/g216507_i217956/androidProjeto):

| Location | Contents |
|---|---|
| `MainActivity`, `SignInActivity` | Navigation and Google sign-in |
| `FirebaseDatabase/` | Product list, using FirebaseUI and a `RecyclerView` |
| `FirebaseMessage/` | Receives push messages |
| `ui/slideshow/`, `ui/Pagamento`, `ui/Finalizado` | Purchase, payment and confirmation |
| `ui/MinhasCompras` | Order history |

## Build

The project is kept as it was in 2020: Android Gradle Plugin 4.0, Gradle 6.1.1 and Android 10 (API 29), with a minimum of Android 6 (API 23). It gets some libraries from JCenter, which has since shut down, so a current Android Studio will ask for updates before it builds. It also needs a Firebase project of your own, with its `google-services.json` in `app/`.

## What I would do differently today

- Keep the five products in a list. The purchase screen repeats the same code for each one.
- Move database access out of the fragments and into view models, so it can be tested.
- Calculate the order total on a server instead of trusting the app.

## Credits

Built by [gvfcom](https://github.com/gvfcom) and [igorgouvea](https://github.com/igorgouvea). Product images are used for educational purposes and belong to Funko Inc.
