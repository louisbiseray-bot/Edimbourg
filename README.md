# Agence Édimbourg

Documentation du projet **Agence Édimbourg**, réalisée dans le cadre du BTS SIO option SISR.

Ce dépôt présente la conception, la sécurisation et l'exploitation de l'infrastructure informatique d'une agence située à Édimbourg.

## Documentation

Le site est publié avec **MkDocs Material** :

**https://louisbiseray-bot.github.io/Edimbourg/**

Les principaux thèmes abordés sont :

- l'architecture réseau, le routage, les VLAN et les systèmes
- le déploiement et la configuration des services
- l'administration et l'exploitation des infrastructures
- la cybersécurité, le filtrage des accès et les solutions de bastion

## Aperçu local

Depuis la racine du dépôt :

```bash
python -m venv .venv
source .venv/bin/activate
pip install mkdocs-material
mkdocs serve
```

Le site est alors accessible sur `http://127.0.0.1:8000/`.

## Déploiement

Le workflow GitHub Actions déploie automatiquement le site sur GitHub Pages lors d'un push sur les branches `main` ou `master`.

## Auteurs

- **BISERAY Louis**
- **ACKIN Enes**
