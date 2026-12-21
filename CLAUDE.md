# Site Debi's Kitchen (debiskitchen.ch)

Site statique publié par GitHub Pages sur debiskitchen.ch (fichier `CNAME`, DNS chez Infomaniak).
Pages : accueil (`index.html`), `traiteur/`, `franchise/`, `chai/`, `contact/`. Styles communs dans `style.css`,
assemblage des adresses e-mail dans `site.js`. Pas d'étape de compilation.

## Menu du foodtruck (page d'accueil)

Le programme et les plats sont dans le `<script>` de `index.html` :
- `dishes` : une fiche par plat (nom, description, allergènes, prix). Chaque plat n'est décrit qu'une fois.
- `weeks` : le programme, une entrée par semaine (start = lundi, end = vendredi).
  2026 : service du mardi au vendredi (Pré-Lévêque arrêté, lundi « Libre ») → libellés du mardi au vendredi (« 8–11 déc »).
  À partir de 2027 : service du lundi au jeudi ; le vendredi, « vos plats viennent chez vous » dès 25 plats réservés
  (avec le foodtruck, ou livrés si Debi est ailleurs)
  → libellés du lundi au jeudi (« 11–14 janv »). Emplacements 2027 : lundi Varembé / Av. de France, mardi Bel-Air,
  mercredi Parc des Chaumettes, jeudi P+R Sécheron (arrêt TPG à confirmer), vendredi sur réservation via le formulaire
  `contact/#reservation` (pas de serveur : le formulaire prépare un e-mail vers info@debiskitchen.ch ; vendredi uniquement,
  25 plats minimum, au plus tôt le 15 janv 2027 et 3 jours à l'avance).
- Les blocs `.period` (`data-until` / `data-from`) basculent automatiquement entre l'organisation 2026 et 2027
  (texte d'accueil et section Emplacements) ; l'organisation 2027 s'affiche dès le 19 déc 2026 (début de la fermeture).
  Vendredi 2027 : « Libre », sur réservation dès 25 plats. Photo d'accueil : photo d'équipe (`images/equipe-hiver-2026.jpg`)
  jusqu'au 10 janv 2027, puis retour automatique à `images/varembe-coupe.png`.
  Une fermeture s'écrit avec `closed` à la place de `dish` (ex. fêtes 2026 : 19 déc–10 janv, reprise le mardi 12 janv 2027).

Seuls les plats inscrits dans `weeks` sont affichés ; les semaines passées disparaissent toutes seules.
Ordre des fiches : le pad thaï d'abord, puis les plats dans l'ordre où ils seront servis selon le programme.
Les fiches du satay et du basilic (pad kra pao) sont toujours affichées, même hors programme ;
les autres plats n'apparaissent que lorsqu'ils sont programmés.

### Rotation des plats (règle donnée par Debi)

Cycle de 6 semaines, puis on recommence. Les 5 premières semaines sont toujours les mêmes,
seule la 6e change :

1. Pad thaï
2. Satay
3. Pad thaï
4. Basilic (pad kra pao)
5. Pad thaï
6. Un plat à CHF 23 (curry japonais, japchae, laksa, gà façon « bì » ou bún ; le phở bò est à CHF 26)

### Prix

Prix affichés contenant compris ; −1 CHF si le client apporte son propre contenant.

- CHF 20 par défaut.
- CHF 23 : curry japonais, japchae, laksa, gà façon « bì », bún.
- CHF 26 : phở bò.
- Desserts CHF 6 (+2 CHF de consigne), boissons CHF 4.

## Produits

- Poulet IP Suisse (Genève), certifié halal. Le mot « halal » (sous-titre du menu et bloc Origine) renvoie au certificat
  `docs/certificat-halal-volailles-2026.pdf` (Mosquée de Lausanne pour Volailles Importations SA) :
  à remplacer chaque année par le nouveau certificat (il est renouvelé d'année en année).
- Tofu Bio Bourgeon.

## Contacts affichés

- E-mail : info@debiskitchen.ch (confirmé par Debi)
- Téléphone événements : +41 76 629 99 00 (confirmé)
- WhatsApp foodtruck : 076 026 40 57
- Instagram : https://www.instagram.com/debiskitchen.ch/ · Facebook : https://www.facebook.com/debiskitch.ch

## Avis Google

Badge statique (section `#avis` de `index.html`) : note et nombre d'avis mis à jour à la main
quand Debi les communique (dernière valeur : 4,7 – 165 avis).

## Page personnelle `complements/`

Calculatrice personnelle de Debi (ses compléments alimentaires), sans lien avec Debi's Kitchen :
pas de menu, pas de lien depuis le site, `noindex`. Elle ne doit JAMAIS contenir de données dans le code
(le dépôt est public) : Debi importe son fichier Excel, et tout reste dans le localStorage de son navigateur.
Safari efface ce stockage après 7 jours sans visite : la page invite à exporter en Excel après chaque mise à jour.
Formule : cp restants = arrondi((poids pot ouvert − 1,50 g de sachet de gel − poids pot vide sans sachet) / poids d'1 cp), min 0
(chaque pot contient toujours un sachet de 1,50 g, confirmé par Debi) ; pot ouvert non saisi = 0 cp ;
boîtes à commander = arrondi au-dessus((cp/jour × jours − (cp restants + boîtes neuves × cp/boîte)) / cp/boîte), min 0.

## Page `recettes/`

Recettes de Debi avec quantités ajustables au nombre de pièces (liste `RECIPES` dans le `<script>`).
Non liée depuis le site et `noindex` (mais lisible sur GitHub : le dépôt est public).
Malakoff : 45 g de préparation par pièce de 5 cm de diamètre (confirmé par Debi) ; proportions = sa note pour 1 kg de gruyère
(vin blanc, noix de muscade). Pour N pièces : N × 45 g de préparation répartis selon ces proportions ; 40 pièces par défaut.
