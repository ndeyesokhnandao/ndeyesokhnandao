# Salut, moi c'est Ness 👋

**Ndeye Sokhna Ndao**, élève ingénieure en sécurité des systèmes d'information à l'ESP (Dakar), actuellement en échange à **Grenoble INP – Esisar (Valence)** grâce à une bourse Erasmus+. Major de ma promotion en DST Télécoms & Réseaux, ce qui m'a appris une chose : la rigueur, ça se travaille, et ça paie.

Ce qui me passionne : la **détection et la réponse aux incidents** (le monde du SOC), mais aussi tout ce qui aide à mieux défendre un système : vulnérabilités, conformité, identités, automatisation. Oui, je veux être payée pour regarder des alertes à 3 h du matin et dire « toi, je te vois ». 🕵🏾‍♀️

---

## 🎯 En ce moment

- 🔎 À la recherche d'un **stage de fin d'études en cybersécurité** (6 mois, à partir de février 2027, partout en France)
- 🛡️ Je consolide mes bases en détection avec le parcours **SOC Level 1 sur TryHackMe** (un peu chaque jour : la régularité bat le sprint)
- 🔐 Je travaille sur un projet de recherche autour de la **vie privée de localisation en V2X** (LCIS, Valence)
- 📂 Je remets mes projets en ligne ici, propres et documentés. Oui, j'avais oublié de les publier. Ça arrive aux meilleurs.

---

## 🧰 Ce que je sais faire

| Domaine | Outils et sujets |
|---|---|
| **Supervision & détection** | Wazuh (SIEM), Suricata (IDS/IPS), Splunk, analyse de logs |
| **Réponse automatisée** | Shuffle (SOAR), tickets GLPI via API REST |
| **Vulnérabilités & audit** | OWASP ZAP, sqlmap, Nmap, Nessus, OpenVAS, audits CIS Benchmarks |
| **Identités & chiffrement** | Keycloak (MFA FIDO2, RBAC), PKI OpenSSL, X.509, TLS |
| **Réseaux** | Segmentation, DMZ, FortiGate, SD-WAN, GNS3, TCP/IP |
| **Dev & outils** | Python (Flask, simulations), Git, Docker, Linux, Windows |
| **Référentiels** | MITRE ATT&CK, ISO/IEC 27001, NIS2, RGPD, NIST SP 800-115, OWASP Top 10 |

*Langues : français, anglais (B2), wolof (langue maternelle). Je peux donc insulter un faux positif dans trois langues.*

---

## 💼 Expériences

**Stagiaire Sécurité & Analyste SOC, B Intech (Dakar), juin – octobre 2025**
Déploiement d'un SIEM Wazuh, d'un SOAR Shuffle, du ticketing GLPI par API REST, puis audit CIS Benchmarks croisé avec MITRE ATT&CK. J'ai fait parler les logs, et ils avaient beaucoup de choses à dire.

**Stagiaire réseaux et sécurité, NetSystème Informatique (Dakar), mai – juin 2024**
En binôme, encadrée par un ingénieur sécurité réseau. J'ai conçu sous GNS3 une infrastructure d'entreprise segmentée (zone DMZ, pare-feu FortiGate) avec un SD-WAN sur deux fournisseurs d'accès et bascule automatique : si l'un tombe, l'autre prend le relais sans râler. Sur le terrain, j'ai installé des réseaux locaux et des systèmes de vidéosurveillance avec les techniciens : câblage, tests de liaisons, et quelques échelles.

---

## 🚀 Projets (les dépôts arrivent !)

| Projet | En bref |
|---|---|
| **IPS Suricata + tableau de bord Flask** | Suricata en mode IPS (NFQUEUE), règles personnalisées, seuils pour limiter les faux positifs. Résultat du test : **796 paquets d'attaque bloqués** et **34 signatures de scans Nmap** relevées, avec un tableau de bord en temps réel. |
| **SIEM / SOAR : Wazuh + Shuffle + GLPI** | Lab de 4 machines. Lors d'une force brute SSH, Wazuh relève **385 échecs et 13 connexions réussies**, et Shuffle ouvre un ticket GLPI. Mon bug préféré : les tickets ne partaient pas, car l'adresse Docker de Shuffle n'était pas autorisée. J'ai ouvert uniquement ce sous-réseau, puis regroupé les alertes en un seul ticket par attaque. |
| **Audit applicatif OWASP ZAP + sqlmap** | **6 alertes élevées et 7 moyennes** (SQLi, XSS, LFI, CSRF), corrigées par ordre de criticité, puis nouveau scan pour vérifier. Rapport de synthèse écrit pour des gens qui n'ont pas lancé le scan. |
| **PKI à deux niveaux (OpenSSL)** | Projet de groupe de cinq : j'étais **responsable technique** (architecture, coordination, documentation) pour qu'une autre équipe puisse reprendre la chaîne. |
| **Audit Red Team + IAM Keycloak** | OSINT et 3 scénarios d'ingénierie sociale, plan de remédiation, puis Keycloak avec MFA FIDO2 et rôles. |
| **KarmaDesk** | Projet d'équipe (4 personnes) à l'Esisar : backend Quarkus, MQTT chiffré en TLS, authentification Keycloak. |
| **Vie privée V2X** | Projet de recherche au LCIS : simulations en Python, lecture de bibliographie scientifique, scripts reproductibles. |

---

## 🌱 Mes soft skills (la partie que les recruteurs lisent en premier, paraît-il)

- **Leadership** : responsable technique d'une équipe de cinq sur la PKI. Quelqu'un doit tenir le gouvernail, et j'aime bien la barre.
- **Rigueur** : je revérifie un résultat avant de le valider, puis je le revérifie encore, par principe.
- **Communication** : j'explique un résultat à quelqu'un qui n'a pas lancé le test. Un rapport que personne ne comprend, c'est un très joli presse-papier.
- **Pédagogie** : mentorat avec l'Afev à Valence et soutien scolaire. Expliquer un concept à un enfant de 10 ans est le meilleur test de compréhension qui existe.
- **Adaptabilité** : j'ai changé de pays, de système éducatif et de climat. Si j'ai survécu à mon premier hiver à Valence, je survivrai à un incident à 2 h du matin.
- **Esprit d'équipe** : binôme, équipes de quatre et de cinq. Un bon SOC, c'est une équipe qui se passe l'info vite et sans ego.
- **Humilité** : je ne maîtrise pas tout (le Java et moi, on est en négociation), mais je sais exactement où je progresse, et je le dis.

---

## 🤝 Engagements

- Jeune Ambassadrice, Programme Jeunes Ambassadeurs Auvergne-Rhône-Alpes (2026-2027)
- Ambassadrice Cyber 221, membre de l'ISOC Sénégal
- Mentorat Afev (Valence)
- Formations Cisco Networking Academy : Introduction to Cybersecurity, Networking Basics

---

## 📬 Me trouver

- 💼 LinkedIn : [linkedin.com/in/ndeyesokhna](https://www.linkedin.com/in/ndeyesokhna)
- 🦊 GitLab UGA : [gricad-gitlab.univ-grenoble-alpes.fr/ndaon](https://gricad-gitlab.univ-grenoble-alpes.fr/ndaon)

Si tu recrutes en cybersécurité, ou si tu veux simplement échanger sur la détection, la défense ou la vie d'étudiante internationale, écris-moi. Je réponds vite, et souvent avec un emoji de trop. 😄

---

*« Un log, c'est un témoin qui ne ment jamais, mais qui parle très mal. Mon travail, c'est de l'écouter. »* 🔍
