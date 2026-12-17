# Green Day Solution · site internet

Site en ligne : https://greendaysolution.github.io/

Site vitrine + espace commande de **Green Day Solution**, fabricant français d’équipement de parcours de golf.

- **Page d’accueil** : univers de produits, sur-mesure, atelier, entreprise, comment commander, contact.
- **Espace commande** (bouton « Espace commande ») : vue aérienne d’un golf, on touche une zone, on choisit ses produits, on les ajoute au panier et on envoie une demande de devis ou une commande.

C’est un site **statique** (HTML + images) : aucun serveur, aucune base de données, aucun paiement en ligne.

---

## Mettre le site en ligne avec GitHub Pages

1. Sur [github.com](https://github.com), cliquez sur **New repository**.
   - Nom conseillé : `greendaysolution`
   - Visibilité : **Public** (obligatoire pour GitHub Pages avec un compte gratuit).
   - Ne cochez rien d’autre, puis **Create repository**.
2. Envoyez les fichiers dans le dépôt. Le site compte environ 340 fichiers, et le navigateur GitHub n’en accepte que **100 par envoi** : le plus simple est **GitHub Desktop** (gratuit).
   - **Avec GitHub Desktop** : *File → Clone repository* → choisissez `greendaysolution`. Copiez **tout le contenu** de ce dossier dans le dossier cloné, puis *Commit to main* et *Push origin*.
   - **Avec le navigateur uniquement** :
     1. Sur la page du dépôt, cliquez sur **uploading an existing file**, glissez tous les fichiers **sauf le dossier `img`** (avec le dossier `js`), puis **Commit changes**.
     2. **Add file → Create new file**, tapez `img/lisezmoi.txt`, écrivez un mot, puis **Commit changes** : cela crée le dossier `img`.
     3. Ouvrez le dossier `img`, puis **Add file → Upload files** et glissez les photos **par lots de 90 maximum** (4 lots), en validant à chaque fois.
   > `index.html` doit être à la racine du dépôt, pas dans un sous-dossier.
3. Allez dans **Settings → Pages**.
   - *Source* : **Deploy from a branch**
   - *Branch* : **main**, dossier **/ (root)**, puis **Save**.
4. Après une à deux minutes, le site est en ligne à l’adresse :
   `https://VOTRE-COMPTE.github.io/greendaysolution/`

### Utiliser le nom de domaine greendaysolution.fr (facultatif)
Dans **Settings → Pages → Custom domain**, saisissez `www.greendaysolution.fr`, puis chez l’hébergeur du domaine, créez un enregistrement **CNAME** `www` → `VOTRE-COMPTE.github.io`. Cochez ensuite **Enforce HTTPS**.

---

## Recevoir les commandes par e-mail (recommandé)

Sans réglage, quand un client valide son panier, le site lui propose d’envoyer sa demande **par e-mail** (sa messagerie s’ouvre avec le message déjà rédigé), de **télécharger le PDF** ou d’**appeler**.

Pour que les demandes arrivent **directement dans votre boîte mail**, sans que le client ait à faire autre chose :

1. Créez un compte gratuit sur [formspree.io](https://formspree.io) avec l’adresse qui doit recevoir les commandes (ex. contact@greendaysolution.fr).
2. Créez un formulaire : Formspree vous donne une adresse du type `https://formspree.io/f/abcdwxyz`.
3. Dans `index.html`, cherchez la ligne :
   ```js
   window.GDS_CONFIG = { formEndpoint: "" };
   ```
   et collez l’adresse entre les guillemets :
   ```js
   window.GDS_CONFIG = { formEndpoint: "https://formspree.io/f/abcdwxyz" };
   ```
4. Enregistrez le fichier sur GitHub (icône crayon → **Commit changes**).

Chaque demande arrive alors par e-mail avec son numéro (GDS-…), les coordonnées du client et la liste des articles. Le client voit « Votre demande est bien enregistrée » et peut toujours télécharger son PDF.

---

## Modifier le site

- **Textes, téléphone, adresse** : dans `index.html` (recherche avec Ctrl + F).
- **Photos des produits** : dossier `img/` (format `.webp`). Remplacez un fichier en gardant **exactement le même nom**.
- **Produits et références** : ils sont dans `index.html`, dans le bloc `<script type="application/json" id="data">`.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | tout le site (vitrine + espace commande) |
| `img/` | photos des produits |
| `map.webp`, `map_m.webp` | vue aérienne du golf (haute et basse définition) |
| `forest.webp` | forêt qui borde la carte sur les grands écrans |
| `hero.webp`, `hero_m.webp` | photo d’accueil (ordinateur, mobile) |
| `og.jpg` | image d’aperçu quand on partage le lien |
| `favicon.svg` | icône de l’onglet |
| `js/` | bibliothèques qui créent le PDF de commande |
| `404.html` | renvoie vers l’accueil si une page n’existe pas |
| `.nojekyll` | indique à GitHub de publier les fichiers tels quels |

Green Day Solution SARL · 21 rue du Gué, F-03100 Montluçon · 06 07 84 03 81 · contact@greendaysolution.fr
