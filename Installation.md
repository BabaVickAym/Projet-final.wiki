# Guide d'Installation

Suivez ces étapes pour configurer l'environnement de développement sur votre machine locale.

## Prérequis

- [Node.js](https://nodejs.org/ ) et npm (si projet TypeScript) / [Python 3](https://www.python.org/ ) et pip (si projet Python)
- [Git](https://git-scm.com/ )

## 1. Cloner le dépôt

Clonez le dépôt sur votre machine et placez-vous sur la branche `develop` :

```bash
git clone [URL_DU_DEPOT_GITHUB]
cd [NOM_DU_DEPOT]
git switch develop
2. Installer les dépendances
Si vous utilisez l'option A (TypeScript) :
Bash
npm install
Si vous utilisez l'option B (Python) :
Bash
pip install -r requirements.txt
(Note : Assurez-vous qu'un fichier requirements.txt existe. Sinon, listez les dépendances à installer : pip install fastapi uvicorn)
3. Configurer les Hooks Git
Ce projet utilise des hooks pre-commit pour garantir la qualité du code. Pour les activer :
Si vous utilisez l'option A (TypeScript avec Husky) :
Les hooks devraient s'installer automatiquement avec npm install. Sinon, exécutez :
Bash
npm run prepare
Si vous utilisez l'option B (Python avec pre-commit) :
Bash
pre-commit install