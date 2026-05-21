# 📚 Agent d'Automatisation de Design d'Ebooks & PDF

Ce projet est un script d'automatisation en Python conçu pour transformer du contenu textuel ou HTML brut en un eBook au format PDF hautement professionnel, aéré et immédiatement prêt à la vente. 

En éliminant le besoin de mise en page manuelle sur des logiciels de traitement de texte, cet outil applique automatiquement les standards de l'édition numérique premium.

### 🚀 Fonctionnalités clés :
* **Gonflage visuel automatique :** Configuration dynamique des polices (13pt/14pt), des marges (2.5cm) et de l'interligne (1.6) pour un confort de lecture optimal sur écran.
* **Sauts de page intelligents :** Détection automatique des balises de titres (ex: chapitres) pour forcer une coupure de page propre (`page-break-before`).
* **Composants d'UI thématiques :** Stylisation automatique des encadrés et zones de focus (ex: blocs d'alertes, conseils, astuces) via des règles CSS injectées.
* **Mise en page dynamique :** Génération automatique des numéros de page et stylisation bicolore des tableaux de données.
* **Moteur de rendu performant :** Utilisation de `WeasyPrint` pour compiler du HTML5/CSS3 en PDF de qualité impression.

### 🛠️ Technologies utilisées :
* **Python 3**
* **WeasyPrint** (Moteur de rendu HTML/CSS vers PDF)
