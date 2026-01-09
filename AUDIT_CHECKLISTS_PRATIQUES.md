# ✅ Checklists Pratiques pour l'Audit DTMoney

Ce document contient des checklists détaillées et des commandes pratiques pour réaliser l'audit de l'application.

---

## 🔧 Outils et Commandes Utiles

### Installation des outils d'audit

```bash
# Audit de sécurité des dépendances
npm audit
npm audit fix

# Analyse statique du code
npm install -g eslint
npm install -g @react-native-community/eslint-config

# Analyse de taille
npm install -g react-native-bundle-visualizer
```

### Commandes de vérification

```bash
# Vérifier les dépendances obsolètes
npm outdated

# Analyser la taille du bundle
npx react-native-bundle-visualizer

# Vérifier les permissions Android
grep -r "uses-permission" android/app/src/main/AndroidManifest.xml

# Chercher les console.log
grep -r "console.log" --include="*.js" --include="*.jsx" --include="*.ts" --include="*.tsx" .

# Chercher les AsyncStorage
grep -r "AsyncStorage" --include="*.js" --include="*.jsx" .

# Chercher les fetch() sans gestion d'erreur
grep -r "fetch(" --include="*.js" --include="*.jsx" .
```

---

## 📋 Checklist Phase 1 : Sécurité

### 1.1 Authentification

- [ ] **Vérifier le stockage des tokens**
  ```bash
  # Chercher tous les usages d'AsyncStorage avec des données sensibles
  grep -r "AsyncStorage.setItem" --include="*.js" | grep -i "token\|id\|password\|pin"
  ```
  - [ ] Remplacer par `expo-secure-store` pour les données sensibles
  - [ ] Vérifier qu'aucun token n'est loggé

- [ ] **Vérifier la validation des entrées**
  - [ ] Tester avec des caractères spéciaux : `<>script>alert('xss')</script>`
  - [ ] Tester avec des valeurs extrêmes : montants négatifs, très grands nombres
  - [ ] Tester avec des formats invalides : téléphone, email

- [ ] **Vérifier la gestion des sessions**
  - [ ] Tester la déconnexion (vérifier que tous les tokens sont supprimés)
  - [ ] Tester la session expirée
  - [ ] Tester la connexion sur plusieurs devices

### 1.2 Communication Réseau

- [ ] **Vérifier HTTPS**
  ```bash
  # Vérifier que toutes les URLs utilisent HTTPS
  grep -r "http://" --include="*.js" --include="*.jsx" config/
  ```
  - [ ] Toutes les URLs doivent être HTTPS
  - [ ] Vérifier que les WebSockets utilisent WSS

- [ ] **Tester SSL Pinning**
  - [ ] Installer `react-native-ssl-pinning` ou équivalent Expo
  - [ ] Configurer le pinning pour l'API principale
  - [ ] Tester avec un proxy (Burp Suite, OWASP ZAP)

- [ ] **Vérifier les headers de sécurité**
  - [ ] Vérifier que les requêtes incluent les headers d'authentification
  - [ ] Tester avec des tokens invalides/expirés

### 1.3 Stockage Local

- [ ] **Audit AsyncStorage**
  ```bash
  # Lister tous les usages d'AsyncStorage
  grep -r "AsyncStorage" --include="*.js" --include="*.jsx" . | grep -v node_modules
  ```
  - [ ] Identifier toutes les données stockées
  - [ ] Classifier : sensibles / non-sensibles
  - [ ] Migrer les données sensibles vers `expo-secure-store`

- [ ] **Vérifier le nettoyage**
  - [ ] Tester la déconnexion (vérifier la suppression)
  - [ ] Tester la désinstallation (données supprimées ?)
  - [ ] Vérifier le cache (expiration, taille)

### 1.4 Permissions

- [ ] **Vérifier les permissions Android**
  ```bash
  cat android/app/src/main/AndroidManifest.xml | grep "uses-permission"
  ```
  - [ ] Lister toutes les permissions
  - [ ] Vérifier que chaque permission est justifiée
  - [ ] Tester le refus de permissions

- [ ] **Vérifier les permissions iOS** (si applicable)
  - [ ] Vérifier Info.plist
  - [ ] Tester les permissions au runtime

---

## 📋 Checklist Phase 2 : Performance

### 2.1 Performance Application

- [ ] **Mesurer le temps de démarrage**
  ```bash
  # Utiliser React Native Performance Monitor
  # Ou mesurer manuellement avec console.time()
  ```
  - [ ] Temps de chargement initial : _____ secondes
  - [ ] Temps de chargement des fonts : _____ secondes
  - [ ] Temps jusqu'au premier écran : _____ secondes

- [ ] **Optimiser le splash screen**
  - [ ] Remplacer le délai fixe par un chargement conditionnel
  - [ ] Utiliser `expo-splash-screen` avec `hideAsync()`

- [ ] **Vérifier les images**
  ```bash
  # Vérifier la taille des images
  find assets/images -type f -exec ls -lh {} \; | awk '{print $5, $9}'
  ```
  - [ ] Compresser les images > 500KB
  - [ ] Utiliser des formats optimisés (WebP)
  - [ ] Implémenter le lazy loading

### 2.2 Performance Réseau

- [ ] **Audit des requêtes API**
  ```bash
  # Utiliser React Native Debugger ou Flipper
  # Ou ajouter des logs de timing
  ```
  - [ ] Identifier les requêtes redondantes
  - [ ] Implémenter un cache (React Query, SWR)
  - [ ] Ajouter du debouncing sur les recherches

- [ ] **Optimiser WebSocket**
  - [ ] Vérifier la gestion de reconnexion
  - [ ] Ajouter un heartbeat
  - [ ] Gérer les timeouts

- [ ] **Tester le mode offline**
  - [ ] Vérifier le comportement sans connexion
  - [ ] Implémenter un cache local
  - [ ] Ajouter une queue pour les actions

---

## 📋 Checklist Phase 3 : Qualité du Code

### 3.1 Structure

- [ ] **Identifier le code dupliqué**
  ```bash
  # Utiliser jscpd (JavaScript Copy/Paste Detector)
  npm install -g jscpd
  jscpd . --min-lines 10 --min-tokens 50
  ```
  - [ ] Extraire les fonctions communes
  - [ ] Créer des hooks personnalisés
  - [ ] Créer des services centralisés

- [ ] **Nettoyer le code mort**
  ```bash
  # Chercher les fichiers obsolètes
  ls -la | grep -i "old\|backup\|temp"
  ```
  - [ ] Supprimer `appOld.js`
  - [ ] Supprimer `loginOld.js`
  - [ ] Supprimer `app2.json` (si non utilisé)
  - [ ] Nettoyer le code commenté

### 3.2 Gestion d'Erreurs

- [ ] **Vérifier les try-catch**
  ```bash
  # Chercher les fonctions async sans try-catch
  grep -r "async.*=>" --include="*.js" --include="*.jsx" .
  ```
  - [ ] Ajouter try-catch à toutes les opérations async
  - [ ] Créer un ErrorBoundary global
  - [ ] Implémenter un système de logging

- [ ] **Améliorer les messages d'erreur**
  - [ ] Créer un mapping d'erreurs
  - [ ] Ajouter des codes d'erreur
  - [ ] Rendre les messages utilisateur-friendly

### 3.3 Console.log

- [ ] **Audit des console.log**
  ```bash
  # Compter les console.log
  grep -r "console.log" --include="*.js" --include="*.jsx" . | wc -l
  
  # Chercher les console.log avec des données sensibles
  grep -r "console.log" --include="*.js" --include="*.jsx" . | grep -i "token\|password\|pin\|id"
  ```
  - [ ] Supprimer tous les console.log de production
  - [ ] Créer un logger conditionnel (dev vs prod)
  - [ ] Utiliser un système de logging structuré

---

## 📋 Checklist Phase 4 : UX/UI

### 4.1 Navigation

- [ ] **Tester la navigation**
  - [ ] Tester tous les chemins de navigation
  - [ ] Vérifier les boutons retour
  - [ ] Tester le bouton retour Android (hardware back button)

- [ ] **Vérifier les transitions**
  - [ ] Tester les animations entre écrans
  - [ ] Vérifier la fluidité (60fps)
  - [ ] Tester sur devices bas de gamme

### 4.2 Feedback Utilisateur

- [ ] **Vérifier les indicateurs de chargement**
  - [ ] Tous les appels API ont un loader
  - [ ] Toutes les opérations async ont un feedback
  - [ ] Les messages d'erreur sont clairs

- [ ] **Tester les formulaires**
  - [ ] Validation en temps réel
  - [ ] Messages d'erreur contextuels
  - [ ] Gestion du clavier (fermeture, scroll)

### 4.3 Accessibilité

- [ ] **Vérifier le contraste**
  ```bash
  # Utiliser un outil en ligne ou manuellement
  # WCAG AA : ratio minimum 4.5:1 pour texte normal
  ```
  - [ ] Tester tous les textes sur fond coloré
  - [ ] Vérifier les boutons
  - [ ] Vérifier les liens

- [ ] **Tester avec lecteur d'écran**
  - [ ] Activer TalkBack (Android) / VoiceOver (iOS)
  - [ ] Naviguer dans l'application
  - [ ] Vérifier que tous les éléments sont accessibles

---

## 📋 Checklist Phase 5 : Tests

### 5.1 Configuration Tests

- [ ] **Installer les outils**
  ```bash
  npm install --save-dev jest @testing-library/react-native @testing-library/jest-native
  ```

- [ ] **Configurer Jest**
  - [ ] Créer `jest.config.js`
  - [ ] Configurer les mocks React Native
  - [ ] Configurer les mocks Expo

### 5.2 Tests Unitaires

- [ ] **Tests des fonctions critiques**
  - [ ] Tests d'authentification
  - [ ] Tests de validation
  - [ ] Tests des utilitaires

- [ ] **Tests des composants**
  - [ ] Tests des composants de formulaire
  - [ ] Tests des composants de navigation
  - [ ] Tests des composants de transaction

### 5.3 Tests d'Intégration

- [ ] **Tests des flux utilisateur**
  - [ ] Test de connexion complet
  - [ ] Test de transaction complète
  - [ ] Test de navigation

### 5.4 Tests E2E

- [ ] **Configurer Detox ou Maestro**
  ```bash
  # Pour Detox
  npm install --save-dev detox
  
  # Pour Maestro
  # Installer depuis https://maestro.mobile.dev
  ```

- [ ] **Créer des scénarios E2E**
  - [ ] Scénario de connexion
  - [ ] Scénario de transaction
  - [ ] Scénario d'erreur

---

## 📋 Checklist Phase 6 : Configuration

### 6.1 Variables d'Environnement

- [ ] **Configurer expo-constants**
  ```bash
  npm install expo-constants
  ```

- [ ] **Créer les fichiers de config**
  - [ ] `.env.development`
  - [ ] `.env.staging`
  - [ ] `.env.production`

- [ ] **Mettre à jour routeApi.js**
  ```javascript
  // Remplacer
  export const apiUrl = "https://..."
  
  // Par
  import Constants from 'expo-constants';
  export const apiUrl = Constants.expoConfig.extra.apiUrl;
  ```

### 6.2 Secrets

- [ ] **Retirer les secrets du repo**
  ```bash
  # Ajouter au .gitignore
  echo "google-services.json" >> .gitignore
  echo "GoogleService-Info.plist" >> .gitignore
  echo "android/app/debug.keystore" >> .gitignore
  echo ".env*" >> .gitignore
  ```

- [ ] **Configurer les secrets dans CI/CD**
  - [ ] Ajouter les secrets dans Codemagic
  - [ ] Générer les fichiers lors du build
  - [ ] Ne jamais commiter les secrets

### 6.3 Build

- [ ] **Vérifier les configurations Android**
  ```bash
  # Vérifier build.gradle
  cat android/app/build.gradle | grep -A 5 "android {"
  ```
  - [ ] Version code et version name
  - [ ] Configuration de signature
  - [ ] ProGuard rules

- [ ] **Tester les builds**
  - [ ] Build debug
  - [ ] Build release
  - [ ] Build pour différents environnements

---

## 📋 Checklist Phase 7 : Conformité

### 7.1 RGPD

- [ ] **Politique de confidentialité**
  - [ ] Créer une politique de confidentialité
  - [ ] L'afficher dans l'application
  - [ ] Obtenir le consentement utilisateur

- [ ] **Gestion des données**
  - [ ] Documenter les données collectées
  - [ ] Implémenter le droit à l'oubli
  - [ ] Implémenter l'export des données

### 7.2 Accessibilité

- [ ] **WCAG Compliance**
  - [ ] Contraste minimum 4.5:1 (AA)
  - [ ] Tous les éléments interactifs accessibles
  - [ ] Navigation au clavier (si applicable)

- [ ] **Internationalisation**
  - [ ] Configurer i18n
  - [ ] Traduire tous les textes
  - [ ] Tester avec différentes langues

---

## 🎯 Priorisation Rapide

### À faire IMMÉDIATEMENT (Avant tout déploiement)

1. ✅ Remplacer AsyncStorage par expo-secure-store pour les données sensibles
2. ✅ Supprimer tous les console.log de production
3. ✅ Retirer les secrets du repo (.gitignore)
4. ✅ Ajouter ErrorBoundary global
5. ✅ Implémenter des tests unitaires minimum pour l'authentification

### À faire cette SEMAINE

6. ✅ Implémenter SSL Pinning
7. ✅ Sécuriser les WebSockets
8. ✅ Configurer les variables d'environnement
9. ✅ Implémenter un système de cache
10. ✅ Optimiser le splash screen

### À planifier ce MOIS

11. ✅ Tests d'intégration
12. ✅ Refactoring du code dupliqué
13. ✅ Service API centralisé
14. ✅ Mode offline
15. ✅ Internationalisation

---

## 📊 Template de Rapport d'Audit

Pour chaque problème trouvé, documenter :

```markdown
### [Nom du problème]

**Fichier(s):** `chemin/vers/fichier.js`
**Ligne(s):** 123-145
**Priorité:** CRITIQUE / HAUTE / MOYENNE / BASSE
**Description:** Description détaillée du problème
**Impact:** Impact sur l'application/utilisateurs
**Recommandation:** Solution proposée
**Statut:** ❌ Non résolu / ✅ Résolu / 🔄 En cours
**Date de résolution:** DD/MM/YYYY
```

---

**Bon audit ! 🚀**
