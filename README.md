# Client React pour API REST (Gestion des Comptes)

## 📌 Aperçu
Application front-end React (Create React App) pour consommer une API REST de gestion de comptes bancaires. Elle permet :
1. La création d'un compte via un formulaire (`CompteForm`).
2. L'affichage de la liste des comptes existants (`CompteList`).

## ✨ Fonctionnalités Principales
- Saisie d'un compte (solde, date de création, type).
- Récupération et affichage tabulaire des comptes depuis l'API.
- Design réactif basique via Bootstrap.
- Organisation simple des composants pour faciliter l'extension.

## 🧱 Structure du Projet
```
src/
	index.js            Point d'entrée React / injection DOM
	App.js               Composition de la page (Form + Liste)
	config.js            Base URL API centralisée
	components/
		CompteForm.js      Formulaire contrôlé pour POST /comptes
		CompteList.js      Récupération + rendu tableau des comptes
	reportWebVitals.js   Mesures de performance (optionnel)
	setupTests.js        Configuration Testing Library/Jest
	*.css                Styles globaux et utilitaires
```

## 🛠️ Stack Technique
- React 19 + `react-dom`
- Create React App (`react-scripts`)
- Axios (HTTP)
- Bootstrap 5 (styles)
- Testing Library + Jest (tests unitaires)

## 🔗 Intégration API
La base URL est définie dans `config.js` :
```javascript
const API_BASE_URL = "http://localhost:8082/api";
export default API_BASE_URL;
```

### Appels HTTP (pattern recommandé)
Utiliser l'import et les template literals correctement :
```javascript
import API_BASE_URL from '../config';
axios.post(`${API_BASE_URL}/comptes`, payload);
axios.get(`${API_BASE_URL}/comptes`);
axios.get(`${API_BASE_URL}/comptes`, { params: { type: 'EPARGNE' } });
```

⚠️ Dans le code actuel, les appels utilisent des quotes simples avec `${API_BASE_URL}` non interpolé (`'${API_BASE_URL}/comptes'`). Corriger en remplaçant par backticks et en important `API_BASE_URL` dans `CompteForm.js`.

## 🔄 Flux de Données
1. `CompteForm` gère un état local `compte` via `useState`.
2. `handleChange` met à jour dynamiquement l'état en utilisant `[e.target.name]`.
3. `handleSubmit` déclenche un POST vers l'API puis (amélioration suggérée) déclenche un rafraîchissement de la liste ou une mise à jour optimiste.
4. `CompteList` exécute un `useEffect` au montage pour GET la liste des comptes et stocker le résultat dans `comptes`.

## 🧩 Composants
### `CompteForm`
- Formulaire contrôlé minimal.
- Validation côté client absente (peut être ajoutée : champs obligatoires, formats date/solde).
- Amélioration suggérée : vider le formulaire après succès + remonter un callback à `App` pour mettre à jour la liste.

### `CompteList`
- Récupère les données initiales.
- Affiche un tableau standard.
- Amélioration suggérée : gestion des états de chargement / erreur / vide.

### `App`
- Composition simple des deux composants.
- Peut évoluer vers un layout plus riche (header, navigation, routing).

## 🧪 Tests
Configuration prête via CRA :
```bash
npm test
```
Exemples de tests à ajouter :
- Rendu du formulaire (présence des champs).
- Simulation de saisie et vérification de l'état.
- Mock Axios pour tester GET et POST.

## 🚀 Démarrage
```bash
npm install
npm start
```
Application servie par défaut sur `http://localhost:3000`.

## 📦 Scripts Disponibles
```bash
npm start      # Dev server avec rechargement
npm build      # Build production dans build/
npm test       # Lancement Jest/Testing Library
npm eject      # (Irréversible) expose la config CRA
```

## 🌐 Variables d'Environnement (Optionnel)
Pour externaliser `API_BASE_URL`, créer un fichier `.env` :
```
REACT_APP_API_BASE_URL=http://localhost:8082/api
```
Puis :
```javascript
const API_BASE_URL = process.env.REACT_APP_API_BASE_URL;
```

## ✅ Bonnes Pratiques Recommandées
- Centraliser tous les appels HTTP dans un module `services/api.js`.
- Ajouter un hook personnalisé `useComptes` pour isoler la logique de fetching.
- Gérer les états UI : loading, error, empty.
- Mettre en place un refresh après POST (lifting state dans `App` ou contexte).
- Utiliser Context API pour partager `API_BASE_URL` ou un client Axios configuré.

## 🔐 Gestion des Erreurs & Résilience
- Ajouter `catch` avec messages utilisateur (toast/alert).
- Timeout / annulation (Axios CancelToken ou AbortController).
- Validation avant envoi pour éviter des 400.

## 🧭 Extensions Futures
- Filtrage par type de compte.
- Pagination / tri.
- Authentification (JWT) et headers conditionnels.
- Internationalisation (react-intl ou i18next).
- Tests d'intégration (MSW pour mock API).

## 🧹 Points à Corriger (Technique)
| Fichier | Problème | Correction |
|---------|----------|-----------|
| `CompteForm.js` | URL API non interpolée | Remplacer `'${API_BASE_URL}/comptes'` par ```${API_BASE_URL}/comptes``` + importer `API_BASE_URL` |
| `CompteList.js` | URL API non interpolée | Idem ci-dessus |
| `CompteForm.js` | Pas de rafraîchissement liste après POST | Remonter callback ou utiliser contexte |

## Captures d'ecran

![alt text](image-1.png)

