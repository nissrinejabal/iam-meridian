> **TL;DR** — Six hands-on IAM labs on a fictitious company (Meridian Dynamics): Active Directory audit, Keycloak SSO (OIDC/SAML) and identity brokering, privileged access with OpenBao,
> identity governance in Python, and identity-attack detection with Wazuh.
> The final presentation (PPTX/PDF) is included; lab code and reports are being published.

> 🚧 Code des TP en cours de publication.

# Projet IAM — Meridian Dynamics

Module **Gestion des Identités et des Accès (IAM)** — MSc 2 Management de la cybersécurité, ECE.
Réalisé par **Nissrine Jabal**.

> *De l'audit des identités à la maîtrise des accès et à la détection des menaces.*

![Couverture — Projet IAM Meridian Dynamics](images/01-couverture.png)

## Contexte

Meridian Dynamics est un industriel de 1 200 salariés, racheté il y a huit mois. La maison mère exige une évaluation complète des identités et des accès avant le prochain audit de conformité. Au fil de six TP, on construit l'annuaire, on l'audite, puis on ajoute la fédération, le brokering, la gestion des accès à privilèges, la gouvernance des identités et la détection des attaques.

> ⚠️ Environnement de laboratoire **fictif** : domaine `meridian.local`, comptes et mots de passe de démonstration. Ne jamais réutiliser ces valeurs en production.

## Structure du dépôt

| Dossier | Thème | Technologies |
|---|---|---|
| [`TP1/`](TP1) | Inventaire de l'annuaire et chemins d'attaque | Samba AD DC, LDAP, Kerberos, Docker |
| [`TP2/`](TP2) | Authentification, fédération et SSO | Keycloak 24, OIDC, SAML, Flask |
| [`TP3/`](TP3) | Onboarding d'un partenaire et brokering d'identité (Catalex Logistics) | Keycloak (identity brokering), synchro RH |
| [`TP4/`](TP4) | Gestion des accès à privilèges (PAM) | OpenBao (secrets, politiques HCL) |
| [`TP5/`](TP5) | Gouvernance des identités (IGA) : joiner / mover / leaver, revues d'accès | Python, CSV RH, AD |
| [`TP6/`](TP6) | Attaques sur les identités et détection | Wazuh (règles et décodeurs), scripts d'attaque |
| [`rapports/`](rapports) | Rapports de TP (TP2 à TP5) | PDF |
| [`presentation/`](presentation) | Présentation finale du projet IAM | PowerPoint, PDF |
| [`images/`](images) | Captures de la présentation | PNG |

## Aperçu de la présentation

| Matrice de maturité | Roadmap priorisée |
|---|---|
| ![Matrice de maturité : actuel → cible à 6 mois](images/04-maturite.png) | ![Roadmap priorisée par le risque métier](images/10-roadmap.png) |

Présentation complète : [`presentation/Presentation_IAM_Meridian.pdf`](presentation/Presentation_IAM_Meridian.pdf) · [PPTX](presentation/Presentation_IAM_Meridian.pptx)

## Points clés par TP

- **TP1 — Annuaire** : mise en place d'un contrôleur de domaine Samba AD (`meridian.local`), peuplement à partir du roster RH, puis audit : comptes à privilèges cachés par imbrication de groupes, mots de passe qui n'expirent jamais, comptes de service avec SPN.
- **TP2 — SSO** : fédération de l'AD dans Keycloak (LDAP en lecture seule), client OIDC `erp-portal` et fournisseur de service SAML `finance-portal`. Analyse de deux mauvaises configurations : le flux implicite OIDC (le jeton apparaît dans l'URL) et la signature SAML désactivée. Ajout de l'OTP (MFA).
- **TP3 — Brokering** : accès des employés de Catalex au portail ERP sans les intégrer à l'annuaire Meridian, grâce au brokering d'identité.
- **TP4 — PAM** : traitement des Domain Admins de fait (`Finance-ReadOnly` imbriqué dans `Domain Admins`) et des identifiants statiques de `svc-erp` ; politiques de secrets au moindre privilège.
- **TP5 — IGA** : rapprochement entre la RH et l'annuaire (arrivées non provisionnées, mobilités, départs, comptes orphelins), script `iga_lifecycle.py` et campagne de revue des accès par les managers.
- **TP6 — Détection** : chaîne d'attaque sur l'AD (password spraying, puis élévation vers Domain Admins), puis détection avec des règles Wazuh personnalisées.

## Lancer un TP

Chaque dossier contient son `docker-compose.yml` :

```bash
cd TP1
docker compose up -d
```

Les TP2 à TP6 s'appuient sur le contrôleur de domaine `dc01` du TP1.
