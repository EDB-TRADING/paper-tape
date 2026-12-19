# Paper Tape — server-side setup

A few of these need a couple of clicks in the Firebase console that only you
can do (this assistant has no access to your Firebase project). Everything
else — the code — is already done.

## 1. Login (now REQUIRED — do this first)

Login is no longer optional: the app shows a full-screen "connecte-toi" gate
the instant it loads, and nothing (terminal, classement, quiz…) is usable
until someone signs in. There is no more anonymous per-browser account.

Two ways to log in cohabit on that gate — a trader picks whichever they
prefer, and both land on the exact same account by email address (no
duplicate accounts, see the Google section further down for why):
- **Email + password** — two distinct buttons, "Créer un compte" and "Se
  connecter" (plus "Mot de passe oublié ?" for a reset, which also doubles
  as "set a password for the first time" — see the dedicated section
  further down).
- **Google** ("Continuer avec Google").

A third method — "Lien magique par email" (passwordless, Firebase-emailed
sign-in link) — existed for a while and has since been **removed**: it
added an "— ou, sans mot de passe —" button under the password fields, and
was taken back out because it made the gate more cluttered than it needed
to be with the password fields already there. No Firebase console change
needed for the removal — the same **Email/Password** toggle below still
covers plain password sign-in, it's just that the sub-setting for the
email-link variant is no longer used by the app (leaving it on in the
console, if it already was, is harmless). An account created back when the
link existed still logs in fine: "Mot de passe oublié ?" sets a password on
it, same as for an account created via Google.

**⚠️ One-time Firebase console step:** Authentication → Sign-in method →
enable **Email/Password** (toggle it on, Save). See the Google section
further down for its own one-time step (enabling that provider). Until
Email/Password is on, "Créer un compte" and "Se connecter" both fail with
"La connexion par email n'est pas encore activée...".

Nothing else to configure — no email templates, no verification required
for it to work (you can turn on email verification later in that same
console tab if you want, but the app doesn't require it).

## 2. Admin mode (code: `ADMIN321`)

Any trader who is logged in can open **Profil → Mode admin**, type the code
`ADMIN321`, and unlock an **Admin** tab that lists every trader (equity,
cash, open PnL, open positions, last activity), lets you expand full
account details, adjust a trader's cash balance, or fully reset an account
(cash, positions, orders, history, badges, journal, quiz/superflash scores).

Two important things to know:

- **The code itself is not real security.** It's a plain string sitting in
  this public JS file — anyone who opens devtools and reads the source can
  find it. Treat it as a "don't accidentally stumble into the admin panel"
  gate for your own bureau, not as a lock against a curious/motivated
  trader.
- **Reading everyone's data works immediately** — the classement already
  proves the app can read the whole `traders` collection. But **writing to
  someone else's account (reset, balance edit) needs a Firestore rules
  change**, because by default a trader's write access is scoped to their
  own document. Without the rule below, those two admin actions will fail
  with a permission error (you'll still see it happen live, harmlessly —
  nothing gets corrupted).

To actually enable admin writes: Firebase console → your project →
**Firestore Database** → **Rules** tab, and make sure the `traders`
match block looks like this (merge it into whatever you already have —
don't just paste over the whole file blindly if you've customized it):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /traders/{traderId} {
      allow read: if true;
      allow write: if request.auth != null && (
        request.auth.uid == traderId ||
        get(/databases/$(database)/documents/traders/$(request.auth.uid)).data.isAdmin == true
      );
    }
  }
}
```

Click **Publish**. What this does: everyone can keep reading the collection
(classement, admin panel), everyone can keep writing their own doc as
before, and anyone whose own doc has `isAdmin: true` (set automatically the
moment they successfully enter `ADMIN321` in the app) can now also write to
*any* trader's doc. If you ever want to revoke someone's admin power, open
their doc in the Firestore console (`traders/<their-uid>`) and flip
`isAdmin` to `false` — there's no in-app "remove admin" button on purpose.

### Missing rule for `feedback` (bugs/idées) — likely why anonymous posts don't show up for other traders

This one was an oversight on my part: when the 💬 bug/idea feedback feature
was added, I never gave you a Firestore rule for its `feedback` collection.
If your rules file has no `match /feedback/{...}` block at all, Firestore
denies everyone but you from reading it (you still see your own posts
locally the instant you send them — that's the app showing your own pending
write before the server has even confirmed it — which is exactly why it can
*look* like it "worked" for you while nobody else can actually see it).

Add this block next to the `traders` one:

```
    match /feedback/{feedbackId} {
      allow read, create: if request.auth != null;
      allow delete: if request.auth != null &&
        get(/databases/$(database)/documents/traders/$(request.auth.uid)).data.isAdmin == true;
      allow update: if false;
    }
```

Important: **read access here is all-or-nothing, not per-document** — every
signed-in trader can read every feedback doc, the same way an admin can.
The "anonyme" vs. public choice in the app (the checkbox when sending a
bug/idea) only controls whether the *app's UI* shows the sender's name —
it's not (and isn't meant to be) enforced by the database. If you instead
write a rule that tries to hide anonymous docs from non-admins at the
database level (e.g. checking `resource.data.anonymous`), you'll break the
feature two ways: your own admin "Retours" panel would lose the ability to
read entries other than your own via listing, and — this is almost
certainly what happened — every OTHER trader's query would silently have
anonymous posts filtered out of their results by Firestore itself, so
anonymous feedback would only ever be visible to whoever sent it. If you've
already published a rule like that, replace it with the block above.

## 2bis. Abonnement EDB+ (25€/an, activation manuelle par un admin)

EDB+ est un abonnement association à 25€/an qui débloque : le challenge prop
firm démo, les quiz, les fiches Connaissances, les actualités marché, et le
changement de thème (les 6 thèmes, y compris les 4 déjà existants — un
trader non-EDB+ reste bloqué sur le thème par défaut "Ember"). **Aucun
paiement en ligne n'est intégré dans l'app** — c'était un choix délibéré,
pas une limitation technique : le trader paie en dehors de l'app (espèces,
virement, HelloAsso...) et un membre du bureau active manuellement son
compte, exactement comme pour le mode admin ci-dessus.

**Important : il n'y a pas de rétrocompatibilité.** Tous les comptes créés
avant l'ajout d'EDB+ perdent l'accès à ces fonctionnalités tant qu'un admin
ne leur active pas `edbPlus` — y compris ton propre compte si tu testais déjà
le challenge, le quiz ou un autre thème que Ember avant cette mise à jour.
Ce n'est pas un bug, c'est le fonctionnement voulu ("tout le monde doit
payer", décision prise explicitement plutôt que la recommandation par
défaut).

**Côté trader :** dans Profil, une carte "EDB+" explique l'offre et propose
un bouton "Je souhaite m'abonner à EDB+". Ce bouton ne fait qu'enregistrer
une demande (`edbPlusRequested: true`) — il ne débite rien et ne débloque
rien tout seul. Les onglets Quiz/Connaissances/Actualités restent visibles
et cliquables pour tout le monde (pas cachés), mais affichent un écran
"EDB+ requis" à la place du contenu tant que le compte n'est pas activé.

**Côté admin :** dans **Profil → Mode admin** (code `ADMIN321`) puis
l'onglet **Admin**, chaque ligne du tableau a désormais une colonne "EDB+"
(✅ Actif / ⏳ Demande / —) et un bouton "Activer EDB+" / "Retirer EDB+".
Cliquer dessus fait un `update()` Firestore sur `edbPlus` (et efface
`edbPlusRequested` au passage) — à faire une fois le paiement effectivement
reçu, pas avant. Comme pour `isAdmin`, ce bouton utilise les mêmes règles
Firestore admin déjà en place (section 2 ci-dessus) : si elles ne sont pas
déployées, le bouton échouera proprement avec un message d'erreur plutôt que
de casser quoi que ce soit.

**Même mise en garde que pour `isAdmin` : ce n'est pas une sécurité
béton.** Les règles Firestore actuelles laissent un trader écrire librement
sur son propre document — un élève un peu bidouilleur pourrait en théorie
ouvrir les devtools et s'auto-attribuer `edbPlus: true` sans payer. Pour un
outil pédagogique interne à une asso étudiante, ce risque est probablement
acceptable (exactement le même arbitrage que pour le code admin). Si tu veux
te blinder davantage, tu peux durcir la règle `traders` pour interdire à un
trader de modifier `edbPlus` ou `isAdmin` sur son propre document — seul un
compte déjà admin pourrait alors les faire évoluer, y compris pour lui-même :

```
    match /traders/{traderId} {
      allow read: if true;
      allow create: if request.auth != null && request.auth.uid == traderId;
      allow update: if request.auth != null && (
        (request.auth.uid == traderId &&
          request.resource.data.isAdmin == resource.data.isAdmin &&
          request.resource.data.edbPlus == resource.data.edbPlus) ||
        get(/databases/$(database)/documents/traders/$(request.auth.uid)).data.isAdmin == true
      );
    }
```

Ce n'est pas déployé par défaut (ça demande de fusionner avec tes règles
`traders` existantes et ça change le comportement de `create`/`update`),
c'est juste une option si tu veux fermer cette porte plus tard.

### Chat EDB+ — nécessite une nouvelle règle Firestore (`edbplusChats`)

Quand un trader clique sur "Je souhaite m'abonner à EDB+" dans Profil,
l'app ouvre une conversation 1:1 avec le bureau (un fil par trader, stocké
dans une nouvelle collection Firestore `edbplusChats`, un document par
trader) et envoie automatiquement le message "Je veux devenir membre de
EDB+". Le trader peut continuer à écrire dedans, et toi (ou un autre admin)
tu réponds directement depuis **Admin → Discussions EDB+** — chaque fil
liste le dernier message, qui l'a envoyé, et une ligne orange "⏳ À
répondre" pour repérer d'un coup d'œil ce qui attend une réponse. Quand tu
actives EDB+ pour un trader (bouton "Activer EDB+"), l'app poste
automatiquement un message de confirmation dans son fil et le marque
"Fermée".

**Comme pour `feedback`, ça ne marche pas sans règle dédiée** — sans elle,
Firestore refuse toute lecture/écriture sur cette collection et le chat
affichera "Conversation indisponible" des deux côtés. Ajoute ce bloc à côté
des autres dans **Firestore Database → Rules** :

```
    match /edbplusChats/{traderId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && (
        request.auth.uid == traderId ||
        get(/databases/$(database)/documents/traders/$(request.auth.uid)).data.isAdmin == true
      );
    }
```

Click **Publish**. Même logique que `feedback` : la lecture est all-or-
nothing (tout trader connecté peut lire toutes les discussions en listant
la collection, comme un admin) — pour un chat qui ne concerne qu'une
demande d'abonnement, ça n'a rien de sensible, mais si tu ajoutes plus tard
un usage plus privé de ce canal, restreins cette règle en conséquence.
L'écriture, elle, est scopée : un trader ne peut écrire que dans *son
propre* fil (`edbplusChats/<son-uid>`), un admin peut écrire dans
n'importe lequel.

### Chat global — nécessite une nouvelle règle Firestore (`globalChat`)

Nouvel onglet **Chat** dans la nav (visible par tous, pas réservé aux
membres EDB+) : un salon commun où n'importe quel trader connecté peut
écrire, partager une image, modifier ou supprimer ses propres messages, et
envoyer une "carte PnL" (le résumé visuel d'un trade clôturé, généré depuis
Profil → Historique) directement dans la conversation. Chaque message est un
document dans une nouvelle collection Firestore `globalChat` (un document
par message, `authorId` = l'uid de l'auteur).

**Comme pour `feedback` et `edbplusChats`, ça ne marche pas sans règle
dédiée** — sans elle, Firestore refuse toute lecture/écriture et le chat
affiche "Chat indisponible". Ajoute ce bloc à côté des autres dans
**Firestore Database → Rules** :

```
    match /globalChat/{messageId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null &&
        request.resource.data.authorId == request.auth.uid;
      allow update: if request.auth != null && (
        resource.data.authorId == request.auth.uid ||
        (
          request.resource.data.diff(resource.data).affectedKeys().hasOnly(["reactions"]) &&
          request.resource.data.reactions.diff(resource.data.get("reactions", {})).affectedKeys().hasOnly([request.auth.uid])
        )
      );
      allow delete: if request.auth != null && (
        resource.data.authorId == request.auth.uid ||
        get(/databases/$(database)/documents/traders/$(request.auth.uid)).data.isAdmin == true
      );
    }
```

Click **Publish**. Logique : tout trader connecté peut lire tout le salon
(c'est un chat public, pas privé comme `edbplusChats`) et créer un message
tant que le `authorId` du document correspond bien à son propre uid (on ne
peut pas poster au nom de quelqu'un d'autre) ; modifier le texte d'un
message n'est permis qu'à son auteur (c'est ce qui alimente le bouton
"modifier" et le badge "(modifié)") — **sauf** pour la réaction pouce
(👍, voir plus bas) : n'importe quel trader connecté peut aussi écrire dans
un message qui n'est pas le sien, mais seulement s'il ne touche que le
champ `reactions`, et uniquement sa propre clé à l'intérieur (impossible de
retirer/ajouter le pouce de quelqu'un d'autre) ; supprimer est permis à
l'auteur du message **ou** à un admin (pouvoir de modération, même pattern
que la suppression dans "Retours").

Les images partagées dans le chat utilisent aussi Firebase Storage (voir
section 5 ci-dessous pour l'activer si ce n'est pas déjà fait) — il faut en
plus ajouter le chemin `chat/{uid}/{postId}` à ses règles Storage, sinon le
bouton image du chat échouera avec "Stockage indisponible" même si les
règles Firestore ci-dessus sont bien publiées.

### Trades EDB+ — nécessite une nouvelle règle Firestore (`edbTrades`)

Nouvel onglet **Trades EDB+** dans la nav, réservé aux membres EDB+ (même
paywall que Quiz/Connaissances/Actualités/Challenge pour un non-membre) : le
bureau y partage des trades (symbole, sens, entrée, stop, take profit,
commentaire, et en option une capture d'écran), et peut en marquer un comme
"Swing hebdo" pour le mettre en avant en haut de la page — les trades
précédents restent visibles dans la liste en dessous. Publier, clôturer
(renseigner un prix de sortie) et supprimer un trade se fait depuis **Admin
→ Trades EDB+ — publier un trade** ; les membres EDB+ ne font que lire le
flux (et cliquer une image pour l'agrandir), aucune action côté trader.
Chaque trade est un document dans une nouvelle collection Firestore
`edbTrades` ; la capture d'écran, si l'admin en joint une, est stockée à
part dans **Firebase Storage** (voir §5 plus bas pour la règle
`edbtrades/{tradeId}`) — sans cette règle Storage, la publication d'un trade
avec image échouera avec "Stockage indisponible pour le moment", mais un
trade sans image publiera toujours normalement.

**Comme pour `feedback`, `edbplusChats` et `globalChat`, ça ne marche pas
sans règle dédiée** — sans elle, Firestore refuse toute lecture/écriture :
le formulaire admin échouera avec un message d'erreur, et la page Trades
EDB+ affichera "Trades indisponibles". Ajoute ce bloc à côté des autres
dans **Firestore Database → Rules** :

```
    match /edbTrades/{tradeId} {
      allow read: if request.auth != null;
      allow create, delete: if request.auth != null &&
        get(/databases/$(database)/documents/traders/$(request.auth.uid)).data.isAdmin == true;
      allow update: if request.auth != null && (
        get(/databases/$(database)/documents/traders/$(request.auth.uid)).data.isAdmin == true ||
        (
          request.resource.data.diff(resource.data).affectedKeys().hasOnly(["reactions"]) &&
          request.resource.data.reactions.diff(resource.data.get("reactions", {})).affectedKeys().hasOnly([request.auth.uid])
        )
      );
    }
```

Click **Publish**. Logique : tout membre EDB+ (en fait, tout trader
connecté — la lecture est all-or-nothing comme pour `feedback` et
`edbplusChats`, c'est le paywall côté app qui cache la page à un non-membre,
pas la règle) peut lire le flux de trades ; seul un compte admin peut
publier ou supprimer un trade ; modifier un trade (clôturer, changer un
prix…) reste réservé à l'admin aussi, **sauf** pour la réaction pouce (👍,
voir plus bas) — un trader normal peut écrire dans un trade qu'il n'a pas
publié, mais seulement pour poser/retirer son propre pouce dans le champ
`reactions`, rien d'autre sur le document.

### Analyses EDB+ — nouvel onglet "🧠 Analyse" dans Trades EDB+, nécessite une nouvelle règle Firestore (`edbAnalyses`)

La page **Trades EDB+** a maintenant deux sous-onglets : **📈 Trades** (déjà
documenté juste au-dessus, inchangé) et **🧠 Analyse**, nouveau — un fil où
le bureau poste sa lecture du marché (texte libre + captures d'écran
optionnelles), taguée **🕯️ Du jour** ou **🔭 HTF** (higher timeframe), avec
en option un actif précis ou "Marché général" si l'analyse ne porte pas sur
un actif particulier. Publier et supprimer une analyse se fait depuis
**Admin → Analyses EDB+ — publier une analyse** (juste en dessous du
formulaire de publication de trade) ; les membres EDB+ ne font que lire le
fil (avec la même réaction pouce que les trades), aucune action côté
trader. C'est une collection Firestore séparée, **`edbAnalyses`** — pas un
simple type ajouté à `edbTrades` — parce qu'une analyse n'a ni sens
(long/short), ni entrée/sortie/SL/TP, ni PnL : juste un texte, un horizon,
un actif optionnel et des images, donc réutiliser la forme d'un trade
aurait laissé chaque analyse avec une pile de champs trade inutilisés.

**Même chose que pour `edbTrades` : ça ne marche pas sans règle dédiée** —
sans elle, Firestore refuse toute lecture/écriture : le formulaire admin
échouera avec un message d'erreur, et le sous-onglet Analyse affichera
"Analyses indisponibles". Ajoute ce bloc à côté des autres dans **Firestore
Database → Rules** :

```
    match /edbAnalyses/{analysisId} {
      allow read: if request.auth != null;
      allow create, delete: if request.auth != null &&
        get(/databases/$(database)/documents/traders/$(request.auth.uid)).data.isAdmin == true;
      allow update: if request.auth != null && (
        get(/databases/$(database)/documents/traders/$(request.auth.uid)).data.isAdmin == true ||
        (
          request.resource.data.diff(resource.data).affectedKeys().hasOnly(["reactions"]) &&
          request.resource.data.reactions.diff(resource.data.get("reactions", {})).affectedKeys().hasOnly([request.auth.uid])
        )
      );
    }
```

Click **Publish** — c'est exactement la même logique que la règle
`edbTrades` (lecture ouverte à tout trader connecté, écriture/suppression
réservée à l'admin, sauf la réaction pouce que n'importe qui peut poser sur
sa propre clé dans `reactions`). Les captures d'écran, si l'admin en joint,
utilisent aussi **Firebase Storage** — voir §5 plus bas pour la règle
`edbanalyses/{analysisId}` à ajouter, sinon la publication échouera avec
"Stockage indisponible pour le moment" dès qu'une image est jointe (une
analyse texte seul, sans image, publie très bien sans cette règle Storage).

## 3. Widgets (drag, hide, reposition) — no setup needed

The 🧩 button next to the theme switcher opens a panel to show/hide any
terminal widget, and each widget's "⠿" grip can be dragged to reorder it
within or between the three columns. This is purely a per-browser display
preference stored in `localStorage`, like the theme — nothing to configure,
and it doesn't touch anyone's account data.

Three widgets — **Carnet d'ordres** (orderbook), **Calendrier économique**
and **Calculateur de taille** — ship hidden by default *and* are an EDB+
perk on top of that: a non-member sees them greyed out with a 🔒 in the
panel (clicking one jumps to the EDB+ page, same as a locked theme dot) and
can't turn them on. Same "display-only lock" trick as the theme: their real
show/hide choice is never erased from `localStorage`, it's just forced
hidden while locked, and comes right back the instant an admin activates
EDB+ for them.

## 4. Server-side order execution (fills/TP/SL/liquidations while offline)

Without this, a trader's positions only fluctuate and their limit/TP/SL
orders only fill while their own browser tab is open — the app is 100%
client-side otherwise. This adds a Cloud Function (`functions/`) that takes
over for a trader once their tab has been closed/idle for about a minute:
it fills pending orders, triggers TP/SL, checks liquidations, and refreshes
their `equity` so the leaderboard keeps moving for them too. Full design
notes are in the comment at the top of `functions/index.js`.

**v2 update — now covers BOTH books.** The first version of this function
only ever watched the "normal" $100k account. A trader's prop-challenge
book (`propBook`) got no server-side coverage at all: if you set a stop-loss
on a prop position and closed the tab, it would only get checked again the
next time *your own browser* ran a price tick — you could come back to find
it filled far past your stop, exactly like the normal book before this
function existed. `functions/index.js` now processes both books every run,
independently, and also re-checks the prop challenge's daily-loss / max-
drawdown limits server-side so a challenge can't silently blow through them
while you're offline either. Two smaller bugs found and fixed while doing
this: this file's fee rate had drifted to 0.05% (the app now charges 0.04%
taker / 0.02% maker — it was changed at some point and this file never got
updated to match), and two assets (EURUSD, SILVER) were missing from this
file's asset list entirely, so they silently had no server-side coverage
even on the normal book. Both are fixed now.

**What's still explicitly NOT covered** (a deliberate scope line, not an
oversight): passing a challenge step (step 1 → step 2 → funded) is still
only recognized the next time you open the app yourself — if you hit your
profit target while offline, it just shows up a bit later than instantly,
with no money or fairness impact. Only the *failing* half (daily-loss /
drawdown breach) is enforced server-side, which is the half that actually
protects you. Copy-trading mirroring also stays client-only — a limit order
that fills while idle with copy-trading on won't mirror onto the other book
until you're back (a narrow edge case: new manual entries submitted live
already mirror instantly, as before).

1. Firebase console → your project → the gear icon → **Usage and billing** →
   upgrade to the **Blaze** (pay-as-you-go) plan. Cloud Functions need
   outbound network access (to call Binance/Crypto.com), which the free
   Spark plan doesn't allow. At this scale — one run per minute, a handful
   of small HTTP calls — you should comfortably stay inside the free
   monthly quota (i.e. ~$0/month), but Blaze does require a card on file.
2. Install the Firebase CLI if you don't have it: `npm install -g firebase-tools`,
   then `firebase login`.
3. From this project's root folder (the one containing `functions/` and
   `index.html`), run once: `firebase init functions` — when it asks,
   pick "Use an existing project" → `paper-tape-edb`, and when it asks
   whether to overwrite `functions/index.js` / `functions/package.json`,
   say **no** (they're already written). If you'd already deployed the v1
   version of this function before, you don't need to do anything special —
   `firebase deploy --only functions` below just replaces it in place, same
   function name (`paperTapeMark`), same schedule.
4. Deploy: `firebase deploy --only functions`.
5. Verify: Firebase console → **Functions** should show `paperTapeMark`
   running every minute with green/healthy status. To see it actually do
   something: open a position on your normal book AND start/have a prop
   challenge with an open position on it, from two different
   accounts/browsers if you want to see both at once, close the tab(s),
   wait ~2 minutes, then check Firestore → `traders` → the doc — `equity`
   **and now `propEquity`** (if that trader has a prop book) and
   `serverMarkedAt` should have updated on their own.

## 5. Photo de profil et feed (captures d'écran) — needs Firebase Storage

Two Profil-tab features — a custom profile photo, and a public "feed" where
a trader can post screenshots that others see by clicking their name in the
classement — plus the global chat's image messages and the admin's trade
screenshots on the Trades EDB+ page, all upload images to **Firebase
Storage**, not Firestore. **Without the setup below, every upload button
will just show "Stockage indisponible pour le moment"** — harmless, nothing
crashes, but nobody can actually post a photo until you do this.

1. Firebase console → your project → **Storage** (left sidebar) → if you've
   never opened this before, click **Get started** and accept the default
   location/settings. This requires the **Blaze** plan (same one used for
   Cloud Functions in step 4 above — if you already did that step, you're
   already on it).
2. Storage → **Rules** tab, and replace the default rules with:

```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /avatars/{uid} {
      allow read: if true;
      allow write: if request.auth != null && request.auth.uid == uid
                   && request.resource.size < 4 * 1024 * 1024
                   && request.resource.contentType.matches('image/.*');
    }
    match /feed/{uid}/{postId} {
      allow read: if true;
      allow write: if request.auth != null && request.auth.uid == uid
                   && request.resource.size < 6 * 1024 * 1024
                   && request.resource.contentType.matches('image/.*');
    }
    match /chat/{uid}/{postId} {
      allow read: if true;
      allow write: if request.auth != null && request.auth.uid == uid
                   && request.resource.size < 6 * 1024 * 1024
                   && request.resource.contentType.matches('image/.*');
    }
    match /edbtrades/{tradeId} {
      allow read: if true;
      allow write: if request.auth != null
                   && firestore.get(/databases/(default)/documents/traders/$(request.auth.uid)).data.isAdmin == true
                   && request.resource.size < 6 * 1024 * 1024
                   && request.resource.contentType.matches('image/.*');
    }
    match /edbanalyses/{analysisId} {
      allow read: if true;
      allow write: if request.auth != null
                   && firestore.get(/databases/(default)/documents/traders/$(request.auth.uid)).data.isAdmin == true
                   && request.resource.size < 6 * 1024 * 1024
                   && request.resource.contentType.matches('image/.*');
    }
  }
}
```

Click **Publish**. What this does: anyone can *view* any photo (avatars,
feed images, chat images and now trade screenshots are all public, like the
classement itself), but a trader can only *upload* to their own path
(`avatars/<their-uid>` for the profile photo, `feed/<their-uid>/<postId>`
for a feed post, `chat/<their-uid>/<postId>` for an image shared in the
global chat) — one file per trader for the avatar (a new upload just
overwrites the old one), up to 30 kept per trader in the feed (the oldest
quietly drop off past that, same pattern as the trading journal), and one
file per chat message (removed automatically from Storage when that message
is deleted). The size/type checks reject anything that isn't a reasonably-
sized image, matching the limits already enforced in the app's own UI.

The new `edbtrades/{tradeId}` block is different: a trade screenshot isn't
owned by any one trader's uid the way an avatar or feed post is, it's bureau
content — so instead of checking `request.auth.uid` against the path, it
reuses the same cross-service admin check as the `edbTrades` Firestore rule
above (`firestore.get(...).data.isAdmin == true`), a Storage Rules v2
feature that lets a Storage rule read a Firestore document. Only an admin
account can upload or overwrite a trade image; everyone signed in (in
practice, every EDB+ member, since that's who can even see the Trades EDB+
page) can view one once published, and the app deletes the Storage object
itself when the bureau deletes the trade it belongs to. `edbanalyses/{analysisId}`
(for the "🧠 Analyse" sub-tab's screenshots) is the exact same rule, same
reasoning, just for the `edbAnalyses` collection instead.

If you've already deployed the Storage rules from a previous version of
this doc (before the `chat/{uid}/{postId}`, `edbtrades/{tradeId}` or
`edbanalyses/{analysisId}` blocks existed), just add the missing `match`
block(s) into your existing rules and re-publish — no need to touch the
blocks you already have.

### One known limitation

This hands off between "your browser is handling it live" and "the server
has taken over" based on a heartbeat (a timestamp your browser refreshes
every 10s while you have something open). A tab that's open but pushed to
the background by the OS/browser (not closed, just not focused for a long
time) can have its timers throttled enough to look idle to the server —
in the rare case both somehow act on the same order in the same instant,
whichever write lands first wins and the other is simply stale (no
double-charging, but it's not a fully transaction-safe design). For a
paper-trading teaching tool this trade-off is reasonable; flagging it
in case EDB ever wants this hardened further (real Firestore transactions
per-order) down the line.

## 6. Engagement — classement hebdomadaire, série de connexion, concours

Three additions aimed at retention (élèves qui ouvrent quelques positions
puis décrochent). No Firestore rules changes needed for any of them — all
three only write fields on a trader's own document, already covered by the
`traders` rule from step 2.

**Classement hebdomadaire** (onglet Classement → "Cette semaine") — un PnL
qui repart à zéro chaque lundi (heure de Paris), en plus du classement
général. Ça a besoin d'une nouvelle Cloud Function, **`weeklyLeaderboardReset`**,
exportée depuis le même `functions/index.js` que `paperTapeMark` — donc le
`firebase deploy --only functions` de l'étape 4 ci-dessus déploie les deux
d'un coup, rien de plus à faire côté Firebase si tu as déjà fait cette
étape. Elle tourne une fois par semaine (lundi 00:00 Paris) et parcourt
TOUTE la collection `traders` pour figer le point de départ de chacun — donc
volontairement pas soumise au filtre `hasOpenActivity` de `paperTapeMark`
(un compte inactif doit aussi repartir à zéro). Ce coût reste négligeable :
52 scans complets par an, à comparer aux 1440 scans par jour qu'on vient de
supprimer de `paperTapeMark`. À vérifier après déploiement : Firebase
console → Functions → `weeklyLeaderboardReset` doit apparaître à côté de
`paperTapeMark`, prochaine exécution prévue le lundi suivant.

**Série de connexion** (badges 🔥 3/7/30 jours, visibles dans Profil → Mes
badges) — purement client, rien à déployer. Un badge séparé du "trade
streak" (gains/pertes consécutifs) déjà existant : celui-ci compte les jours
où le compte s'est reconnecté, pas le nombre de trades.

**Concours Trading** (nouvel onglet public 🎁 Concours, visible par tous,
pas besoin d'être EDB+) — présente un concours avec 3 comptes Prop Firm
offerts par l'association aux 3 premiers du classement compte normal, sous
réserve d'au moins 30 positions clôturées "qualifiées" (PnL, gain ou perte,
d'au moins 1 000 $ — filtre anti-triche qui élimine à la fois les micro-
trades et l'astuce "cliquer 30 fois avec une taille minuscule": tant que le
symbole/sens/mode ne change pas, le moteur fusionne ces clics en une seule
position ouverte, donc sa clôture ne compte que pour une seule position
qualifiée). Deux réglages à ajuster toi-même dans `index.html`, cherche
`CONTEST_START_AT` et `CONTEST_PRIZES` :

- `CONTEST_START_AT` — date de lancement réelle du concours (les trades
  clôturés avant ne comptent pas). Mets `null` pour compter tout
  l'historique existant si tu préfères.
- `CONTEST_PRIZES` — les 3 libellés de prix affichés sur le podium. Aucun
  paiement n'est intégré dans l'app (comme pour EDB+) : c'est purement
  déclaratif, à toi d'acheter/attribuer les vrais comptes prop firm une fois
  le concours terminé.

**Anti-triche — détection de hedging** — le règlement du concours interdit
le hedging (Long + Short en même temps sur un même actif, ou sur des actifs
crypto corrélés entre eux : BTC/ETH/SOL/HYPE — groupe modifiable dans
`index.html`, cherche `HEDGE_GROUPS`). Rien à déployer : dans **Admin →
Traders**, cliquer sur un trader pour déplier sa fiche affiche maintenant en
premier un encart "Analyse anti-triche (concours)" — 🟢 légitime, 🟠
chevauchement détecté mais sans impact sur ses trades qualifiés, ou 🔴
hedging avéré avec le détail des deux positions en cause. C'est un outil de
suspicion, pas un juge automatique : la décision de disqualifier reste
manuelle. Un effet de bord utile de cette fonctionnalité : les trades
clôturés côté serveur par `paperTapeMark` (compte resté ouvert, tab fermé)
enregistrent maintenant les mêmes champs que ceux clôturés depuis le
navigateur (`openedAt`, `entryPrice`, `notional`, etc.) — avant ce correctif
ils en manquaient plusieurs, ce qui aurait rendu cette analyse aveugle sur
les trades clôturés pendant que le trader était hors ligne. Redéployer les
Cloud Functions (`firebase deploy --only functions`) pour que ce correctif
s'applique aux prochains trades clôturés côté serveur.

**Règles du Challenge Prop Firm — déjà calquées sur FTMO** — `CHALLENGE_STEPS`
et `CHALLENGE_RULES` dans `index.html` (Étape 1 +10%, Étape 2 +5%, perte
journalière max -5%, drawdown max -10% statique sur le capital de départ, 4
jours de trading min. par étape) reproduisent déjà exactement les règles
publiées par FTMO pour son évaluation 2 étapes (vérifié en septembre 2026).
Rien à changer ici — le -10% de drawdown n'est pas "gentil", c'est le vrai
chiffre FTMO.

**Concours EDB+ "Challenge Hardcore"** (nouvel encart sur la page 🎁
Concours, visible uniquement pour les membres EDB+) — récompense les
traders qui valident le Challenge Prop Firm complet (Étape 1 + Étape 2 →
compte financé) **cinq fois sur le palier 200 000 $ précisément** (les
autres paliers ne comptent pas). Une fois les 5 réussites cumulées, l'EDB
s'engage à offrir un vrai challenge prop firm à 100 000 $ (argent réel, hors
simulation — rien d'automatisé côté app, ça reste à organiser manuellement
par le bureau une fois qu'un trader atteint l'objectif). Rien à déployer :
purement client, comme la série de connexion — le compteur
(`hardcore200kPasses`) vit sur le document du trader et s'incrémente tout
seul à chaque compte financé sur le palier 200k. Réglages ajustables dans
`index.html` si besoin : `HARDCORE_200K_TARGET` (nombre de réussites
requises, actuellement 5) et `HARDCORE_REWARD_LABEL` (le texte du prix
affiché).

**Habillage "Apple marketing" de la page Concours EDB+ débloquée** — la
section qui s'affiche une fois EDB+ actif (hero, description, barre de
progression, règlement) utilise maintenant des transitions "fade + slide" au
scroll (`IntersectionObserver`, classe `.reveal` → `.reveal.is-visible`) et
3 photos de fond en arrière-plan. Point important : contrairement à toutes
les autres images du site (logos, captures, photos des autres pages EDB+),
**ces 3 photos ne sont pas des fichiers à uploader sur GitHub** — elles
pointent directement vers des URLs Pexels (`https://images.pexels.com/...`,
licence gratuite, aucune attribution requise) via `background-image:url(...)`.
Rien à déployer côté Firebase ni à uploader côté GitHub pour cette page :
seul `index.html` doit être remplacé. Conséquence à connaître : ces 3
sections dépendent d'un accès internet du navigateur du trader vers le CDN
Pexels au moment de l'affichage — si Pexels change un jour ses URLs ou
retire ces photos, les sections afficheraient un fond uni/vide à la place de
la photo (le texte et la barre de progression, eux, restent lisibles quoi
qu'il arrive). Si tu préfères un jour héberger ces images toi-même (comme le
reste du site), remplace simplement les 3 URLs `https://images.pexels.com/...`
dans le CSS/HTML par des noms de fichiers locaux et uploade les photos à côté
d'`index.html`, exactement comme pour les autres images EDB+.

**"Trade EDB" republié en récap** — dans **Admin → Trades EDB+**, le type
"Trade EDB" (par opposition à "Swing hebdo") est maintenant publié direct en
statut clôturé : jamais "En cours", jamais de bouton Clôturer, puisque ce
n'est pas une position suivie en direct. Un nouveau champ optionnel "Prix de
sortie" apparaît dans le formulaire uniquement pour ce type — renseigné, le
trade affiche son résultat (%) comme avant ; laissé vide, il affiche juste
"Récap" (partage d'idée/analyse sans résultat chiffré). "Swing hebdo" est
inchangé : publié ouvert, mis en avant en haut de la page, à clôturer
toi-même plus tard via le bouton Clôturer. Rien à déployer, purement client.

**Anti-triche — concentration du PnL (concours)** — deuxième faille de la
règle "30 trades qualifiés", distincte du hedging : rien n'empêchait un
trader de compléter ses 30 trades avec des clôtures à peine au-dessus de
1 000 $ pendant que 1 à 5 gros paris portaient tout le résultat — pas une
vraie régularité. **Admin → Traders**, fiche d'un trader : nouvel encart
"Analyse anti-triche — concentration du PnL (concours)" sous celui du
hedging — 🟢 régulier, ou 🔴 si les 5 plus grosses positions qualifiées
pèsent 60% ou plus du PnL cumulé de ses trades qualifiés (seuil réglable
dans `index.html`, `CONTEST_CONCENTRATION_WARN_PCT` et
`CONTEST_CONCENTRATION_TOP_N`). Comme le hedging, c'est un outil de
suspicion pour le bureau, pas une disqualification automatique. Le
règlement affiché sur la page Concours mentionne maintenant cette règle.
Rien à déployer, purement client.

**Profil de risque (Admin → Traders)** — nouvel encart affiché pour TOUS les
traders (pas seulement ceux du concours) en tête de leur fiche détail, juste
après "Compte" : levier moyen/max utilisé et part de trades à fort levier
(≥x50), marge engagée par trade en % du capital de départ, amplitude
moyenne du PnL rapportée au repère "risque 1%" déjà utilisé pour le
concours, corrélation statistique (Pearson) entre le levier utilisé et
l'ampleur du PnL — un r élevé confirme que les gros résultats d'un trader
viennent du levier, pas de lectures de marché exceptionnelles — et une
mesure de régularité (taux de trades gagnants, part du PnL portée par ses 5
plus grosses positions). Purement descriptif, aucun seuil n'entraîne quoi
que ce soit automatiquement — un outil de lecture pour discuter avec un
trader, pas un juge. Rien à déployer, purement client. Réglable dans
`index.html` : `RISK_PROFILE_HIGH_LEVERAGE` (actuellement x50) et
`RISK_PROFILE_MIN_TRADES` (nombre minimum de trades clôturés avant
d'afficher quoi que ce soit, actuellement 5).

**Levier du Challenge Prop Firm plafonné à x20** — comparé aux vrais prop
firms crypto (la plupart tournent entre x1 et x5 ; x20 est déjà le haut de
fourchette chez les plus permissifs comme "For Traders" — voir la
comparaison chiffrée que je t'ai donnée dans le chat), le x200 hérité du
compte normal EDB+ était très éloigné du réel — et c'est probablement ce
qui expliquait le trade au PnL "bizarre" remonté par Anaël (frais énormes
sur un notionnel démesuré pour un mouvement de prix minuscule). Le Challenge
plafonne maintenant le levier à x20 (`CHALLENGE_LEVERAGE_CAP` dans
`index.html`) dès qu'un trader est sur le compte prop firm — slider,
préréglages (x50/x100/x200 grisés avec l'infobulle correspondante) et clic
direct sur un préréglage sont tous les trois bridés, indépendamment du
statut EDB+ (qui donne accès au Challenge, mais pas à plus de x20 une fois
dedans). Le compte normal EDB+ garde son x200 habituel, rien n'y change. La
grille de comparaison sur la page Challenge affiche maintenant une ligne
"Levier max". Rien à déployer, purement client.

**Concours EDB+ (Challenge Hardcore) — nouvelle page dédiée, limite
d'ouvertures, et exigence de vrais trades** — trois changements liés :

1. *Nouvelle page* — le Challenge Hardoore (5x le Challenge 200k → une
   Prop 100k) a quitté la page Concours normale pour son propre onglet
   **"💎 Concours EDB+"**, juste après "Concours" dans la barre de nav.
   Comme Quiz/Connaissances/Challenge/Trades EDB+, l'onglet est visible par
   TOUS les membres EDB (même non-EDB+) — un badge 🔒 apparaît dessus pour
   les non-membres — mais son contenu diffère : un non-EDB+ voit une accroche
   commerciale ("Challenge 200 000 $ — une vraie Prop Firm 100 000 $ à la
   clé") avec un bouton vers la page EDB+, SANS le détail des règles ; un
   membre EDB+ voit la vraie page (progression, règlement complet, compteur
   d'ouvertures). Gérée par `renderHardcoreChallenge()`, qui bascule entre
   les deux blocs (`#concoursedbplus-locked` / `#concoursedbplus-unlocked`)
   selon `isEdbPlus()`.
2. *Limite d'ouvertures* — un trader ne peut plus démarrer le Challenge
   200 000 $ que 15 fois au total (compteur à vie,
   `CHALLENGE_200K_MAX_OPENS` dans `index.html`) — sans ça, rien n'empêchait
   de spammer les tentatives en espérant un coup de chance plutôt que de
   vraiment bien trader. Bloqué à la source (`confirmStartChallenge()`,
   avant même la confirmation de démarrage) avec un message explicite ; les
   autres paliers ne sont pas concernés. Le compteur est affiché sur la
   nouvelle page Concours EDB+.
3. *5 trades qualifiés minimum par passage* — un Challenge 200k financé (2
   étapes réussies) ne compte désormais pour les 5 réussites du Concours
   EDB+ que s'il contient aussi au moins 5 positions clôturées "qualifiées"
   sur CE passage précis (PnL ≥ 1 000 $, même définition que pour le
   Concours normal — `HARDCORE_MIN_QUALIFYING_TRADES` /
   `CONTEST_QUALIFY_PNL` dans `index.html`) — sans ça, réussir sur 2 trades
   chanceux (un par étape) suffisait à compter comme une "réussite". Un
   passage qui ne remplit pas cette condition garde quand même ses badges
   Prop Firm normaux (Étape 1/Étape 2/Financé) ; seule la progression vers
   la Prop 100k n'avance pas.

Rien à déployer pour les trois, purement client.

**Badges visibles sur le profil d'un autre trader, règle des 4 jours de
trading retirée du Challenge, et suivi des étapes visible côté admin** —
trois retours utilisateur traités ensemble :

1. *Badges sur le profil public* — cliquer sur le pseudo d'un trader
   (classement, concours, chat...) ouvrait `openTraderProfileModal()`, qui
   affichait déjà le feed de captures mais aucun badge. La donnée était en
   fait déjà là (`badges` fait partie du doc Firestore `traders/{id}`,
   écrit par `persistAccount()`) — il manquait juste l'affichage. Ajout
   d'une grille "Badges obtenus" (nouvelle fonction
   `traderEarnedBadgesGridHtml()`, réutilise le même catalogue `BADGES` que
   "Mes badges" sur son propre profil) juste au-dessus du feed, dans la
   modale. Ne montre que les badges réellement débloqués par cette personne
   (pas de cadenas ni de badges verrouillés — ça n'a de sens que sur son
   propre profil).
2. *Règle des 4 jours de trading minimum retirée* — un trader qui avait
   rempli l'objectif de profit d'une étape (+10% puis +5%) mais pas encore
   tradé sur 4 jours distincts ne validait pas l'étape, ce qui a fait
   remonter un "ça ne valide pas alors que j'ai réussi mon challenge".
   `CHALLENGE_RULES.minTradingDays` est retiré, ainsi que la condition
   correspondante dans `updateChallengeStatus()` — seul l'objectif de
   profit (et, en continu, la perte journalière / le drawdown) conditionne
   maintenant le passage d'étape. Retiré aussi de l'affichage (bandeau
   Challenge, grille de comparaison des paliers, règlement de la page
   Concours EDB+). Le suivi `tradedDates` reste en place dans les données
   (inoffensif, plus utilisé pour bloquer quoi que ce soit) au cas où ça
   redevienne utile un jour.
3. *Transitions d'étape visibles côté admin* — elles étaient déjà
   enregistrées (`step1PassedAt`/`step2PassedAt`/`fundedAt`/`failedAt` sur
   `state.challenge`, persistés à chaque fois, plus un badge + toast pour
   le trader lui-même à chaque étape) mais un admin n'avait aucun endroit
   pour les consulter proprement — juste une liste brute d'ids de badges
   dans la fiche détail. Ajout d'une nouvelle section "Challenge Prop Firm"
   (`adminChallengeHtml()`) dans la fiche détail admin d'un trader :
   palier, statut actuel, date de démarrage, date de validation Étape 1,
   date de validation Étape 2, date + valeur du compte financé, raison et
   date d'échec le cas échéant, et (sur le palier 200k) le compteur de
   réussites Concours EDB+. La liste "Badges" de la fiche admin affiche
   maintenant aussi le nom lisible et la date de chaque badge au lieu de
   l'id brut. Rien à déployer, purement client.

**Calendrier PnL dédié au compte Prop Firm, et photo sur la page Concours
EDB+ pour les non-membres** — deux ajouts visuels :

1. *Calendrier PnL — Prop Firm* — la page Profil n'avait qu'un seul
   calendrier PnL, qui reflète toujours le compte actuellement actif
   (`state.history`) — donc en pratique presque toujours le compte normal,
   jamais le Prop Firm en même temps. Ajout d'une deuxième carte "🏆
   Calendrier PnL — Prop Firm" juste en dessous, qui lit `propBookData()`
   directement (indépendant de quel compte est affiché à l'écran) — mêmes
   fonctionnalités que le calendrier normal (navigation mois par mois, clic
   sur un jour pour voir le détail des trades + carte PnL). Réservé aux
   membres EDB+ (comme le Challenge lui-même) — la carte entière se cache
   pour les autres ; si un membre EDB+ n'a encore jamais démarré de
   challenge, elle affiche un message plutôt qu'une grille vide.
2. *Photo sur la page Concours EDB+ (vue non-membre)* — la page d'accroche
   vue par les EDB normaux (pas encore EDB+) sur l'onglet "💎 Concours
   EDB+" est maintenant illustrée d'une photo de setup de trading
   multi-écrans, tout en haut de la carte, avant le titre. Nouveau fichier
   image **`concours-hero.jpg`** (~93 Ko) à uploader sur GitHub à côté de
   `index.html` (même dossier que `favicon-32.png`/`og-image.png`) — sans
   ce fichier l'image ne s'affichera pas (lien cassé), le reste de la page
   fonctionne quand même normalement. Rien à déployer côté Firebase pour
   les deux, purement client + ce fichier image à uploader.

**Photos illustratives sur la page Connaissances** — chacune des 8 fiches
de la page "📚 Connaissances" (Mix Général, Price Action, Order Flow,
Fondamental & News, Offre & Demande, Exécution & Risque, Options
(Hardcore), Produits & Brokers) affiche maintenant une photo en haut de sa
carte, dans l'ordre envoyé (photo 1 → Mix Général, photo 2 → Price Action,
etc.). Cliquer n'importe où sur la carte (photo comprise) ouvre la fiche,
exactement comme avant — rien de nouveau à cliquer, juste plus stylé. Même
principe visuel que les cartes de la page Ressources.
Contrairement à `concours-hero.jpg`, ces 8 photos sont directement
encodées en base64 dans `index.html` (`KNOWLEDGE_SHOTS`, même technique déjà
utilisée pour les aperçus de la page Ressources) — **rien à uploader en
plus**, un seul fichier `index.html` à jour suffit. Compressées à ~6-27 Ko
chacune (~125 Ko au total) avant intégration pour ne pas alourdir le
fichier inutilement. Rien à déployer côté Firebase, purement client.

**Photo aussi à l'ouverture d'une fiche (pas juste sur la carte de la
liste)** — retour utilisateur : la carte de la liste Connaissances avait
bien sa photo, mais une fois une fiche ouverte, seules 4 des 8 (Price
Action, Order Flow, Exécution & Risque, Options) ont un petit schéma SVG
dessiné à la main (`learnDiagram()`) — les 4 autres (Mix Général,
Fondamental & News, Offre & Demande, Produits & Brokers) n'avaient
strictement aucun visuel une fois la fiche ouverte, juste le texte : ça
faisait un contraste très net entre la belle carte et l'article qui suit.
`renderLearnDoc()` affiche maintenant la même photo (`KNOWLEDGE_SHOTS`,
déjà embarquée dans `index.html`) en haut de la fiche, sous le bouton
retour et au-dessus du titre — pour les 8 fiches, qu'elles aient ou non un
schéma `learnDiagram()` en plus un peu plus bas. Rien à déployer, purement
client.

**Fusion des pages Quiz et Connaissances en un seul onglet** — les deux
pages faisaient doublon (les 8 mêmes sujets, une carte "cours" d'un côté,
une carte "quiz" de l'autre) donc, à la demande de l'utilisateur, elles
sont maintenant fusionnées en un seul onglet de navigation **"📚
Connaissances"** :

1. *Navigation* — l'ancien bouton `data-view="learn"` (et toute la section
   `#view-learn` associée) a été supprimé. Il ne reste plus qu'un seul
   bouton, `data-view="quiz"`, renommé "📚 Connaissances".
2. *Grille fusionnée* — `renderQuizDeckList()` a été réécrite : elle
   affiche maintenant une grille de 8 cartes (une par sujet), chacune avec
   sa photo (`KNOWLEDGE_SHOTS`), son titre, le nombre de sections/questions,
   une courte description, et **deux boutons d'action** : "📖 Réviser"
   (ouvre la fiche de cours, `renderLearnDoc()`) et "▶️ Jouer" (lance le
   quiz, `renderQuizIntro()`). Avant, il fallait changer d'onglet pour
   passer du cours au quiz du même sujet — maintenant les deux actions sont
   côte à côte sur la même carte.
3. *Sous-onglets conservés* — à l'intérieur de la page "Connaissances", les
   trois sous-onglets (barre de sélection en haut) restent : "Cours & Quiz"
   (la grille fusionnée, ex-"Jouer"), "Classement quiz", "Superflash" —
   inchangés dans leur fonctionnement.
4. *Fiche de cours* — `renderLearnDoc()` s'affiche maintenant dans le même
   conteneur que la grille et le quiz (`#quiz-play-wrap` / `#quiz-card`) au
   lieu de son ancien conteneur dédié `#learn-wrap`/`#learn-card` (supprimé).
   Son bouton retour ramène à la grille fusionnée, et son bouton "Faire le
   quiz" lance le quiz directement sans changer de page.
5. *Nettoyage code* — `renderLearnDeckList()` a été supprimée (remplacée par
   la nouvelle `renderQuizDeckList()`). Dans `EDB_PLUS_FEATURES` et
   `EDB_PLUS_FEATURE_ICONS`, la clé `"learn"` a été fusionnée dans la clé
   `"quiz"` (libellé "Connaissances & Quiz") — un seul badge EDB+ au lieu de
   deux. Le texte d'accroche EDB+ sur l'écran de connexion a aussi été mis à
   jour pour refléter la fusion.

Rien à déployer côté Firebase, purement client — un seul `index.html` à
jour suffit, aucun nouveau fichier image (les 8 photos étaient déjà
embarquées depuis le changement précédent).

### Réaction pouce (👍) sur le Chat global et les Trades EDB+ — **nécessite de mettre à jour les règles Firestore `globalChat` et `edbTrades`**

Chaque message du Chat global et chaque carte du flux Trades EDB+ a
maintenant un petit bouton **👍** en bas, avec le nombre de traders qui ont
réagi. Cliquer dessus l'active (pouce doré) ou le désactive (re-clic) — un
seul pouce par trader et par message/trade, pas de dégradé de réactions.
Techniquement, chaque document (`globalChat/{messageId}` ou
`edbTrades/{tradeId}`) porte maintenant un champ `reactions` — une map
`{uid: true, ...}`, une entrée par trader ayant réagi — et le compteur
affiché est simplement le nombre de clés de cette map, jamais un champ à
part à garder synchronisé.

**Ça ne marche pas sans mettre à jour les deux règles existantes** : avant
ce changement, `globalChat` n'autorisait à modifier un message qu'à son
propre auteur, et `edbTrades` n'autorisait aucune écriture à un trader
normal (`allow write` réservé à l'admin) — dans les deux cas, cliquer 👍 sur
le message/trade de quelqu'un d'autre échouerait silencieusement
(`permission-denied` dans la console). Remplace les deux blocs
`match /globalChat/{messageId} { ... }` et `match /edbTrades/{tradeId} { ... }`
dans **Firestore Database → Rules** par les versions ci-dessus (§ "Chat
global" et § "Trades EDB+" plus haut dans ce document, déjà mises à jour) et
**Publish**. Le principe des deux nouvelles règles : un trader peut écrire
dans le document de quelqu'un d'autre **seulement si** (a) le seul champ
touché est `reactions`, et (b) à l'intérieur de `reactions`, la seule clé
touchée est sa propre uid — impossible de modifier le texte, l'image, le
symbole ou tout autre champ, et impossible de toucher au pouce de
quelqu'un d'autre, même en bidouillant les devtools. Tout le reste (édition
de texte par l'auteur pour le chat, publication/clôture/suppression par un
admin pour les trades) fonctionne exactement comme avant.

### Chat global et Trades EDB+ — rendu plus grand, façon Twitter, images mises en avant

Retour utilisateur : les bulles du Chat global et les cartes du flux Trades
EDB+ paraissaient petites et austères, et les captures d'écran jointes
étaient minuscules. Rendu agrandi sur les deux :

- **Chat global** — bulles plus larges (jusqu'à 640px), padding et
  arrondis plus généreux, texte à 15.5px (au lieu de 13px), et les images
  jointes s'affichent maintenant en grand (jusqu'à 440px de haut, pleine
  largeur de la bulle) au lieu d'une petite vignette 220×220. Ce
  changement est scopé à `#global-chat-messages .chat-bubble` : la mini
  conversation privée EDB+ (Profil ↔ admin, dans sa modale) réutilise la
  même classe `.chat-bubble` de base mais garde son gabarit compact — elle
  n'est pas touchée par cet agrandissement.
- **Trades EDB+** — cartes plus spacieuses (padding, arrondis, marges
  augmentés), texte du symbole/commentaire/PnL agrandi, et les captures
  d'écran passent de 340px à 460px de haut (460px pour une image seule,
  grille à colonnes de 200px minimum pour plusieurs captures, contre 140px
  avant) — les images sont maintenant l'élément le plus visible de la
  carte, comme demandé.

Rien à déployer côté Firebase pour le rendu (purement visuel/CSS), mais
n'oublie pas la mise à jour des règles ci-dessus pour que le bouton pouce
fonctionne.

### Calendriers PnL Profil/Prop Firm — correction d'un bug d'indépendance

Bug remonté par l'utilisateur : les deux calendriers PnL de la page Profil
("Calendrier PnL" et "🏆 Calendrier PnL — Prop Firm") pouvaient afficher
**les mêmes chiffres** au lieu d'être indépendants. Cause : le calendrier
"normal" (`pnlCalendarDayTotals()`) lisait directement `state.history` —
qui est en réalité l'historique du compte **actuellement actif** sur
`state.*` (normal OU prop, selon lequel des deux comptes le trader a
sélectionné en dernier), et pas forcément le compte normal. Résultat :
dès que le compte Prop Firm était actif, le calendrier "normal" affichait
en fait les trades du compte Prop Firm — exactement les mêmes chiffres que
le calendrier Prop Firm juste en dessous, qui lui lit correctement via
`bookDataFor("prop")` quel que soit le compte actif. Corrigé en faisant
lire `pnlCalendarDayTotals()` (et la modale de détail d'un jour,
`openPnlCalendarDayModal()`) via `bookDataFor("normal")` au lieu de
`state.history` directement — même principe que le calendrier Prop Firm,
appliqué à l'autre compte. Les deux calendriers sont maintenant vraiment
indépendants, quel que soit le compte actif au moment où la page Profil
est ouverte. Rien à déployer, purement client.

### Graphique interne — lignes Entrée/TP/SL, zoom, et colonnes redimensionnables

Trois ajouts sur le widget "Graphique" (uniquement en mode **Interne** —
voir plus bas pourquoi pas sur TradingView) et sur la disposition générale
du Terminal, tous purement client :

1. *Lignes Entrée / Take Profit / Stop Loss* — dès qu'une position est
   ouverte sur l'actif affiché, le graphique interne trace maintenant une
   ligne horizontale pour son prix d'entrée (gris-bleu), son Take Profit
   (vert, pointillé) et son Stop Loss (rouge, pointillé), chacune étiquetée
   avec le prix. Une position couverte (hedge, long **et** short en même
   temps sur le même actif) affiche les deux jeux de lignes, étiquetés
   "Entrée Long"/"Entrée Short" pour ne pas les confondre. L'échelle de prix
   du graphique s'élargit automatiquement pour que TP/SL restent visibles
   même s'ils sont loin du prix actuel, au lieu d'être coupés hors du cadre.
   **Pourquoi pas sur le widget TradingView** (le bouton "TradingView", vue
   par défaut) : c'est le widget gratuit "Advanced Chart" de TradingView,
   chargé dans un `<iframe>` qui appartient entièrement à leur domaine —
   aucune API ne permet à l'app de dessiner par-dessus depuis l'extérieur.
   Ça ne serait possible qu'avec leur "Charting Library", un produit différent
   nécessitant une validation par TradingView, hors de portée d'un ajout
   ponctuel. Bascule sur "Interne" pour voir ces lignes.
2. *Zoom* — nouveaux boutons **−** / **+** à côté du sélecteur d'unité de
   temps (1m/5m/15m/1h), plus la molette de la souris directement sur le
   graphique. Fait varier le nombre de bougies affichées (15 à 300,
   8 paliers — le palier le plus dézoomé, 300, a été ajouté sur demande
   pour voir encore plus d'historique d'un coup), donc la quantité
   d'historique visible d'un coup — "dézoomer" révèle plus de bougies (plus
   fines), "zoomer" en montre moins (plus larges). Pour que dézoomer ait
   vraiment plus d'historique à montrer, le nombre de bougies demandées à
   l'API suit désormais ce même maximum (Binance `&limit=300`, Crypto.com
   `&count=300` — 300 reste dans la limite acceptée par les deux API sans
   erreur) — même volume de données que le niveau de zoom le plus large,
   juste redistribué. Le niveau de zoom est mémorisé par
   navigateur (`localStorage`), comme le thème ou la disposition des
   widgets.
3. *Colonnes redimensionnables* — une fine poignée verticale (glisser pour
   redimensionner, double-clic pour revenir à la taille par défaut) est
   apparue entre la colonne de gauche (Sessions/Marchés/Calendrier
   économique) et celle du milieu (Graphique/Carnet d'ordres/Ticket/...),
   et entre celle du milieu et celle de droite (Compte/Positions/...) — la
   colonne du milieu s'ajuste automatiquement à l'espace restant. Largeur
   mini/maxi 180–520px par colonne, mémorisée par navigateur, désactivée
   sous 1080px de large (l'app repasse déjà en une seule colonne empilée à
   cette taille d'écran, les poignées n'auraient pas de sens).

Rien à déployer côté Firebase pour les trois — purement visuel/client,
un seul `index.html` à jour suffit.

### Graphique interne — lignes TP/SL glissables, création par glissement, et widgets redimensionnables verticalement

Deux ajouts supplémentaires, toujours purement client :

1. *Lignes TP/SL glissables* — sur le graphique interne (voir section
   précédente), les lignes Take Profit et Stop Loss d'une position ne sont
   plus seulement affichées : on peut cliquer-glisser directement dessus
   pour changer leur prix. Pendant le glissement, la ligne suit le curseur
   en temps réel (aperçu live avec le nouveau prix affiché), et le
   graphique ne se rafraîchit pas tout seul entre-temps pour ne pas couper
   le geste. Au relâchement, le nouveau prix est validé (avec le même
   garde-fou que la modale TP/SL existante : pour un Long, le TP reste
   toujours au-dessus du prix d'entrée et le SL toujours en dessous — et
   inversement pour un Short — sinon le prix est automatiquement ramené
   juste au bon côté de l'entrée), sauvegardé et persisté.
2. *Création d'un TP ou d'un SL par glissement depuis l'entrée* — si une
   position n'a pas encore de Take Profit et/ou de Stop Loss, deux petites
   étiquettes "+ TP" / "+ SL" apparaissent juste au-dessus/en-dessous de la
   ligne d'entrée (du bon côté selon Long/Short, pour ne jamais se marcher
   dessus). Les glisser loin de l'entrée crée le TP ou le SL correspondant,
   au prix relâché (avec le même garde-fou de validation que ci-dessus). Un
   tout petit mouvement (moins de 5px) est ignoré pour éviter de créer un
   TP/SL par accident sur un simple clic.
3. *Widgets redimensionnables verticalement* — chaque widget du Terminal
   (Graphique, Carnet d'ordres, Positions, Watchlist, etc.) a maintenant une
   poignée de redimensionnement en bas (glisser vers le haut pour réduire
   sa hauteur, vers le bas pour l'agrandir ; double-clic pour revenir à la
   hauteur automatique). Un widget réduit devient défilable verticalement
   (scroll interne) si son contenu dépasse la hauteur choisie. Hauteur
   minimale 90px. La hauteur de chaque widget est mémorisée par navigateur,
   comme la disposition et la largeur des colonnes.

Rien à déployer côté Firebase pour ces trois ajouts non plus — purement
visuel/client (aucune nouvelle collection, aucun nouveau champ Firestore
utilisé), un seul `index.html` à jour suffit.

### Suppression du Concours normal (le "🎁 Concours" avec podium)

Retiré complètement, sur demande : l'onglet public **"🎁 Concours"**, sa
page (règlement, podium 🥇🥈🥉, classement des trades qualifiés), et les deux
encarts d'analyse anti-triche qui n'existaient que pour valider son podium
— **Admin → Traders → fiche d'un trader → "Analyse anti-triche (concours)"**
(détection de hedging) et **"Analyse anti-triche — concentration du PnL
(concours)"**. Le **Concours EDB+ (Challenge Hardcore)**, sur son propre
onglet **"💎 Concours EDB+"**, n'est pas concerné et continue de fonctionner
normalement — sa règle des 5 trades qualifiés par passage garde exactement
la même définition (1 000 $ de PnL, gain ou perte) qu'avant, ce seuil étant
partagé en interne (`CONTEST_QUALIFY_PNL` dans `index.html`, désormais
uniquement utilisé par le Challenge Hardcore et par l'encart "Profil de
risque" de l'admin, qui lui aussi reste inchangé et s'affiche toujours pour
tous les traders).

Si tu es venu ici chercher un des réglages documentés plus haut pour le
Concours normal, ils n'existent plus dans `index.html` : `CONTEST_START_AT`,
`CONTEST_PRIZES`, `CONTEST_MIN_QUALIFYING_TRADES`, `HEDGE_GROUPS` et les
fonctions de détection de hedging (`detectHedgePairs` et alentours),
`CONTEST_CONCENTRATION_WARN_PCT`, `CONTEST_CONCENTRATION_TOP_N`. Rien à
déployer côté Firebase : le concours lisait la même collection `traders`
que l'onglet Classement (aucune règle Firestore dédiée), donc sa suppression
est purement client — un seul `index.html` à jour suffit.

### Redimensionnement des widgets — les 4 côtés (haut/bas/gauche/droite)

Le redimensionnement vertical d'un widget (ajouté dans une session
précédente, voir plus haut) n'avait qu'une poignée en bas — on ne pouvait
"rétrécir de bas en haut" (glisser vers le haut pour réduire) que depuis
cette seule poignée, rien depuis le haut, et aucune poignée horizontale.
Chaque widget a maintenant une poignée sur ses **4 côtés** :

1. *Haut/bas (hauteur)* — une poignée en haut ET une en bas. Glisser
   n'importe laquelle des deux **vers l'extérieur du widget** l'agrandit,
   **vers l'intérieur** le rétrécit — la poignée du bas se comporte comme
   avant (bas = agrandir, haut = rétrécir), celle du haut est le miroir
   exact (haut = agrandir, bas = rétrécir). Techniquement, la poignée du
   bas ne change que la hauteur (le haut du widget ne bouge jamais, c'est
   la position naturelle dans le flux de la page) ; la poignée du haut,
   elle, ajuste la hauteur ET un `margin-top` négatif en même temps, pour
   que le bord du BAS reste immobile pendant qu'on tire le bord du haut
   vers le haut ou le bas — sinon la poignée du haut resterait visuellement
   figée pendant qu'on la glisse (elle donnerait l'impression de ne "pas
   fonctionner"). Un double-clic sur l'une ou l'autre réinitialise la
   hauteur ET ce décalage à zéro. Persisté par navigateur
   (`paperTapeWidgetTopOffsets` en plus de `paperTapeWidgetHeights` déjà
   existant).
2. *Gauche/droite (largeur)* — une poignée sur le bord gauche ET une sur le
   bord droit. Les widgets d'une même colonne partagent tous la largeur de
   cette colonne (empilement vertical simple, pas de largeur individuelle
   possible) — donc ces poignées ne réinventent pas un système séparé,
   elles renvoient directement vers le même réglage que les poignées déjà
   existantes ENTRE les colonnes (`initColumnResizers()`, voir plus haut) :
   glisser le bord droit d'un widget de la colonne de gauche revient à
   glisser la poignée entre colonne gauche/colonne du milieu ; glisser le
   bord gauche d'un widget de la colonne du milieu fait pareil ; etc. Comme
   un widget peut changer de colonne (glisser-déposer un widget d'une
   colonne à l'autre existe déjà), la poignée qui n'a rien à ajuster à côté
   d'elle (le bord gauche de la colonne la plus à gauche, le bord droit de
   celle la plus à droite — rien à redimensionner là, c'est le bord externe
   du Terminal) se masque automatiquement, et ça se recalcule tout seul
   dès qu'un widget change de colonne. Double-clic = revient à la largeur
   par défaut de cette colonne, comme avant.

Rien à déployer côté Firebase — purement client, un seul `index.html` à
jour suffit.

### Chart interne : PnL affiché sur les lignes TP/SL/Entrée, et dézoom "sans limite" en glissant un TP/SL

Deux problèmes remontés ensemble sur le chart interne ("Interne", pas le
chart TradingView) :

1. Les lignes Entrée/TP/SL n'affichaient que le prix, jamais le
   gain/perte correspondant — il fallait faire le calcul de tête.
2. En glissant un TP ou un SL à la souris, il était **impossible de
   dépasser la zone actuellement visible du chart** : la conversion
   position-de-la-souris → prix (`chartPriceFromClientY()`) clampait le
   résultat à `[chartScale.min, chartScale.max]` (les bornes du dernier
   rendu), donc une fois la souris arrivée en haut ou en bas du chart, le
   prix restait bloqué à cette borne — impossible de mettre un SL plus bas
   ou un TP plus haut que ce qui rentre déjà à l'écran, même en continuant
   à dézoomer avec la molette (ça aide, mais ça ne résout pas le problème
   pour un niveau vraiment éloigné).

**1. PnL sur les labels** — chaque ligne affiche maintenant `prix · PnL`
(ex. `TP $91 523,91 · +$132,39`, `SL $94 295,16 · -$204,76`) :
- **Entrée** : le PnL *latent* réel de la position (`posUnrealized(p)`,
  exactement la même formule déjà utilisée dans la carte Positions et le
  "PNL OUVERT" en haut de l'écran — pas un second calcul qui pourrait
  diverger).
- **TP/SL** : le PnL *projeté* si ce niveau était touché maintenant
  (nouvelle fonction `pnlAtPrice(p, price)`, même formule que
  `posUnrealized()` mais évaluée à un prix hypothétique au lieu du
  bid/ask live). Se met à jour en direct pendant qu'on glisse une ligne
  (`chartLineDragPatchDom()`), pas seulement une fois relâchée.

**2. Dézoom "sans limite" en glissant** — `chartPriceFromClientY()` ne
clampe plus le résultat aux bornes visibles : au-delà du haut/bas du
chart, le prix continue de s'extrapoler linéairement (avec juste un
plancher à 0,0001 pour éviter un prix négatif/nul en cas de glissé
extrême). Mais un prix extrapolé au-delà de `chartScale.min/max` ne
"rentre" nulle part sur un chart qui n'a pas été redessiné pour l'inclure
— donc dès que le prix glissé sort de la zone actuellement dessinée,
`initChartLineDrag()` :
1. committe immédiatement cette valeur sur la position réelle
   (`p.takeProfit`/`p.stopLoss` — pas encore sauvegardé sur Firestore, ça
   reste pour le relâchement de souris comme avant) ;
2. force un vrai re-rendu du chart (`updateChart(true)` — nouveau
   paramètre qui contourne la pause normale pendant un glissé) ;
3. ce re-rendu passe par le mécanisme déjà existant
   `extendRangeForPositions()`, qui élargit automatiquement l'échelle du
   chart pour inclure tous les niveaux entrée/TP/SL des positions ouvertes
   — donc le chart "rattrape" le curseur au lieu de rester bloqué.

Si on avait commencé le glissé depuis un chip "+ TP"/"+ SL" (création
d'un nouveau niveau, pas encore de ligne existante), la même bascule
promeut ce glissé en mode "déplacement" dès qu'il sort de la zone
visible — la ligne obtient alors un vrai id DOM et les glissés suivants
repassent par le chemin léger habituel (`chartLineDragPatchDom()`) plutôt
que de forcer un re-rendu complet à chaque mouvement.

Résultat concret : on peut maintenant glisser un TP ou un SL n'importe où,
même bien au-delà de ce qui est visible au départ, sans avoir à d'abord
dézoomer manuellement à la molette pour "libérer de la place" — le chart
s'ajuste tout seul pendant le geste.

Rien à déployer côté Firebase — purement client, un seul `index.html` à
jour suffit.

### Même chose sur le widget Positions (carte de la position) et la fenêtre TP/SL

Le chart interne montrait déjà le gain/perte projeté sur ses lignes
TP/SL (section précédente), mais le widget **Positions** — la carte de
chaque position ouverte, sur le terminal — ne montrait que le prix du TP
et du SL, jamais ce que ça représente en gain ou en perte. Corrigé :

1. **Carte Positions** (`renderPositions()`) : les lignes "Take Profit" et
   "Stop Loss" affichent maintenant le prix suivi du gain/perte projeté
   entre parenthèses — ex. `$91 000,00 (+$100,00)` / `$89 000,00
   (-$100,00)` — avec la même formule (`pnlAtPrice()`) que le chart, donc
   toujours cohérent avec ce qui s'affiche ailleurs. Rien à afficher (juste
   le tiret "—") tant que le TP/SL correspondant n'est pas défini.
2. **Fenêtre "🎯 TP/SL"** (`openTPSLModal()`) : sous chaque champ de prix
   (Take Profit et Stop Loss), une petite ligne "Si touché : +$xxx" (verte)
   ou "Si touché : -$xxx" (rouge) se met à jour **en direct à chaque
   frappe** — donc pas besoin de cliquer sur Enregistrer pour voir ce que
   vaudrait un niveau avant de le valider. Le champ vide ou une valeur
   invalide (négative, non numérique) efface simplement cette ligne au lieu
   d'afficher un résultat erroné.

Rien à déployer côté Firebase — purement client, un seul `index.html` à
jour suffit.
### Page Challenge — historique détaillé du compte Prop Firm, et fenêtre de détection du breach de perte journalière/drawdown réduite

Deux demandes liées à la page **Challenge** dédiée (pas le widget "Historique récent" du terminal, qui ne montre que le compte actuellement actif) :

**1. Historique du challenge en cours** — `renderChallengeProfileCard()`, dans la branche "un challenge existe déjà", affiche maintenant en plus du statut et du bouton "Gérer" :
- une **frise chronologique** (`challengeTimelineHtml(c)`) des changements de phase du challenge lui-même : démarrage, chaque étape validée, financement (simulation), ou échec avec la raison (perte journalière / drawdown) — chaque ligne avec une heure relative (`fmtWhen()`, déjà utilisé ailleurs dans l'app). Rien de nouveau à stocker : tout vient de champs que `startChallenge()`/`updateChallengeStatus()` sauvegardaient déjà (`startedAt`, `step1PassedAt`, `step2PassedAt`, `fundedAt`, `failedAt`/`failReason`).
- un **historique de trades détaillé, en lecture seule** (`challengeTradeHistoryHtml()`) : même présentation exacte que le widget "Historique récent" du terminal (symbole, sens, raison de clôture, PnL, frais, tag "clôture partielle", sous-ligne unités/levier/mode/entrée/sortie/heure — `histSubLine()`/`reasonLabel()` réutilisés tels quels), mais lu depuis `propBookData().history` au lieu de `state.history` — donc toujours celui du compte Prop Firm, qu'il soit actuellement le compte affiché à l'écran ou non. Volontairement **sans les boutons 🪪/✍️** (carte PnL / note) : ces actions ciblent le compte *actif*, qui peut être le compte normal pendant qu'on regarde cette page — les proposer ici aurait risqué de modifier le mauvais compte.
- `propBookData().history` repart de zéro à chaque nouveau challenge (`startChallenge()` fournit toujours un tableau `history` neuf) : cet historique est donc bien celui du run en cours, jamais mélangé avec une tentative précédente.

Rien à déployer côté Firebase — purement client, un seul `index.html` à jour suffit.

**2. Un breach de perte journalière peut passer inaperçu entre deux relevés de prix — explication et ce qui a été fait**

Signalé : un breach de la perte journalière max (5%) qui n'a pas fait échouer le challenge malgré tout — le compte est resté actif.

En creusant le code (`updateChallengeStatus()`, appelée une fois par actif à chaque relevé de prix ; côté serveur, `functions/index.js` fait le même calcul mais **seulement** si l'onglet du trader n'a montré aucun signe de vie depuis 60s — donc pour un onglet ouvert et actif, la responsabilité repose entièrement sur le client), voici l'explication la plus plausible : l'app ne vérifie l'équité qu'à chaque **relevé de prix** (toutes les 5s pendant que l'onglet est visible, 30s en arrière-plan) — jamais en continu. Avec le levier max du Challenge à x20, un mouvement de prix d'à peine ~0,25% suffit à faire bouger l'équité de 5%. Un mouvement rapide qui touche puis repasse au-dessus du seuil **entre deux relevés** ne sera donc jamais vu par aucun des deux relevés — ni sur ce prix précis, l'app n'a par construction aucun moyen de le détecter après coup (elle ne conserve pas de flux de prix tick-par-tick, seulement des relevés discrets).

Ce n'est pas un bug de logique (les seuils/calculs eux-mêmes sont corrects — vérifié en détail) mais une limite d'architecture : une vraie prop firm surveille en continu côté serveur (flux de prix tick-par-tick), alors que cette app, en REST polling côté client, ne peut échantillonner qu'à intervalles. Reproduire une surveillance vraiment continue demanderait une infrastructure serveur bien plus lourde (une Cloud Function connectée en websocket en permanence aux flux Binance/Crypto.com) — hors de portée d'un ajustement ponctuel.

Amélioration apportée, à défaut d'une solution complète : la fenêtre de risque est **réduite** (pas éliminée) en accélérant le rythme des relevés de prix spécifiquement pendant qu'un challenge peut encore échouer (`phase` = `step1`/`step2`/`funded` — pas `failed`, pas "aucun challenge") :
- onglet visible : 5s → **2s** (`REFETCH_MS_VISIBLE_CHALLENGE`)
- onglet en arrière-plan : 30s → **8s** (`REFETCH_MS_CHALLENGE`)

`schedulePriceRefresh()` relit `state.challenge` à chaque cycle (comme elle relit déjà la visibilité de l'onglet), donc la cadence s'ajuste automatiquement dès qu'un challenge démarre/échoue, sans rien à configurer. Dès qu'aucun trader n'a de challenge actif, la cadence normale (5s/30s) s'applique, donc pas de surcharge des API publiques pour les traders qui n'utilisent pas le Prop Firm.

**Important — honnêteté sur ce que ça corrige et ce que ça ne corrige pas** : cette réduction de fenêtre diminue nettement la probabilité qu'un mouvement de prix extrême passe entre deux relevés, mais ne l'élimine pas complètement — un mouvement assez rapide pourrait encore, en théorie, se produire et se résorber en moins de 2 secondes. Aussi, je n'ai aucun moyen d'accéder aux données Firestore réelles des traders depuis cet environnement (pas d'identifiants Firebase Admin) : si un compte a déjà breach sans être marqué "échoué", cette correction s'applique à partir de maintenant pour tous les futurs challenges, mais ne corrige pas rétroactivement un compte déjà dans cet état — ça, il faudrait le faire manuellement (ou via un script d'administration Firebase, à écrire séparément si besoin) directement sur le document Firestore du trader concerné.

Rien à déployer côté Firebase — purement client, un seul `index.html` à jour suffit (les constantes de cadence et `schedulePriceRefresh()` sont dans `index.html`, pas dans `functions/index.js`).

### Page Challenge — historique des comptes essayés (tentatives précédentes, gardé après un restart/abandon)

Suite directe de la section précédente : la frise + l'historique de trades détaillé ne couvraient que le challenge **en cours**. Or redémarrer un challenge (bouton "Recommencer un challenge") ou l'abandonner ("Abandonner le prop firm") efface entièrement l'ancien `state.challenge` et le contenu du compte prop firm (`state.parked`) — donc jusqu'ici, toute trace de la tentative précédente disparaissait sans laisser rien derrière elle.

Ajout d'un **résumé léger, conservé, de chaque tentative passée** — pas le détail trade-par-trade (ça grossirait indéfiniment au fil des restarts), juste : taille du challenge, comment ça s'est terminé (échec + raison / financé / abandonné), dates clés, et l'équité au moment de la clôture.

1. **Nouveau champ `state.challengeHistory`** (tableau, plus récent en premier, plafonné à 20 entrées) — hydraté/persisté comme le reste (`hydrateStateFromDoc()`/`persistAccount()`).
2. **`archiveChallenge()`** — nouvelle fonction appelée juste avant que `restartChallengeFlow()` et le bouton "Abandonner le prop firm" ne suppriment le challenge actuel : elle capture l'équité réelle du compte prop firm à cet instant précis (avant toute bascule de compte) et pousse un résumé dans `state.challengeHistory`. L'issue enregistrée est déduite de la phase au moment de l'archivage : `"failed"` (avec la raison), `"funded"`, ou `"abandoned"` si aucune des deux (challenge encore en step1/step2 abandonné volontairement).
3. **`challengeAttemptsHistoryHtml()`** — nouvelle section "Historique des comptes essayés" affichée sur la page Challenge, **dans les deux cas** : sur la grille de sélection de palier (aucun challenge en cours) et sous le challenge actuel s'il y en a un — donc elle survit à un restart, contrairement à l'historique de trades qui repart de zéro à chaque nouveau challenge.
4. Petite correction au passage : le bouton "Abandonner" fermait la modale sans jamais rafraîchir la page Challenge en dessous (contrairement à "Recommencer", qui repasse par `switchView("challenge")` et se rafraîchit tout seul) — le trader devait changer d'onglet et revenir pour voir la grille de sélection réapparaître. Corrigé : `renderChallengeProfileCard()` est maintenant appelé juste après la fermeture de la modale d'abandon.

Rien à déployer côté Firebase — purement client, un seul `index.html` à jour suffit (juste un nouveau champ sur le document `traders/{uid}` existant, écrit/lu comme les autres).

**Sur le breach signalé** — pour rappel (section précédente) : cette page affiche fidèlement ce qui a réellement été enregistré côté client. Si le challenge concerné n'a jamais été marqué "échoué" dans les données (parce que le breach n'a pas été capté entre deux relevés de prix, comme expliqué plus haut), ni la frise ni cet historique des tentatives ne peuvent l'inventer après coup — je n'ai pas accès à vos données Firestore réelles depuis cet environnement pour corriger ça manuellement sur le compte concerné.

### Correction — un compte Prop Firm en échec ("breach") pouvait continuer à trader normalement

Signalé : un challenge marqué "Échec" (perte journalière ou drawdown dépassé) restait pourtant pleinement tradable — nouvelles positions, ordres limites, tout fonctionnait comme si de rien n'était, sur la même équité.

En vérifiant le code : c'était bien un vrai bug, pas juste un problème d'affichage. `updateChallengeStatus()` marquait correctement `state.challenge.phase = "failed"`, mais **rien nulle part ne vérifiait cette phase avant d'autoriser l'ouverture d'une position** — ni le ticket d'ordre (marché ou limite), ni le mécanisme de copie d'ordres entre comptes (`mirrorOrderToOtherBook()`), ni les ordres limites déjà en attente qui pouvaient se déclencher plus tard.

Corrigé à quatre endroits, tous gardés par la même condition (`currentBookName()==="prop" && state.challenge && state.challenge.phase==="failed"`) :

1. **`updateOrderReadout()`** (le ticket d'ordre lui-même) : dès que le compte affiché est le Prop Firm et que son challenge est en échec, tous les champs de calcul repassent à "—", le bouton d'envoi se désactive, et un message explicite apparaît : *"Challenge échoué — ce compte est gelé, aucune nouvelle position ne peut être ouverte."*
2. **`submitOrder()`** : même garde-fou côté logique (pas juste l'UI) — protège aussi bien l'ordre au marché que l'ordre limite (`submitLimitOrder()`), au cas où le bouton serait cliqué dans un état incohérent.
3. **`mirrorOrderToOtherBook()`** : si la copie automatique d'ordres entre comptes (case à cocher dans "Gérer ce challenge") est active, un ordre passé sur le compte normal ne se recopie plus vers un compte Prop Firm en échec.
4. **`cancelAllPendingOnFailedProp()`** (nouvelle fonction) — appelée automatiquement à l'INSTANT où `updateChallengeStatus()` détecte l'échec (donc pour tout futur breach, plus jamais rétroactivement sur un compte déjà cassé comme discuté plus haut) : tous les ordres limites encore en attente sur le compte Prop Firm sont annulés et leur marge réservée remboursée, pour ne pas laisser traîner des ordres qui ne pourront de toute façon jamais s'exécuter.

**Ce qui n'a volontairement pas changé** : les positions déjà **ouvertes** au moment de l'échec ne sont pas fermées de force — elles continuent d'être suivies au marché normalement (TP/SL/liquidation toujours actifs), et restent fermables manuellement à tout moment. Seule l'ouverture d'une **nouvelle** position est bloquée. Une vraie prop firm clôturerait généralement tout instantanément à la casse du compte — dites-moi si vous préférez ce comportement plus strict, ce serait un changement séparé.

Testé avec 18 vérifications automatisées (ticket gelé en mode marché et limite, refus au niveau logique, refus de la copie d'ordres, annulation + remboursement des ordres en attente au moment de l'échec, positions ouvertes non affectées, et vérification qu'un challenge encore actif ou l'absence de challenge ne sont eux jamais gelés par erreur).

Rien à déployer côté Firebase — purement client, un seul `index.html` à jour suffit.

### Reset admin : efface aussi l'historique des tentatives de challenge — et nouveau suivi Connaissances/Quiz par trader

Deux changements demandés ensemble.

**1. Le "Reset" admin efface maintenant aussi `challengeHistory`** (la liste des tentatives de challenge passées, ajoutée dans une section précédente) — `adminResetTrader()` inclut désormais `challengeHistory: []` dans son `.update()`. Avant, ce champ n'existait pas encore quand ce bouton avait été écrit, donc `.update()` (qui ne touche que les clés listées) le laissait intact ; un reset "complet" qui gardait quand même la trace des anciennes tentatives n'aurait pas été cohérent avec le message de confirmation ("tout repart à zéro"). Le texte de cette confirmation a été précisé en conséquence.

À l'inverse, et volontairement : le temps passé et les fiches ouvertes en Connaissances/Quiz (point 2 ci-dessous) ne sont **pas** effacés par ce reset — exactement comme `totalTimeSpent` (temps passé total dans l'app) ne l'était déjà pas. Le reset remet à zéro le **compte de trading** (cash, positions, scores, challenge) ; ce que quelqu'un a lu ou étudié reste un historique d'engagement séparé, pas une donnée de trading à réinitialiser.

**2. Nouveau suivi par trader : fiches Connaissances ouvertes + temps passé sur cet onglet**

Jusqu'ici, l'admin ne pouvait voir que le temps passé **total** dans l'app (`totalTimeSpent`, déjà affiché) — rien de spécifique à la section Connaissances/Quiz, et aucune trace de quelles fiches un trader avait effectivement ouvertes.

- **`state.connaissancesOpened`** (nouveau champ, `{[idFiche]: date de première ouverture}`) — enregistré par `recordConnaissanceOpened()`, appelée dès l'ouverture d'une fiche (`renderLearnDoc()`). N'écrase jamais une date déjà enregistrée : rouvrir la même fiche plus tard ne change rien.
- **`state.timeSpentConnaissances`** (nouveau champ, secondes) — même mécanisme que `totalTimeSpent` (`initSessionTimeTracking()`, +30s toutes les 30s pendant que l'onglet est visible), mais incrémenté seulement quand l'onglet actuellement affiché est bien `#view-quiz` (Connaissances & Quiz) — un sous-ensemble du temps total, pas un second compteur indépendant.
- **Nouvelle section admin "Connaissances & Quiz"** (`adminConnaissancesHtml()`, branchée dans le détail par-trader juste après la section Challenge Prop Firm) : temps passé sur cet onglet, nombre de fiches ouvertes sur le total disponible (ex. "3 / 8"), et la liste des titres concernés.

Testé avec 15 vérifications automatisées (enregistrement au premier passage sans écrasement, déclenchement réel via l'ouverture d'une fiche, hydrate/persist des deux nouveaux champs avec valeurs par défaut sûres si absents d'un vieux document, rendu de la section admin avec et sans données, et confirmation que le payload de reset contient bien `challengeHistory: []` sans toucher aux deux nouveaux champs Connaissances).

Rien à déployer côté Firebase — purement client, un seul `index.html` à jour suffit (deux nouveaux champs sur le document `traders/{uid}` existant, lus/écrits comme les autres).

### Retrait du code "devenir admin" (ADMIN321) — seuls les admins peuvent maintenant en nommer d'autres

**⚠️ Cette section nécessite, pour la première fois de ce document, un redéploiement des règles Firestore (`firestore.rules`) — pas seulement un nouvel `index.html`. Voir le point 3 ci-dessous.**

**1. Suppression du bouton "devenir admin" sur la page Profil.** La carte "Mode admin" (code `ADMIN321` saisi par n'importe quel trader) a été retirée entièrement — plus de champ, plus de bouton "Activer", plus de verrou anti-brute-force 24h qui l'accompagnait. Toutes les fonctions associées (`unlockAdmin()`, le compteur de tentatives, etc.) ont été supprimées du code.

**2. Nouvelle action dans le panneau Admin : "Passer admin" / "Retirer admin"**, sur chaque ligne du tableau des traders (à côté de "Activer EDB+"). C'est désormais **l'unique moyen** de donner ou retirer le statut admin — avant, il n'existait littéralement aucune autre façon de le faire depuis l'app. Un garde-fou empêche de retirer le statut au **dernier admin restant** (le bouton refuse avec un message explicite plutôt que de laisser le bureau EDB sans aucun accès au panneau Admin) ; à part ce cas, un admin peut promouvoir n'importe quel trader et peut aussi retirer son propre statut (avec un avertissement dans la confirmation, puisqu'il perd alors l'accès à l'onglet Admin immédiatement).

**3. Le vrai problème de sécurité, corrigé côté règles Firestore.** En regardant le code de plus près, j'ai trouvé que retirer seulement le bouton n'aurait pas suffi : la règle Firestore existante sur `traders/{traderId}` autorisait déjà n'importe quel trader connecté à écrire n'importe quel champ sur **son propre** document — y compris `isAdmin`. Autrement dit, même sans bouton dans l'interface, une personne un peu technique aurait pu ouvrir la console du navigateur et s'auto-attribuer `isAdmin: true` directement via le SDK Firebase, sans jamais passer par le code `ADMIN321`.

`firestore.rules` a donc été resserré : un trader peut toujours écrire son propre document (c'est nécessaire pour sauvegarder ses trades, son solde, etc.), **mais seulement si son champ `isAdmin` reste inchangé** par cette écriture. Seul quelqu'un déjà admin (vérifié côté serveur) peut faire varier `isAdmin` — sur n'importe quel document, y compris le sien. C'est ce qui rend "seuls les admins peuvent ajouter voire supprimer des admins" vrai au niveau des règles, pas seulement au niveau de l'interface.

**⚠️ Action à faire une seule fois dans la console Firebase : redéployer `firestore.rules`** (le fichier mis à jour est fourni). Les admins actuels ne sont pas affectés — leur `isAdmin: true` est déjà écrit sur leur document et reste tel quel après le déploiement des nouvelles règles ; seule la façon d'en nommer de nouveaux change.

**Note de bootstrap** : comme il n'existe plus aucun code d'auto-promotion, si un jour la liste des admins devait repartir de zéro (ne devrait jamais arriver puisque les admins actuels sont conservés), il faudrait alors éditer manuellement `isAdmin: true` sur un document dans la console Firebase — exactement comme c'était déjà le cas en pratique avant (le code `ADMIN321` étant visible en clair dans le fichier JS public, ce n'était de toute façon jamais une vraie protection, juste un aide-mémoire).

Testé avec 33 vérifications automatisées (carte et champs "devenir admin" bien absents du DOM, toutes les fonctions/constantes liées au code ADMIN321 bien supprimées, bouton "Passer admin"/"Retirer admin" affiché correctement selon le statut de chaque trader, blocage du retrait du dernier admin restant avec le bon message, promotion d'un trader, auto-rétrogradation autorisée une fois qu'un autre admin existe, et re-blocage dès qu'il ne reste plus qu'un seul admin).

**À déployer cette fois : `firestore.rules` (via la console Firebase ou `firebase deploy --only firestore:rules`) ET `index.html` mis à jour.**

### Code demandé sur "Passer admin" / "Retirer admin" (ADMIN321)

Ajustement demandé juste après la section précédente : le bouton "Passer admin"/"Retirer admin" dans le panneau Admin demande maintenant, en plus de la confirmation habituelle, de retaper le code **ADMIN321** avant que l'action ne parte réellement en base — un code invalide, vide, ou la fenêtre annulée bloquent l'action sans rien écrire.

Ce code est le même qu'avant (l'ancien code d'auto-promotion ADMIN321), mais son rôle a changé : il ne sert plus du tout à devenir admin soi-même (impossible désormais, voir section précédente), seulement à confirmer explicitement, une dernière fois, qu'on veut bien nommer ou retirer un admin — un cran de sécurité supplémentaire contre un clic malencontreux sur ce bouton spécifiquement, pas une vraie barrière : comme l'ancien code, il est écrit en clair dans ce fichier JS public. La vraie protection reste la règle Firestore posée dans la section précédente (seul un admin peut faire varier `isAdmin`, y compris pour lui-même).

Testé avec 10 vérifications automatisées (code correct avec espaces superflus accepté, code incorrect bloque bien l'écriture avec le message "Code invalide", fenêtre annulée (Échap/Annuler) bloque aussi, et la même protection s'applique aussi bien pour nommer un admin que pour en retirer un).

Rien de plus à déployer côté Firebase pour ce point précis — uniquement `index.html` (le redéploiement de `firestore.rules` de la section précédente reste, lui, nécessaire si ce n'est pas déjà fait).

### Même code (ADMIN321) sur "Supprimer" un compte

Même principe étendu à l'action "Supprimer" du panneau Admin (suppression définitive d'un profil trader) : après la confirmation habituelle, le code ADMIN321 est maintenant redemandé avant que la suppression ne parte réellement — code faux, vide, ou fenêtre annulée bloquent la suppression sans rien effacer.

Testé avec 4 vérifications automatisées (code incorrect bloque avec le message "Code invalide", fenêtre annulée bloque aussi, et le code correct — espaces superflus compris — laisse la suppression s'exécuter).

Rien de plus à déployer côté Firebase pour ce point — uniquement `index.html`.

### Tutoriel de bienvenue : le spot ne défilait pas jusqu'au bon widget (surtout étapes 4 et 5)

Signalé : le tutoriel affichait bien sa carte d'explication, mais le cadre orange qui est censé entourer le widget concerné ne pointait pas dessus — visible surtout aux étapes 4 ("Gérer tes positions et tes ordres") et 5 ("Ton compte").

En creusant : `positionTourStep()` utilise `target.scrollIntoView({block:"nearest"})` pour amener le widget à l'écran, puis lit sa position pour dessiner le cadre. Le souci, c'est que l'en-tête du site (`header.topbar`) est en `position:sticky` — il reste collé en haut de l'écran en permanence, et sa hauteur varie même (11 onglets de navigation qui passent sur deux lignes si la fenêtre est un peu étroite). `scrollIntoView` n'a aucune idée que cet en-tête existe : quand un widget doit remonter à l'écran, le navigateur aligne son bord haut sur le tout haut de la page (y=0) — ce qui se trouve être exactement **derrière** l'en-tête sticky.

Pour un widget haut (Marchés, Graphique, Ticket), ça ne mange qu'une fine tranche invisible en haut — pas gênant. Mais "Compte" et "Positions ouvertes" sont des widgets courts (108-188px de haut), plus bas que la hauteur de l'en-tête (106-152px selon la largeur de fenêtre) : l'en-tête les recouvrait donc **entièrement**, et le cadre orange se retrouvait à pointer sur l'en-tête/la nav plutôt que sur le widget — exactement ce qui a été vu sur la capture.

Corrigé : juste après le `scrollIntoView()`, un ajustement supplémentaire (`window.scrollBy`) pousse la page vers le bas de ce qu'il manque encore pour dégager le widget de sous l'en-tête, avant de lire sa position finale pour dessiner le cadre — donc plus jamais caché, quelle que soit la hauteur de l'en-tête à cet instant.

Testé avec 30 vérifications automatisées (les 5 étapes du tutoriel, sur 3 largeurs de fenêtre différentes — y compris une assez étroite pour forcer la nav à passer sur deux lignes comme dans le cas signalé) : le cadre correspond bien à la position du widget, et le widget n'est plus jamais caché sous l'en-tête.

Rien à déployer côté Firebase — purement client, un seul `index.html` à jour suffit.

### Correction — une liquidation faisait perdre toute la marge initiale, pas juste la perte réelle

Signalé avec un exemple précis : une position liquidée à x200 sur ton BTC Long (234.1193 unités, entrée $76 029,61, sortie $75 953,58 — soit seulement 0,1% de mouvement) affichait -$106 800,00 de PnL, alors que le mouvement de prix réel (76,03 points × 234,1193 unités ≈ $17 800) ne justifiait absolument pas une perte pareille, même en ajoutant les frais.

En reprenant le code : `closePosition()` calculait la perte d'une liquidation comme `-initMargin - frais` — c'est-à-dire qu'elle effaçait **toute** la marge initiale bloquée sur la position (ici $89 000,00, soit notionnel/levier), plutôt que la perte réellement subie au prix de liquidation.

Or `liqPriceFor()` calcule justement le prix de liquidation pour que le mouvement de marché, à ce prix précis, ne consomme QUE l'écart entre marge initiale et marge de maintenance (ici $89 000,00 - $71 200,00 = $17 800,00) — pas la marge de maintenance elle-même, qui est censée rester comme coussin de sécurité jusqu'au bout. En prenant systématiquement toute la marge initiale, le code perdait donc en plus, à chaque liquidation, la totalité de la marge de maintenance ($71 200,00 dans cet exemple) — une perte qui n'a jamais eu lieu sur le marché.

Corrigé : la perte de liquidation est maintenant calculée comme un PnL normal (mouvement de prix réel × taille, via `pnlAtPrice()`) au prix de sortie, moins la pénalité de liquidation — exactement comme n'importe quelle clôture, juste avec un prix de sortie garanti et une pénalité un peu plus lourde. Sur l'exemple signalé, la perte correcte tombe à -$35 600,00 (perte de marché $17 800,00 + pénalité $17 800,00) au lieu de -$106 800,00 — la marge de maintenance restante ($71 200,00) est bien rendue au trader, comme il se doit.

Au passage, correction d'un second bug lié : en marge **Cross**, la position liquidée se fermait toujours au prix de liquidation *isolé* stocké sur la position (`p.liqPrice`) — un prix qui n'a aucun sens en Cross, puisque le déclenchement d'une liquidation Cross se fait sur l'équité globale du compte, pas sur le franchissement du prix de liquidation individuel de chaque position. Elle se ferme maintenant au prix de marché réel du moment, comme une clôture normale.

Testé avec 8 vérifications automatisées (reproduction exacte du cas signalé : le prix de liquidation calculé correspond bien au prix de sortie observé ; la nouvelle perte correspond au mouvement de marché réel moins la pénalité, très inférieure à l'ancien calcul bugué ; la marge de maintenance est bien préservée ; le cash est débité du bon montant ; et en Cross, le prix de sortie utilisé est bien le prix de marché courant, pas l'ancien `liqPrice` isolé).

Rien à déployer côté Firebase — purement client, un seul `index.html` à jour suffit. Comme pour le bug de breach prop firm signalé plus tôt dans ce document, je n'ai aucun moyen de corriger rétroactivement une liquidation déjà enregistrée avec l'ancien calcul — ce correctif s'applique à toutes les liquidations futures.

### Widgets : reset qui ne réinitialisait pas tout, et nouveau mode "position libre" (chevauchement, glisser n'importe où, verrouillage sur une colonne)

Demande initiale : le bouton "Réinitialiser la disposition" du panneau widgets (🧩) ne remettait pas vraiment tout à zéro, et les widgets devaient pouvoir être glissés n'importe où — y compris en se chevauchant ou en débordant sur une colonne voisine — tout en gardant la possibilité de les reverrouiller sur une place prédéfinie d'une des 3 colonnes. Une capture d'écran devait illustrer le résultat visé mais n'a jamais pu être envoyée (problème technique du côté du trader) ; ce qui suit est donc mon interprétation de bonne foi de la description textuelle, confirmée sur deux points précis avant de coder (voir plus bas) — à ajuster si ce n'est pas exactement ce qui était imaginé.

**1. Le bug du reset.** Le bouton ne faisait que rappeler `defaultWidgetLayout()` (l'ordre des 3 colonnes + les widgets masqués par défaut). Il ne touchait ni aux hauteurs personnalisées des widgets, ni aux largeurs de colonnes redimensionnées à la souris, ni (maintenant) aux positions libres — tout ça restait donc collé après un "reset", ce qui donnait l'impression que le bouton ne faisait rien. Il remet maintenant vraiment tout à l'état d'origine : colonnes par défaut, largeurs de colonnes par défaut, hauteurs de widgets par défaut, et plus aucun widget en position libre.

**2. Nouveau mode "libre" par widget.** Chaque widget a maintenant, dans son en-tête, un petit bouton à côté du ✕ (masquer) : 📌 quand il est "verrouillé" (comportement d'avant, inchangé — pile verticale dans une des 3 colonnes, pas de chevauchement), 🔓 une fois "libéré". Cliquer dessus bascule d'un mode à l'autre :

- **Verrouillé (📌, par défaut pour tous les widgets)** : rien ne change par rapport à avant — glisser l'en-tête réordonne le widget dans sa colonne, sans chevauchement possible.
- **Libre (🔓)** : le widget sort de la pile de sa colonne et peut être glissé n'importe où sur toute la largeur du terminal (les 3 colonnes réunies), y compris par-dessus un autre widget ou en débordant sur la colonne voisine — confirmé avec le trader avant de coder. Le dernier widget déplacé passe automatiquement au premier plan (aussi confirmé). Les poignées de redimensionnement (haut/bas/gauche/droite) continuent de fonctionner en mode libre, mais redimensionnent alors directement le widget lui-même plutôt que la colonne partagée.
- **Reverrouiller** : recliquer sur 🔓 fait revenir le widget en mode verrouillé, à la fin de la pile de la colonne la plus proche de l'endroit où il flotte actuellement — c'est le "choix de lock sur une place prédéfinie" demandé : on glisse le widget libre près de la colonne voulue, puis on clique 🔓 pour l'y ranger.

Chaque position/taille en mode libre est sauvegardée par widget (comme les hauteurs et largeurs de colonnes existantes) et survit donc à un rechargement de page — jusqu'au prochain "Réinitialiser la disposition", qui efface aussi ça.

Deux points d'architecture ont été confirmés avec le trader avant de coder (via question à choix) : le chevauchement fait passer le widget déplacé en dernier au premier plan (pas l'inverse), et le mode libre n'est pas confiné à la colonne d'origine du widget — il peut vraiment déborder sur une colonne voisine.

Testé avec 24 vérifications automatisées : le reset efface bien hauteurs/décalages/largeurs de colonnes/positions libres (et les widgets reviennent bien dockés dans leurs colonnes par défaut) ; passer un widget en libre le déplace bien dans la nouvelle zone de superposition avec une position réelle ; glisser un widget libre permet un chevauchement total avec un autre widget libre, et celui déplacé en dernier passe bien au-dessus ; reverrouiller un widget libre le redocke bien dans la colonne visée et efface son style de position ; et — vérification de non-régression — le glisser-déposer classique dans une colonne (réordonner des widgets verrouillés) fonctionne toujours exactement comme avant. Complété par une vérification visuelle (captures d'écran) confirmant que le chevauchement s'affiche correctement (ombre portée, le widget déplacé en dernier bien au-dessus) et que le verrouillage range bien le widget à sa place dans la colonne.

Rien à déployer côté Firebase — purement client, un seul `index.html` à jour suffit.

### Connexion : remplacement du mot de passe par un vrai lien de connexion envoyé par email

Remarque de départ : sur la page d'accueil, l'email ne servait pas vraiment à grand-chose — n'importe quelle adresse (même inventée) fonctionnait tant qu'un mot de passe de 6 caractères l'accompagnait, donc rien ne prouvait que le compte appartenait vraiment à cette boîte mail.

Deux façons de corriger ça ont été proposées : un vrai code à 6 chiffres à taper (ce qui a été décrit initialement), ou le mécanisme "lien magique" déjà intégré à Firebase Auth. Le code à 6 chiffres aurait demandé une Cloud Function maison, un compte chez un service d'envoi d'email tiers (SendGrid/Brevo/Mailgun…) et toute la logique d'expiration/anti-brute-force — un vrai chantier. Le lien magique, lui, ne demande ni Cloud Function ni service tiers : c'est Firebase qui envoie l'email lui-même. C'est cette deuxième option qui a été choisie (confirmé avec le trader avant de coder).

**Ce qui change dans l'app.** Le mot de passe a disparu complètement, à l'inscription comme à la connexion — plus aucun champ "Mot de passe" nulle part. La porte d'entrée ne demande plus qu'une adresse email et un bouton "Recevoir mon lien de connexion" : le trader reçoit un email avec un lien, clique dessus, et se retrouve connecté — sur le même navigateur ou n'importe quel autre (s'il l'ouvre ailleurs, l'app lui redemande juste de confirmer son adresse, pour vérifier que c'est bien la sienne — pas un mot de passe, une simple confirmation). Le tout premier lien cliqué pour une adresse donnée crée le compte automatiquement, exactement comme le "Créer un compte" d'avant.

**Les comptes déjà existants ne sont pas perdus.** Firebase range la connexion par mot de passe et la connexion par lien sous le même type de compte ("provider" `password`), identifié par l'adresse email — un trader qui avait déjà un compte créé avec un mot de passe retombera automatiquement sur ce même compte (même uid, mêmes trades, même équité, etc.) la première fois qu'il utilisera le lien avec la même adresse email. Aucune migration de données à faire.

**⚠️ Deux réglages à faire une seule fois dans la console Firebase, en plus de ce qui était déjà configuré :**
1. **Authentication → Sign-in method → Email/Password** : activer le sous-réglage **"Email link (passwordless sign-in)"** (pas besoin de désactiver "Email/Password" classique — les deux peuvent cohabiter, ça ne coûte rien de le laisser, ça n'a juste plus d'interface pour s'en servir depuis l'app).
2. **Authentication → Settings → Authorized domains** : vérifier que le vrai domaine du site (`edb-trading.github.io`, et `localhost` si testé en local) y figure bien. C'est une exigence spécifique aux liens de connexion (contrairement à l'email/mot de passe classique) — Firebase refuse de finaliser un lien dont le domaine de retour n'est pas dans cette liste, par sécurité anti-phishing.

Sans le point 1, le bouton "Recevoir mon lien de connexion" échouera avec le message "La connexion par email n'est pas encore activée côté serveur". Sans le point 2, cliquer sur le lien reçu échouera avec un message dédié ("Ce domaine n'est pas autorisé côté serveur pour ce lien").

**Nettoyage au passage** : la page Profil avait un deuxième formulaire de connexion (email + mot de passe + boutons "Se connecter"/"Créer un compte") complètement mort — sans aucun gestionnaire de clic branché dessus, et de toute façon jamais visible en pratique puisque la porte de connexion plein écran bloque tout l'accès tant qu'on n'est pas connecté. Il a été retiré au passage plutôt que laissé à référencer un système de mot de passe qui n'existe plus.

**Ce qui n'a pas pu être testé de bout en bout ici** : cet environnement n'a pas d'accès réseau vers Firebase, donc impossible de vérifier la réception réelle d'un email ou le clic sur un vrai lien généré par Firebase. Tout le mécanisme (validation d'email, appel à `sendSignInLinkToEmail` avec les bons paramètres, stockage de l'email pour la reprise sur le même navigateur, complétion via `signInWithEmailLink`, repli sur une saisie manuelle de l'email si le lien est ouvert ailleurs, nettoyage de l'URL et du stockage local, tous les messages d'erreur) a été testé avec 31 vérifications automatisées contre une fausse implémentation de Firebase Auth qui simule les mêmes réponses/erreurs. **Un vrai test en conditions réelles une fois déployé reste recommandé** : demande-toi un lien à toi-même, vérifie qu'il arrive (éventuellement dans les spams au début), clique dessus, confirme que ça te connecte bien.

Emails un peu génériques par défaut (expéditeur/texte Firebase standard) — personnalisables si besoin dans Authentication → Templates → "Email address sign-in", toujours dans la console Firebase, pas dans le code.

**À déployer : uniquement `index.html`** — rien de nouveau côté `firestore.rules` ou Cloud Functions pour ce point-ci, seuls les deux réglages de console ci-dessus sont nécessaires côté Firebase.

### Ajout de "Continuer avec Google" à côté du lien email

Demandé juste après la mise en place du lien magique : proposer aussi le raccourci "se connecter avec Google", en plus du lien par email — les deux options cohabitent sur la porte d'entrée (bouton Google en haut, lien email en dessous, séparés par un "— ou —").

Techniquement, c'est encore une fois une fonctionnalité native de Firebase Auth (le fournisseur "Google", `signInWithPopup`) — pas de service tiers, pas de Cloud Function. Une popup Google s'ouvre, le trader choisit son compte Google, et il est connecté. Si le navigateur bloque la popup (ça arrive dans certains navigateurs intégrés d'applications mobiles, ou avec des réglages anti-popup stricts), l'app bascule automatiquement sur une redirection pleine page à la place — le trader revient sur le site normalement connecté, sans rien avoir à refaire.

**⚠️ Réglage à faire une seule fois dans la console Firebase :** Authentication → Sign-in method → activer le fournisseur **"Google"** (ça demande de renseigner un "email d'assistance du projet" affiché aux traders lors du consentement Google — n'importe quelle adresse valable de l'asso convient). Le domaine `edb-trading.github.io` déjà ajouté pour le lien email (section précédente) couvre aussi Google — pas de réglage de domaine supplémentaire.

**Une limite assumée, à connaître** : Firebase traite "Google" et "lien email" comme deux méthodes de connexion distinctes. Si un trader a déjà un compte créé via le lien email, puis essaie "Continuer avec Google" avec la **même** adresse, Firebase refuse de fusionner automatiquement les deux — l'app affiche alors un message clair ("Un compte existe déjà pour cette adresse avec la connexion par lien email — connecte-toi avec cette méthode-là") plutôt que de créer un deuxième compte séparé ou de planter. Ça évite de fragmenter les données d'un même trader en deux comptes, mais ça veut dire qu'un trader dans ce cas précis doit se souvenir de quelle méthode il a utilisée en premier. Une vraie fusion automatique des deux comptes serait possible (`linkWithCredential`) mais demande un peu plus de mécanique (récupérer et conserver temporairement les identifiants Google en attendant que le trader se reconnecte via le lien email) — pas fait ici pour garder ce point simple ; à ajouter plus tard si ça s'avère gênant en pratique. Pour un trader qui n'a jamais eu de compte avant, aucun souci : Google ou lien email, le premier clic crée le compte normalement.

Testé avec 14 vérifications automatisées contre une fausse implémentation de Firebase Auth : connexion popup réussie (bon fournisseur "google.com", compte bien reconnu, porte masquée après coup) ; popup fermée par le trader lui-même sans message d'erreur agaçant ; popup bloquée qui bascule bien sur `signInWithRedirect` ; et le message spécifique (avec l'adresse email) quand un compte existe déjà sous l'autre méthode. Comme pour le lien email, impossible de tester ici une vraie popup Google réelle (pas d'accès réseau dans cet environnement) — à essayer une fois déployé.

**À déployer : uniquement `index.html`** — seul le réglage de console ci-dessus est nécessaire côté Firebase.

### Retour du mot de passe classique, à côté du lien email et de Google

Demandé après coup : certains traders trouvent contraignant de devoir aller chercher un email à chaque connexion, donc le mot de passe classique est réintroduit — en plus des deux méthodes ci-dessus, pas à leur place. Les trois cohabitent sur la porte d'entrée : bouton Google, puis email + mot de passe ("Se connecter" + "Mot de passe oublié ?"), puis, séparé par "— ou, sans mot de passe —", le bouton du lien magique.

**Aucun réglage Firebase supplémentaire** : comme noté plus haut, le sous-réglage "Email/Password" classique n'avait jamais été désactivé quand le lien magique a été mis en place (c'est le même fournisseur `password` pour les deux) — juste laissé sans interface pour s'en servir. Cette étape lui redonne une interface, c'est tout.

**Comment ça cohabite avec les comptes existants.** Comme expliqué dans la section lien magique, Firebase range mot de passe classique et lien magique sous le même "provider" (`password`), par adresse email — donc peu importe la méthode utilisée en premier, une même adresse email retombe toujours sur le même compte (même uid, mêmes trades, même équité). Concrètement :
- Une adresse jamais vue avant + un mot de passe → compte créé automatiquement à la volée (`createUserWithEmailAndPassword`), exactement le même "premier clic crée le compte" que les deux autres méthodes.
- Une adresse déjà utilisée (peu importe si c'était via mot de passe, lien magique, ou même Google) + le bon mot de passe → connexion normale.
- Une adresse déjà utilisée mais sans mot de passe dessus (typiquement un compte créé via lien magique ou Google, qui n'en a jamais eu besoin) → Firebase répond "identifiants invalides" quel que soit le mot de passe tapé (volontaire de leur part : ne pas distinguer "mauvais mot de passe" de "pas de mot de passe du tout" pour ne pas laisser deviner quelles adresses sont enregistrées). L'app affiche un message clair invitant à utiliser "Mot de passe oublié ?".

**"Mot de passe oublié ?" sert aussi à EN DÉFINIR un.** `sendPasswordResetEmail` fonctionne pour n'importe quelle adresse déjà enregistrée, peu importe la méthode d'origine — Firebase ajoute la méthode "mot de passe" au compte existant si elle n'y était pas encore. Donc un trader inscrit à l'origine via lien magique ou Google peut, via ce bouton, se donner un mot de passe pour la première fois — pas seulement réinitialiser un mot de passe oublié.

Testé avec une fausse implémentation de Firebase Auth simulant plusieurs comptes (un tout nouveau, un "compte lien magique" existant sans mot de passe, et un compte avec mot de passe) : création automatique d'un tout nouveau compte + connexion immédiate ; message d'erreur clair sur un compte existant sans mot de passe (au lieu de planter ou d'un message technique) ; email de réinitialisation envoyé avec succès ; connexion réussie après "réinitialisation" simulée ; et mauvais mot de passe sur un vrai compte à mot de passe correctement rejeté. Vérification visuelle de la porte d'entrée incluse (les 3 méthodes bien empilées, lisibles). Comme pour les deux autres méthodes, impossible de tester ici un vrai email de réinitialisation envoyé par Firebase (pas d'accès réseau) — à essayer une fois déployé.

**À déployer : uniquement `index.html`** — aucun réglage de console supplémentaire pour ce point-ci (voir plus haut).

### Retrait du lien magique par email — email + mot de passe (deux boutons distincts) et Google restent

Demandé après coup : la porte d'entrée avait fini par cumuler trois méthodes (Google, email + mot de passe, lien magique) — un peu chargé pour une simple page de connexion. Le lien magique a été retiré ; il ne reste plus que Google et email + mot de passe.

**Ce qui change dans l'app.** Le bouton "Recevoir un lien de connexion" et le séparateur "— ou, sans mot de passe —" qui allait avec ont disparu. Le bouton unique "Se connecter" (qui, en coulisses, créait discrètement le compte au premier essai si l'email n'existait pas encore) a aussi été remplacé par **deux boutons distincts, côte à côte** : "Créer un compte" et "Se connecter" — chacun appelle directement la méthode Firebase correspondante (`createUserWithEmailAndPassword` / `signInWithEmailAndPassword`) plutôt que de deviner laquelle des deux le trader voulait. Si le trader se trompe de bouton, le message d'erreur renvoie vers l'autre ("Aucun compte pour cet email — utilise 'Créer un compte'…" / "Un compte existe déjà… utilise plutôt 'Se connecter'…"). "Mot de passe oublié ?" reste inchangé, juste à côté.

**Aucun réglage Firebase à changer.** Le sous-réglage "Email/Password" (celui qui couvre le mot de passe classique) reste tel quel — c'est celui qui comptait déjà. Le sous-réglage "Email link (passwordless sign-in)", si tu l'avais activé pour le lien magique, peut rester activé sans problème (l'app ne l'utilise simplement plus) ou être désactivé, comme tu préfères — aucun des deux ne change rien pour les traders.

**Les comptes créés via l'ancien lien magique ne sont pas affectés.** Comme expliqué dans les sections précédentes, Firebase range mot de passe classique et lien magique sous le même fournisseur `password` par adresse email. Un trader qui s'était inscrit uniquement via le lien magique n'a donc techniquement jamais eu de mot de passe sur son compte — pour lui, "Se connecter" échouera avec le message "identifiants invalides" jusqu'à ce qu'il passe par "Mot de passe oublié ?" pour s'en définir un (exactement le même chemin que pour un compte créé via Google, rien de nouveau à expliquer aux traders).

Testé avec une fausse implémentation de Firebase Auth : "Créer un compte" avec un email déjà pris renvoie bien vers "Se connecter" plutôt que d'échouer avec un message technique ; "Se connecter" avec un email inconnu renvoie bien vers "Créer un compte" ; le bouton du lien magique et son séparateur ont bien disparu du DOM. Vérification visuelle de la porte d'entrée incluse (Google, email + mot de passe avec les deux boutons côte à côte, "Mot de passe oublié ?" — plus rien en dessous). Comme pour les autres méthodes de connexion, impossible de tester ici un vrai email de réinitialisation envoyé par Firebase (pas d'accès réseau).

**À déployer : uniquement `index.html`** — aucun réglage de console requis pour ce retrait.

### Habillage "Apple marketing" étendu à toutes les pages EDB+ non débloquées, et page "Devenir EDB+" beaucoup plus détaillée

Demandé après le retour très positif sur le relookage de la page Concours EDB+ (voir plus haut) : appliquer le même traitement — hero photo, sections qui apparaissent en fondu au scroll — aux pages que voient les traders NON EDB+ (le paywall affiché à la place du Challenge, des Quiz, de News, Ressources, Trades EDB+), et étoffer la page "Devenir EDB+" du Profil pour qu'elle cite chaque avantage un par un, façon page produit.

**Chaque page verrouillée (`edbPlusPaywallHtml()`) est maintenant une mini page produit** : une section hero (la photo de la fonctionnalité concernée si elle en a une — Quiz, Challenge, Trades EDB+, Ressources ont chacun la leur ; sinon un gros icône centré, pour Actualités et Thèmes qui n'en ont pas), puis une section listant les **6 AUTRES avantages EDB+** (pas juste celui de la page sur laquelle le trader est tombé — l'idée étant qu'un trader qui ne voulait débloquer QUE les quiz voie aussi qu'il débloquerait le challenge, le concours à 400€, etc. en même temps), puis le prix (25€/an) et le bouton "Découvrir EDB+". Les sections apparaissent en fondu au scroll, exactement comme sur la page Concours EDB+.

**La page "Devenir EDB+"** (Profil → EDB+, pour un non-membre) est passée d'une simple grille d'icônes à une vraie page défilante : un hero d'association, puis une section "spotlight" avec photo pour chacun des 5 avantages qui ont une image (Challenge, Concours EDB+/Challenge Hardcore, Quiz, Trades EDB+, Ressources) avec un vrai texte de vente pour chacun — pas juste la description technique d'une ligne utilisée ailleurs — puis une section "Et aussi" pour Actualités et Thèmes (qui n'ont pas de photo), et enfin le prix + le bouton de demande d'abonnement. Le Concours EDB+ (Challenge Hardcore, 400€ ou vraie Prop Firm 100k offerte) est mis en avant juste après le Challenge Prop Firm — c'est l'avantage qui donne le plus envie de payer, donc il arrive tôt.

**Aucune nouvelle image nécessaire** : tout réutilise les photos déjà uploadées pour les paywalls individuels (`quiz-hero.jpg`, `propfirm-hero.jpg`, `tradesedb-hero.png`, `resources-hero.png`) plus `concours-hero.jpg` (déjà utilisée pour le Concours EDB+ verrouillé) pour le hero du haut et le spotlight Concours EDB+ de cette nouvelle page.

**Un bug trouvé et corrigé pendant les tests** : sur la page News, cacher le bandeau titre (pour que la photo du paywall aille bien jusqu'aux bords) ne fonctionnait pas avec `element.hidden = true` — ce bandeau a son propre `style="display:flex"` en ligne, qui l'emporte toujours sur la règle `[hidden]{display:none}` du navigateur. Corrigé en pilotant `element.style.display` directement ("none" / "flex") plutôt que la propriété `.hidden`. La page Challenge n'avait pas ce problème (son titre n'a pas de style en ligne conflictuel).

Testé avec Playwright contre une fausse implémentation de Firebase Auth/Firestore : les sections `.reveal` de la page "Devenir EDB+" passent bien à `.is-visible` en scrollant ; le bandeau News disparaît bien maintenant (vérifié visuellement après la correction) ; le titre "Challenge Prop Firm" disparaît bien pendant le paywall ; aucune erreur JavaScript (seuls les chargements d'images échouent dans cet environnement de test sans les vrais fichiers à côté — normal, rien à voir avec un bug).

**À déployer : uniquement `index.html`** — les images sont déjà sur GitHub depuis les changements précédents, rien de nouveau à uploader.

### Actualités et Thèmes ont maintenant leur photo, elles aussi (hotlink Pexels, comme pour le Concours EDB+)

Demandé après coup ("rajoute des images venant de internet, ça restera dans un domaine privé") : à leur sortie, les deux dernières pages EDB+ sans photo — Actualités marché et Changement de thème — se contentaient d'un gros icône. Elles ont maintenant chacune une vraie photo de fond, exactement selon le même principe que les 3 photos Pexels de la page Concours EDB+ (voir plus haut) : **ce ne sont pas des fichiers à uploader sur GitHub**, ce sont des URLs Pexels référencées directement dans `EDB_PLUS_FEATURES` (`news.img` / `theme.img`) via `background-image:url(...)` — le navigateur du trader va chercher l'image chez Pexels au moment de l'affichage.

- **Actualités marché** : photo d'un écran de cours/graphiques rouge et vert (`https://images.pexels.com/photos/7054384/...`).
- **Changement de thème** : photo d'un nuancier de couleurs (`https://images.pexels.com/photos/10275089/...`).

Conséquence : le paywall Actualités (`edbPlusPaywallHtml("news")`, vu par un trader non EDB+ qui clique sur l'onglet Actualités) bascule automatiquement du hero "gros icône" vers un vrai hero photo plein cadre, comme les 4 autres paywalls qui avaient déjà leur photo — aucun changement de code nécessaire pour ça, le hero choisit automatiquement l'un ou l'autre selon que `img` est renseigné ou non dans `EDB_PLUS_FEATURES`.

**La page "Devenir EDB+" a maintenant ses 7 avantages en photo, plus de section "Et aussi" en texte seul** : Actualités et Thèmes ont rejoint les 5 autres comme sections "spotlight" à part entière (photo + titre + texte de vente), dans le même ordre que le reste de la page — la grille "Et aussi" (icône + libellé seuls) a disparu, elle ne servait plus à rien une fois que ces deux avantages ont eux aussi une photo.

**Petit crédit photo ajouté** : comme pour la page Concours EDB+, une ligne discrète "Photos : Pexels (licence libre)." apparaît en bas de la page "Devenir EDB+", et "Photo : Pexels (licence libre)." apparaît aussi sur un paywall individuel dès qu'il utilise une photo hotlinkée (Actualités et, si un jour un paywall dédié Thèmes existe, celui-là aussi) — pas sur les paywalls dont la photo est un fichier local (Quiz, Challenge, Trades EDB+, Ressources), pour ne pas créditer Pexels sur des photos qui ne viennent pas de Pexels.

Vérifié en rejouant les fonctions de rendu concernées (`edbPlusPaywallHtml`, la branche "pitch" de `renderEdbPlusProfileCard`) hors du navigateur avec les vraies données du fichier : les deux nouvelles URLs Pexels apparaissent bien dans le hero du paywall Actualités et dans les deux nouvelles sections spotlight de la page "Devenir EDB+", la page compte bien 8 sections photo au total (hero + 7 avantages), la ligne de crédit photo est présente sur la page et sur le paywall Actualités mais absente d'un paywall à photo locale, et la section "Et aussi" ne subsiste plus nulle part.

**À déployer : uniquement `index.html`** — comme pour le Concours EDB+, ces deux nouvelles photos ne demandent aucun upload sur GitHub.

### Bug trouvé sur la page Concours EDB+ verrouillée — corrigé (le paywall avait été oublié lors du relookage Apple)

Signalé avec une capture d'écran (chargée depuis `Downloads/index.html` en local, sans les images à côté) : la page Concours EDB+ vue par un trader NON EDB+ affichait une icône d'image cassée suivie du texte "Setup de trading multi-écrans" — un texte alternatif visiblement sans rapport avec Concours EDB+, resté d'un tout autre visuel.

**Cause réelle** : cette page verrouillée (`#concoursedbplus-locked`) était en fait restée en **HTML statique de l'ancienne version**, jamais migrée vers le système Apple-marketing (`edbPlusPaywallHtml()`) utilisé partout ailleurs — elle utilisait encore un simple `<img src="concours-hero.jpg">` codé en dur (avec ce fameux mauvais texte alternatif) plutôt que le hero photo en `background-image` des autres paywalls. En clair : lors du relookage "faire la même chose pour toutes les pages non EDB+" (voir plus haut), cette page précise avait été oubliée — elle n'avait jamais reçu le traitement.

**Correction** : `#concoursedbplus-locked` est maintenant un conteneur vide rempli par JS via `edbPlusPaywallHtml("concoursedbplus")`, exactement comme Quiz/Challenge/News/Trades EDB+/Ressources — même hero photo, même grille "les 6 autres avantages EDB+", même prix + bouton. Elle réutilise la **même photo** que la page une fois débloquée (`#concoursedbplus-unlocked`, déjà une photo Pexels — voir plus haut) pour rester cohérente entre l'état verrouillé et déverrouillé de cette même page ; toujours aucun fichier à uploader sur GitHub pour cette photo. Le rendu n'est reconstruit qu'une seule fois (pas à chaque tick de prix, cette page étant rafraîchie en continu en arrière-plan) pour ne pas relancer l'animation d'apparition en boucle.

Testé avec Playwright (compte de test frais, non EDB+) : la page Concours EDB+ affiche maintenant le hero photo (chargement de l'image Pexels normalement indisponible dans cet environnement de test sans accès réseau, comme pour toutes les autres photos hotlinkées — pas un bug), le badge "🔒 EDB+ requis", le titre, la description, la grille des 6 autres avantages, le prix 25€/an, le bouton "Découvrir EDB+" et la ligne de crédit photo — plus aucune trace de l'ancien `<img>` ni du texte alternatif erroné. Aucune erreur JavaScript.

**À déployer : uniquement `index.html`**.

### Fiche Connaissances "Order Flow" très largement enrichie, avec une vraie image pour chaque nouveau concept

Demandé pour approfondir le cours (au-delà de ce que couvre déjà le quiz) : la fiche "Order Flow" ne couvrait le footprint, le DOM, le CVD, l'absorption et les déséquilibres empilés qu'en une phrase chacun, et ne parlait pas du tout de TPO/Market Profile, du volume profile, de l'open interest, du funding rate ni des cartes de liquidation (liquidation heatmaps).

**La fiche est passée de 4 à 12 sections**, chacune nettement plus détaillée qu'avant :
1. Le carnet d'ordres (DOM) et les ordres cachés — DOM, iceberg order, tick rule (inchangé sur le fond, réorganisé).
2. **Le footprint chart** — modes Volume / Delta / Bid×Ask, notion de seuil de déséquilibre (300%).
3. **Le volume profile** (nouveau) — POC, Value Area (VAH/VAL), HVN/LVN.
4. **Le TPO / Market Profile** (nouveau) — logique par périodes de temps (lettres), différence avec le volume profile, "trend day" vs séance en range.
5. Cumulative Volume Delta (CVD) — approfondi, divergence prix/CVD.
6. Absorption et épuisement — approfondi, définitions plus précises.
7. Déséquilibres empilés (stacked imbalance) — approfondi, avec un exemple de seuil concret.
8. **Open Interest** (nouveau) — les 4 combinaisons OI/prix classiques.
9. **Funding rate** (nouveau) — mécanique des perpétuels, funding positif/négatif, risque de squeeze.
10. **Cartes de liquidation / liquidation heatmaps** (nouveau) — pourquoi le prix est "attiré" par ces zones, à prendre comme une estimation.
11. Pièges et manipulation — inchangé (sweep, spoofing, print).
12. Niveaux et horizon de temps — inchangé.

**9 vraies images**, une par concept ci-dessus marqué nouveau/approfondi (footprint, volume profile, TPO, CVD, absorption/épuisement, déséquilibres empilés, open interest, funding rate, cartes de liquidation) — demandé explicitement à la place de schémas dessinés. Chacune est un vrai graphique généré par un projet **open source** qui produit précisément ce type de visualisation (pas une photo générique), **hotlinkée** depuis GitHub — même principe que les photos Pexels des pages EDB+ : aucun fichier à uploader, le navigateur du trader va chercher l'image chez GitHub au moment de l'affichage.

**Licence vérifiée une par une avant intégration** — chaque repo source a été ouvert individuellement pour confirmer qu'il correspond bien au concept ET qu'il porte une licence permissive claire (MIT ou Apache-2.0), jamais juste supposée :

| Concept | Source (GitHub) | Licence |
|---|---|---|
| Footprint chart | `murtazayusuf/OrderflowChart` | Apache-2.0 |
| Volume profile | `srlcarlg/srl-python-indicators` | Apache-2.0 |
| TPO / Market Profile | `beinghorizontal/tpo_project` | MIT |
| Cumulative Volume Delta | `0xd3lbow/aggr.template` | MIT |
| Absorption / épuisement | `Azhagesan-dev/OrderFlowMap` | MIT |
| Déséquilibres empilés | (même image que Footprint — coloration bid/ask par niveau) | Apache-2.0 |
| Open Interest | `Effanuel/BitMEX-Open-Interest-chart` | MIT |
| Funding rate | `StephanAkkerman/funding-rate-heatmap` | MIT |
| Cartes de liquidation | `aoki-h-jp/py-liquidation-map` | MIT |

Deux nuances à connaître : "Déséquilibres empilés" réutilise l'image Footprint (aucune image libre dédiée trouvée qui isole spécifiquement l'empilement sur plusieurs niveaux) et "Absorption/épuisement" utilise un outil de visualisation order flow général (DOM + bulles de volume + mur de liquidité) plutôt qu'un graphique isolant précisément ce seul phénomène — les deux restent des illustrations pertinentes du sujet, juste moins ciblées que les 7 autres. Aucune image portant un logo/watermark d'un produit commercial (Bookmap, Coinglass, etc.) n'a été retenue, uniquement des graphiques regénérés par des projets open source à partir de leurs propres calculs.

**Filet de sécurité si une image ne charge pas** : chaque `<img>` a un `onerror` qui masque tout le bloc (image + légende de crédit) plutôt que de laisser une icône d'image cassée avec un texte alternatif à côté — exactement le bug trouvé et corrigé plus haut sur la page Concours EDB+, qu'on ne voulait pas revoir ici. Techniquement : une table `OF_CONCEPT_IMAGES` (url/alt/crédit par concept) et une fonction `ofSectionDiagram(key)` qui construit l'`<img>` + la légende "Source : ... (licence ...)." ; chaque section concernée porte une clé `svg:"..."` insérée automatiquement juste après son titre par `renderLearnDoc()` (nom de clé conservé tel quel en interne, mais c'est bien une image, pas un schéma).

Testé avec Playwright : impossible de vérifier le chargement réel de ces images depuis cet environnement de test (aucun accès internet sortant depuis le navigateur headless du bac à sable, comme pour toutes les photos Pexels déjà utilisées ailleurs dans l'app) — mais ça a permis de vérifier le point important, à savoir que le filet de sécurité fonctionne : sur les 9 sections, chaque bloc image disparaît proprement (pas d'icône cassée, pas de texte alternatif orphelin) quand l'image ne charge pas, le texte continue de s'enchaîner normalement. À vérifier une fois déployé (accès internet réel) que les 9 images s'affichent bien.

**Nuance à connaître sur l'hébergement (`raw.githubusercontent.com`)** : GitHub ne présente pas ces URLs comme un CDN d'images destiné à un usage en production sur un site tiers — ça reste stable et gratuit dans la pratique, mais pas officiellement garanti dans la durée ni pensé pour un trafic important. Pour l'usage EDB (une poignée de traders de l'association qui consultent une fiche de cours de temps en temps), c'est largement suffisant, exactement comme pour les photos Pexels hotlinkées ailleurs. Si un jour une image cesse de charger ou que tu préfères l'héberger toi-même : télécharge le fichier, uploade-le à côté d'`index.html` sur GitHub Pages, et remplace l'URL correspondante dans `OF_CONCEPT_IMAGES` par son nom de fichier local — même bascule que celle déjà documentée plus haut pour les photos Pexels du Concours EDB+.

Testé avec Playwright (compte de test frais) : la fiche Order Flow complète a été ouverte et parcourue en scrollant — les 9 nouveaux schémas s'affichent tous correctement, lisibles, sans chevauchement de texte, dans le bon ordre, suivis du bon paragraphe ; le bouton "Faire le quiz →" reste présent en bas ; aucune erreur JavaScript. Le contenu du quiz lui-même (questions/réponses) n'a pas été modifié dans ce passage — seule la fiche de cours a été enrichie.

**À déployer : uniquement `index.html`**.

### Concours EDB+ (Challenge Hardcore) : les 5 réussites doivent maintenant être d'affilée, et la limite d'ouvertures passe de 15 à 30

Demandé : "il faut faire 5 challenge à la suite pas juste 5" — jusqu'ici, `state.hardcore200kPasses` était un **total cumulé à vie** : 5 réussites qualifiées sur le palier 200 000 $ suffisaient pour décrocher la récompense, peu importe le nombre d'échecs entre-temps sur ce même palier. C'est maintenant une **série (streak)** : le compteur repart à zéro dès qu'un passage sur le 200 000 $ casse la série.

**Ce qui casse la série (remet le compteur à 0)** :
- Un Challenge 200 000 $ qui échoue (perte journalière ou drawdown dépassé) — géré dans `updateChallengeStatus()`, branche `c.phase = "failed"`.
- Un Challenge 200 000 $ qui se termine financé (Étape 1 + Étape 2 validées) mais **sans les 5 trades qualifiés minimum** — avant, ce cas ne faisait qu'ignorer le passage (ni +1 ni reset) ; maintenant il casse la série exactement comme un échec, pour que "5 d'affilée" veuille vraiment dire 5 réussites propres sans accroc entre les deux.

**Ce qui NE touche PAS la série** : un Challenge sur un autre palier (50k, 100k, etc.), qu'il réussisse ou échoue — le concours reste strictement limité au palier 200 000 $, dans un sens comme dans l'autre.

Techniquement, deux points d'entrée dans `updateChallengeStatus()` : le reset a été ajouté dans la branche d'échec (juste après `c.phase = "failed"`, si `c.tier===200000`), et dans la branche financée existante, le `if (qualifyingInRun >= HARDCORE_MIN_QUALIFYING_TRADES)` a maintenant un `else { state.hardcore200kPasses = 0; }`. Le badge `hardcore_master` continue de se déclencher exactement une fois, dès que le compteur atteint 5 (donc seulement sur 5 réussites consécutives désormais).

**Limite d'ouvertures relevée de 15 à 30** (`CHALLENGE_200K_MAX_OPENS`) : avec "5 réussites dans le désordre", 15 tentatives à vie étaient déjà généreuses. Avec "5 d'affilée", un seul échec sur la 5e tentative renvoie à zéro et mange une partie du quota sans rien rapporter — 15 devenait trop serré pour laisser une vraie chance de compléter la série. Le texte du règlement (page Concours EDB+ verrouillée et déverrouillée) et le message d'alerte à la limite ont été mis à jour en conséquence ; aucun autre changement de logique sur ce compteur (toujours à vie, toujours uniquement sur le palier 200k).

**Textes mis à jour pour que ce soit clair pour les traders** : le sous-titre et le paragraphe d'intro de la page Concours EDB+ débloquée, l'étiquette de la barre de progression ("... réussis à la suite"), le message de statut sous la barre, la règle sur les trades qualifiés (précise maintenant qu'un passage non qualifié remet la série à zéro), une nouvelle règle dédiée à l'enchaînement, la description du badge Challenge Hardcore, et le détail visible côté admin dans le tableau des comptes Challenge.

Vérifié avec un test isolé qui rejoue la vraie fonction `updateChallengeStatus()` (extraite telle quelle du fichier) sur 4 scénarios simulés : réussite/réussite/échec/réussite → série 1, 2, 0, 1 ; 4 réussites puis un passage non qualifié puis une réussite → 1, 2, 3, 4, 0, 1 ; 5 réussites d'affilée → le badge se déclenche exactement une fois, à la 5e ; un échec ou une réussite sur un autre palier (50k/100k) ne touche jamais le compteur du 200k. Les 4 scénarios passent.

**À déployer : uniquement `index.html`**.

### Quitter un quiz en cours de route est désormais une pause, pas un échec — + un bouton admin pour reset uniquement les quiz d'un trader

Demandé : quand un trader quitte la page d'un quiz (en cliquant sur un autre onglet de nav) pour aller ailleurs dans l'app, ça ne doit être qu'une **mise en pause** — reprise possible plus tard exactement là où il s'était arrêté — jamais un échec.

**Avant** : cliquer explicitement sur le bouton "Quitter" à l'intérieur d'un quiz sauvegardait bien la position (`progress.inProgress = {idx, correctSoFar}`), permettant une vraie reprise plus tard. Mais **toute autre façon de quitter** — cliquer directement sur un autre onglet de navigation (Trading, Profil, Classement, etc.) sans passer par "Quitter" — ne sauvegardait rien : `switchView("quiz")` appelle inconditionnellement `renderQuizDeckList()`, qui repart de zéro. Résultat concret pour le trader : sa question en cours et son nombre de bonnes réponses de la tentative disparaissaient silencieusement ; à son retour, il ne voyait plus "Reprendre" mais "Recommencer", ce qui déclenche une nouvelle tentative (`attempts+1`) — et donc une décote sur la valeur des questions pas encore résolues — juste pour avoir changé d'onglet.

**Correctif** : une nouvelle fonction `pauseQuizIfActive()` sauvegarde automatiquement la position en cours (idx + bonnes réponses), exactement comme le bouton "Quitter", dès qu'on quitte l'écran d'une question en cours — sans jamais toucher au compteur `attempts`. Elle est appelée :
- en tout premier dans `switchView()`, donc avant tout changement d'onglet principal (Trading, Profil, Classement, Concours, etc.) ;
- sur `visibilitychange` (l'app passe en arrière-plan — écran verrouillé, changement d'appli) ;
- sur `beforeunload` (fermeture ou rechargement de l'onglet du navigateur).

Un nouveau drapeau `quizScreenActive` (vrai uniquement pendant qu'une question est réellement affichée — jamais sur l'intro du quiz, la liste des decks, ou l'écran de score final) évite que `pauseQuizIfActive()` n'écrive une position bidon quand il n'y a en réalité rien en cours (ex : le trader vient juste de consulter l'intro d'un quiz sans avoir cliqué "Commencer").

Vérifié avec un test Playwright bout en bout (démarrage réel d'une tentative, réponse à la question 1, avancée à la question 2, puis navigation vers un autre onglet **sans** cliquer sur "Quitter") : la position (`idx:1`) est bien sauvegardée, `quizScreenActive` repasse à `false`, et le compteur `attempts` reste inchangé (1, pas 2) — donc aucune tentative "gâchée" pour avoir changé d'onglet.

**Bonus demandé : reset des résultats quiz d'un trader, depuis l'Admin.** Le bouton "Reset" existant dans le tableau Admin réinitialise TOUT le compte (cash, positions, historique, badges, challenge...) — trop large pour juste vouloir effacer les résultats de quiz d'un trader (ex : litige sur le classement, ou vouloir rejouer les quiz pour de vrai). Nouveau bouton dédié **"Reset quiz"**, à côté du bouton "Reset" complet dans le tableau Admin, qui ne touche que :
- `quizProgress` (remis à `{}`) et `quizTotal` (remis à 0) — les scores et progressions de chaque deck de quiz ;
- les stats Superflash (`superflashBest`, `superflashBestCorrect`, `superflashAttempts`) ;
- les 4 badges liés aux quiz (`first_quiz_perfect`, `options_master`, `all_quizzes_perfect`, `first_superflash`), supprimés via `FieldValue.delete()` un par un — pas les autres badges.

Le compte de trading (cash, positions, historique), le challenge prop firm, le statut EDB+, le journal, etc. ne sont **pas** touchés — c'est bien la différence avec le "Reset" complet existant. Une confirmation dédiée ("Réinitialiser uniquement les résultats Connaissances/Quiz...") protège contre un clic accidentel.

Vérifié avec un test isolé (même méthode que d'habitude — la vraie fonction `adminResetTraderQuiz()` extraite du fichier et rejouée avec des mocks Firestore) sur 2 scénarios : confirmation acceptée → le patch Firestore contient bien les bons champs remis à zéro et les 4 suppressions de badges, sans aucun champ de trading ; confirmation annulée → aucun appel Firestore n'est fait. Les 2 scénarios passent. Syntaxe du fichier entier revérifiée (`node --check`).

**À déployer : uniquement `index.html`**.

### Un challenge FINANCÉ peut désormais être suivi d'un nouveau challenge sans "abandon"

Demandé : un trader qui a déjà financé un compte 200 000 $ était obligé de passer par "Abandonner"/"Recommencer" (dans la modale "Gérer ce challenge", avec un texte parlant d'un challenge "qui sera abandonné") pour pouvoir démarrer un deuxième 200 000 $ — alors que le premier est un SUCCÈS, pas un échec, et qu'il était de toute façon déjà conservé tel quel dans l'historique (`archiveChallenge()` le tague `outcome: "funded"`, jamais `"abandoned"` — jamais perdu). Le vrai problème n'était donc pas la perte de données mais le parcours et le vocabulaire : aucun accès direct à un nouveau challenge tant que l'ancien (même financé) restait "actif", et un langage qui donnait l'impression de jeter une réussite à la poubelle.

**Important, cadrage volontairement limité** : l'app ne permet toujours qu'UN SEUL compte prop firm actif/tradable à la fois (le modèle ne gère que deux "emplacements" — compte normal et compte prop — pas plus, voir `bookDataFor()`/`state.parked`). Ce n'est donc pas "plusieurs challenges tradés en parallèle" — juste : arrêter de traiter un compte déjà financé comme quelque chose qu'on abandonne pour en démarrer un autre.

**Ce qui change concrètement** : sur la page Challenge, quand le challenge en cours est au statut `funded`, une nouvelle section apparaît sous son résumé — "🎉 Compte financé conservé — démarrer un nouveau challenge" — avec la même grille de comparaison des paliers que sur la page vide (Étape 1/2, pertes max, levier). Cliquer une taille ouvre une confirmation honnête ("Ton compte financé actuel (...) n'est PAS supprimé — il reste dans ton historique des comptes essayés, juste remplacé comme compte prop firm ACTIF par ce nouveau challenge"), puis :
- `archiveChallenge()` conserve le compte financé dans `state.challengeHistory` (tier, dates, équité finale, tag `"funded"`) — visible dans "Historique des comptes essayés", exactement comme avant ;
- le nouveau challenge démarre normalement via `startChallenge(tier)` (nouveau compte prop vierge, compteur `challenge200kOpens` incrémenté si palier 200k, limite de 30 ouvertures toujours vérifiée en amont) ;
- le compte NORMAL n'est jamais touché — `startChallenge()` relit toujours `bookDataFor("normal")`, qui retrouve les bonnes données que le compte normal soit actif ou parqué au moment de l'appel.

Un challenge encore EN COURS (Étape 1/2) ne montre PAS cette grille — passer à une autre taille sans finir une évaluation en cours reste un vrai abandon, donc ça continue de passer par "Gérer ce challenge" → "Recommencer"/"Abandonner" (comportement inchangé).

Techniquement : la grille de comparaison des paliers (avant dupliquée) est factorisée dans `challengeCompareGridHtml()` + `wireChallengeCompareGrid(onPick)`, réutilisée à la fois pour le cas "aucun challenge" (→ `confirmStartChallenge()`, inchangé) et le nouveau cas "financé" (→ `confirmStartChallengeAfterFunded()`, nouveau — même limite 200k et même vérif EDB+ que `confirmStartChallenge()`, mais texte de confirmation honnête et garde-fou qui ne fait rien si le challenge n'est pas au statut `funded`).

Vérifié avec un test isolé qui rejoue les vraies fonctions extraites du fichier (`startChallenge`, `archiveChallenge`, `confirmStartChallengeAfterFunded`, `bookDataFor`, etc.) : démarrage d'un 200k → passage simulé à `funded` → démarrage d'un 100k via la nouvelle fonction. Résultat confirmé : le compte normal (cash et historique de trades) ressort identique et intact ; l'ancien 200k apparaît dans `challengeHistory` avec `outcome: "funded"` ; le nouveau challenge est bien un 100k tout neuf en Étape 1 ; et appeler la fonction sur un challenge qui n'est PAS financé ne fait rien (garde-fou). Syntaxe du fichier entier revérifiée (`node --check`).

**À déployer : uniquement `index.html`**.

### Ajout du pétrole (WTI) aux actifs tradables

Demandé : pouvoir trader le pétrole. Nouvel actif ajouté dans `ASSETS`, suivant exactement le même modèle que l'Or/l'Argent déjà en place (un vrai instrument perpétuel Crypto.com qui suit le prix spot, pas de rescale à appliquer) :

```js
{symbol:"OIL", name:"Pétrole (WTI, indice perp. CLUSD)", instrument:"CLUSD-PERP", decimals:2, icon:"🛢️", color:"#8b5e3c"},
```

`CLUSD-PERP` est le vrai instrument Crypto.com Exchange qui suit le WTI (pétrole brut américain — "CL" est le ticker standard du contrat à terme NYMEX) : perpétuel, quote en USD, tradable, vérifié en direct via l'API publique de Crypto.com (dernier prix ~90 $/baril au moment de l'ajout, carnet d'ordres et volume actifs). Comme pour l'Or/l'Argent, aucune valeur "instrument" avec underscore différente ni `binanceSymbol` — le flux de prix passe automatiquement par `fetchTickerCryptoCom()`, exactement le même chemin de code que SILVER, sans rien à modifier ailleurs (watchlist, ticket d'ordre, calculateur de position, TP/SL, export admin des symboles : tout lit `ASSETS`/`visibleAssets()` génériquement).

**Un seul autre endroit à mettre à jour** : `TV_SYMBOL_MAP`, qui choisit le symbole affiché dans le graphique TradingView (indépendant du flux de prix qui sert réellement au trading — exactement comme l'Or utilise déjà `PAXG_USD` pour trader mais `HIP3XYZ:GOLDUSDC.P` pour le graphique). L'équivalent HIP3XYZ du pétrole existe bien (`HIP3XYZ:CLUSDC.P`), mais vérifié comme "Market closed / No trades" au moment de l'ajout — un marché visiblement peu liquide, qui aurait donné un graphique vide aux traders. Utilisé à la place : `OANDA:WTICOUSD`, un symbole TradingView standard et actif (même fournisseur, OANDA, déjà utilisé pour EURUSD).

Vérifié avec un test Playwright : l'actif OIL apparaît bien dans la watchlist (icône, nom, ligne complète), `selectSymbol("OIL")` fonctionne, et `fetchTickerRest()` route bien vers l'API Crypto.com (pas de fallback Binance, comme attendu puisqu'aucun `binanceSymbol` n'est défini) — testé avec une réponse HTTP simulée puisque ce bac à sable n'a pas d'accès réseau réel vers `api.crypto.com`, mais l'instrument `CLUSD-PERP` a été confirmé actif et son prix confirmé en direct via l'API Crypto.com avant l'ajout. Syntaxe du fichier entier revérifiée (`node --check`).

**À déployer : uniquement `index.html`**.

### Le pétrole passe de Crypto.com aux perps Hyperliquid

Demandé juste après l'ajout ci-dessus : relier le pétrole aux perps Hyperliquid plutôt qu'à Crypto.com. Remplacé entièrement — l'actif OIL ne touche plus du tout Crypto.com.

**Source** : le marché "CL" (WTI) du dex builder-deployed (HIP-3) `xyz` de Hyperliquid (`trade[xyz]`), confirmé par une recherche croisée sur la documentation officielle Hyperliquid (GitBook) + docs.trade.xyz + un exemple réel externe (PR DefiLlama interrogeant l'endpoint `perpDexs` en direct, qui confirme `xyz` comme dex actif avec ~3,97 Md$ d'open interest). Contrairement à Crypto.com/Binance (une URL REST par type de requête), l'API publique Hyperliquid est un point d'entrée POST+JSON unique (`https://api.hyperliquid.xyz/info`), sans clé/auth, où chaque requête précise un champ `type` :
- Prix (`metaAndAssetCtxs`, avec un champ `dex:"xyz"`) → repère "CL" dans `meta.universe`, lit son `markPx` (prix) et `prevDayPx` (pour la variation) à l'index correspondant dans `assetCtxs`.
- Carnet d'ordres (`l2Book`, coin `"xyz:CL"`) → vrai bid/ask (pas de bid/ask dans `metaAndAssetCtxs`), réutilisé à la fois pour le spread du ticker ET pour le widget DOM.
- Bougies (`candleSnapshot`, coin `"xyz:CL"`, mêmes chaînes d'intervalle "1m"/"5m"/"15m"/"1h" que l'app déjà).

**Robustesse** : si `l2Book` échoue (endpoint le moins bien documenté pour un dex HIP-3 — la convention `"dex:coin"` y est déduite par analogie avec `candleSnapshot`, pas donnée en exemple littéral dans la doc officielle), le ticker ne plante pas : il retombe sur le `markPx` des deux côtés (spread nul) plutôt que de faire échouer tout le tick — mêmes principes de repli que Binance→Crypto.com déjà en place pour les autres actifs.

**Nouvelles fonctions** (`fetchTickerHyperliquid`, `fetchCandlesHyperliquid`, `fetchDepthHyperliquid`, `hlInfoPost`) branchées dans les 3 aiguilleurs existants (`fetchTickerRest`/`fetchCandlesRest`/`fetchDepthRest`) via un nouveau champ `hyperliquid:{dex,coin}` sur l'entrée OIL (remplace `instrument`/`binanceSymbol`) — aucun autre endroit du code à toucher (watchlist, ticket d'ordre, calcul de marge/PnL/liquidation, TP/SL, export admin : tout générique via `ASSETS`).

**Le graphique TradingView reste sur `OANDA:WTICOUSD`, volontairement inchangé** — l'équivalent Hyperliquid sur TradingView (`HIP3XYZ:CLUSDC.P`) avait déjà été vérifié "Market closed / No trades" lors de l'ajout précédent ; ça reste vrai indépendamment de la source de prix utilisée pour trader, donc pas de raison de basculer ce symbole-là spécifiquement et de risquer un graphique vide.

**⚠️ Deux points non vérifiables dans ce bac à sable (aucun accès réseau réel vers `api.hyperliquid.xyz`), à surveiller après déploiement** :
1. La convention exacte `"xyz:CL"` pour `l2Book` — si le carnet/spread de l'OIL semble faux une fois en ligne, c'est le premier endroit à vérifier (devtools → Network).
2. Les en-têtes CORS de `api.hyperliquid.xyz/info` — l'endpoint est documenté public/sans auth et largement utilisé par des dashboards côté navigateur, mais pas testé directement ici. Si le pétrole n'affiche jamais de prix une fois en ligne, regarder la console pour une erreur CORS.

Vérifié avec un test Playwright complet (réponses HTTP simulées pour les 3 types de requête `metaAndAssetCtxs`/`l2Book`/`candleSnapshot`, univers à 5 actifs avec "CL" en 5ᵉ position pour confirmer que l'indexation positionnelle fonctionne) : prix/variation corrects, `processTicker()` réel alimenté correctement, `fillPrice()` réel confirmé (achat au ask, vente au bid), bougies et carnet corrects, ET repli sans erreur quand `l2Book` échoue (spread nul sur le mark price). Syntaxe du fichier entier revérifiée (`node --check`).

**À déployer : uniquement `index.html`**.

### Correctif : le pétrole restait "hors ligne" une fois déployé — `metaAndAssetCtxs` renvoie les noms préfixés du dex

Le pétrole affichait "hors ligne" / "flux indisponible" en prod juste après le déploiement du changement Hyperliquid ci-dessus — repéré sur une capture d'écran envoyée par l'utilisateur. Comme ce bac à sable n'a pas d'accès réseau réel, j'ai diagnostiqué directement sur le site en ligne via le navigateur (Claude in Chrome) plutôt qu'en devinant :

- Le réseau lui-même n'avait AUCUN souci — la requête `POST api.hyperliquid.xyz/info` répondait bien `200`, donc ni CORS ni connectivité n'étaient en cause (les deux points d'incertitude notés dans l'entrée précédente).
- Le vrai bug : appelé avec `{"type":"metaAndAssetCtxs","dex":"xyz"}`, `meta.universe[i].name` renvoie **`"xyz:CL"`** (préfixé par le nom du dex), pas `"CL"` tout court — alors que la doc Hyperliquid ne donne cet exemple de préfixe que pour d'autres endpoints (`candleSnapshot`), jamais explicitement pour `metaAndAssetCtxs` avec un `dex` déjà précisé dans la requête. Le code cherchait `u.name === "CL"`, ne trouvait jamais de correspondance, et `fetchTickerHyperliquid()` levait `bad_payload` à chaque tick — d'où "hors ligne" en continu.
- `l2Book` et `candleSnapshot` (déjà appelés avec `"xyz:CL"`, le format préfixé) fonctionnaient déjà correctement de leur côté — testé en direct contre l'API réelle : `l2Book` renvoie un vrai carnet (bid ~89.78 $ / ask ~89.78 $), `candleSnapshot` renvoie de vraies bougies horaires. Seule la correspondance dans `metaAndAssetCtxs` était fausse.

**Fix** : `fetchTickerHyperliquid()` accepte maintenant les deux formes (`u.name===hl.coin || u.name===hl.dex+":"+hl.coin`) — couvre le comportement réellement observé en production (`"xyz:CL"`) sans casser le cas où un autre dex HIP-3 renverrait un jour la forme non préfixée que la doc générale suggère.

**Nettoyage au passage** : deux messages d'erreur oubliés mentionnaient encore "Flux Crypto.com indisponible" même pour un actif qui n'a jamais touché Crypto.com (OIL, maintenant sur Hyperliquid) — remplacés par un texte générique ("Flux de prix indisponible pour X") qui ne nomme plus une source spécifique.

Vérifié directement contre l'API Hyperliquid réelle en production (pas une simulation) via le navigateur : la correspondance corrigée retrouve bien "CL" à l'index 29 de l'univers avec son contexte de prix complet (markPx ~89,80 $, openInterest ~1,63M, funding, etc.) — prix réel du marché confirmé en direct au moment du correctif. Syntaxe du fichier entier revérifiée (`node --check`).

**À déployer : uniquement `index.html`**.

### Correctif : le graphique du pétrole affichait TradingView/OANDA au lieu du vrai marché Hyperliquid tradé

Signalé par capture d'écran : une fois le prix Hyperliquid du pétrole correctement affiché ($89,87 en haut), le graphique juste en dessous montrait encore "West Texas Oil · OANDA" avec une échelle de prix totalement différente (~93 547) — déroutant, juste à côté du ticket d'ordre qui trade au vrai prix Hyperliquid.

**Cause** : `TV_SYMBOL_MAP` était volontairement resté sur `OIL:"OANDA:WTICOUSD"` depuis l'ajout initial (voir entrées précédentes), car l'équivalent natif Hyperliquid sur TradingView (`HIP3XYZ:CLUSDC.P`) est "Market closed / No trades" — re-vérifié encore une fois à cette occasion, toujours vrai. Mais un symbole OANDA, même légitime et actif, cote le WTI d'un fournisseur différent de celui réellement tradé ici : deux prix différents pour "le même" pétrole, affichés côte à côte, sans qu'aucun symbole TradingView propre au marché Hyperliquid n'existe pour résoudre proprement l'incohérence.

**Fix** : plutôt que de chercher indéfiniment un symbole TradingView qui n'existe pas, le pétrole est maintenant forcé sur le graphique interne de l'app (bougies SVG), qui utilise déjà les vraies données Hyperliquid (mêmes prix que le ticket d'ordre) — et le bouton "TradingView" est désactivé (grisé, curseur `not-allowed`, tooltip explicatif) tant que le pétrole est sélectionné, pour éviter de proposer un choix qui recréerait l'incohérence.

Techniquement :
- Nouveau champ `tvUnavailable:true` sur l'entrée OIL dans `ASSETS`.
- `TV_SYMBOL_MAP` ne contient plus d'entrée `OIL` du tout (elle n'est de toute façon plus jamais consultée pour cet actif).
- Nouvelle fonction `effectiveChartSource()` : identique à la préférence globale `chartSource` de l'utilisateur pour tout actif normal, mais toujours forcée à `"internal"` quand l'actif sélectionné a `tvUnavailable`. `updateChart()` et le nouvel `applyChartSourceVisibility(eff)` (logique d'affichage/masquage extraite de `setChartSource()`, désormais appelée à chaque rendu — pas seulement au clic sur le bouton — pour rester synchronisée aussi lors d'un simple changement de symbole) lisent cette source effective plutôt que la préférence brute.
- Nouvelle fonction `updateChartSourceToggleAvailability()`, appelée à l'init et à chaque `selectSymbol()` : désactive le bouton "TradingView" (`disabled` + classe `.disabled` + `title` explicatif) quand l'actif sélectionné est `tvUnavailable`, le réactive sinon. Le gestionnaire de clic du bouton refuse aussi explicitement de passer en mode "tv" pour un actif `tvUnavailable` (ceinture et bretelles, au cas où le bouton resterait cliquable malgré l'attribut `disabled`).
- La préférence globale `chartSource` elle-même n'est jamais modifiée par ce mécanisme — un trader qui préfère TradingView pour tous ses autres actifs (BTC, ETH, GOLD…) retrouve exactement ce réglage dès qu'il quitte le pétrole pour un autre actif ; seul le pétrole est concerné.

Vérifié avec un test Playwright dédié (API Hyperliquid simulée pour metaAndAssetCtxs/l2Book/candleSnapshot, comme dans les entrées précédentes) : en sélectionnant le pétrole, le graphique interne s'affiche (SVG visible, panneau TradingView masqué), avec de vraies bougies dessinées (30 bougies, prix affiché $89,87 conforme au mock) ; le bouton TradingView est bien désactivé avec son tooltip ; un clic forcé dessus reste sans effet ; en revenant sur BTC, le bouton se réactive et le graphique TradingView (par défaut) réapparaît normalement ; en choisissant explicitement "Interne" puis en sélectionnant ETH, la préférence est bien respectée pour cet actif normal. Syntaxe du fichier entier revérifiée (`node --check`).

**À déployer : uniquement `index.html`**.

### Retour en arrière : le pétrole affiche à nouveau TradingView (symbole réel Hyperliquid xyz:CL), plutôt que d'être forcé sur le graphique interne

Retour utilisateur juste après le correctif précédent : préférence explicite pour voir la vraie chart "CL" de Hyperliquid sur TradingView plutôt que le graphique interne forcé. Revérifié une nouvelle fois (WebSearch + WebFetch) au moment de ce changement : `HIP3XYZ:CLUSDC.P` reste bien le symbole TradingView qui correspond exactement au marché "xyz:CL" tradé ici (même dex Trade[XYZ], même coin) — mais son propre flux de données sur TradingView affiche toujours "Market closed / No trades", alors que le marché Hyperliquid sous-jacent, lui, est bien vivant et tradé (confirmé en direct par API dans une entrée précédente). Ce décalage vient donc du flux TradingView pour ce symbole précis, pas d'un bug de l'app.

**Changement** : retiré le flag `tvUnavailable` de l'entrée OIL dans `ASSETS`, et remis `OIL:"HIP3XYZ:CLUSDC.P"` dans `TV_SYMBOL_MAP` (avec un commentaire à jour expliquant le compromis : symbole exact mais flux TradingView inactif). Le pétrole se comporte donc à nouveau comme n'importe quel autre actif : TradingView par défaut, bouton "Interne"/"TradingView" cliquable normalement, préférence `chartSource` de l'utilisateur respectée.

**L'infrastructure `tvUnavailable`/`effectiveChartSource()`/`updateChartSourceToggleAvailability()` ajoutée dans l'entrée précédente n'a pas été supprimée** — elle est laissée en place (commentaires mis à jour pour refléter qu'aucun actif ne porte plus ce flag aujourd'hui) au cas où un futur actif se retrouverait un jour sans aucun symbole TradingView exploitable ; elle ne change rien au comportement tant qu'aucun actif ne porte `tvUnavailable`.

Vérifié avec un test Playwright dédié (même API Hyperliquid simulée) : en sélectionnant le pétrole, le graphique TradingView s'affiche bien (panneau interne masqué), avec le widget chargé sur le symbole `HIP3XYZ:CLUSDC.P` ; le prix affiché au-dessus du graphique reste le vrai prix Hyperliquid ($89,87, conforme au mock) même en mode TradingView ; le bouton "Interne" reste utilisable et affiche bien les vraies bougies quand on clique dessus ; en revenant sur BTC, le comportement normal (bouton TradingView actif par défaut) est inchangé. Syntaxe du fichier entier revérifiée (`node --check`).

**À déployer : uniquement `index.html`**.

### Préparation du changement d'adresse : `nobi-trading.github.io` → `edb-trading.github.io`

Demandé : changer l'URL du site pour `edb-trading.github.io/paper-tape` (probablement en vue d'un renommage du compte/organisation GitHub `NOBI-TRADING` en `EDB-TRADING`). Cette bascule ne se fait pas dans le code — c'est une action côté GitHub (renommer le compte ou l'organisation), pas quelque chose que ce fichier peut déclencher — mais tout ce qui, dans le code et cette doc, dépendait explicitement de l'ancienne adresse a été mis à jour par anticipation :

- `index.html` : les balises `og:image`, `og:url` et `twitter:image` (aperçus de lien Discord/WhatsApp/X/LinkedIn/iMessage) pointent maintenant vers `https://edb-trading.github.io/paper-tape/...` au lieu de `https://nobi-trading.github.io/paper-tape/...`.
- Les deux mentions du domaine dans les instructions Firebase ci-dessus (section magic link + section Google) ont été mises à jour pour indiquer `edb-trading.github.io` comme domaine à autoriser.

**⚠️ Ce qui reste à faire côté GitHub et Firebase, une fois le renommage effectué (pas automatisable depuis ici)** :
1. Renommer le compte/organisation sur GitHub (Settings → tout en bas → "Danger zone" → "Rename organization", ou "Change username" si c'est un compte personnel plutôt qu'une organisation). GitHub redirige automatiquement les liens `github.com/...` vers la nouvelle adresse pendant un moment, mais **l'ancien nom redevient disponible pour n'importe qui** — à ne faire que quand tu es prêt.
2. Vérifier que le site répond bien sur `https://edb-trading.github.io/paper-tape/` après le renommage (ça peut prendre quelques minutes à se propager ; si ça ne marche toujours pas, aller dans Settings → Pages du dépôt et re-sauvegarder la source pour forcer une reconstruction).
3. **Important, sans quoi la connexion (lien magique + Google) casserait** : dans la console Firebase, Authentication → Settings → Authorized domains → ajouter `edb-trading.github.io` (l'ancien `nobi-trading.github.io` peut être retiré une fois confirmé que plus personne n'en a besoin, ou laissé sans risque).

**À déployer : uniquement `index.html`**.

### Ajout d'un bloc "Pseudo" dans l'onglet Profil, en plus du champ dans le bandeau du haut

Demandé : pouvoir changer son pseudo depuis l'onglet Profil, pas seulement depuis le petit champ "TRADER" du bandeau en haut de l'écran (facile à manquer / ne ressemble pas à un champ modifiable). Ajout d'une carte "Pseudo" tout en haut de l'onglet Profil (juste après la carte "Compte"), avec un champ de saisie (16 caractères max, comme le champ existant), un bouton "Enregistrer" et une confirmation "Pseudo mis à jour ✓" qui disparaît après 2,5s.

Les deux champs (bandeau + onglet Profil) écrivent dans le même `state.username` et se recopient l'un l'autre immédiatement à chaque modification (pas besoin d'attendre le prochain tick de prix pour que l'autre affiche la bonne valeur), donc peu importe lequel le trader utilise, tout reste synchronisé. Testé via Playwright (modification depuis la carte Profil → bandeau mis à jour instantanément, et inversement).

**À déployer : uniquement `index.html`**.

### Bug corrigé : lancer Google ET email/mot de passe en même temps sur l'écran de connexion "remplaçait" le compte Google

Signalé : en remplissant le formulaire email/mot de passe pendant qu'une connexion Google était encore en cours (popup ouverte), le compte connecté finissait par être celui du formulaire classique — donnant l'impression que le compte Google avait été supprimé/écrasé.

Ce qui se passait réellement : Firebase Auth ne garde qu'un seul utilisateur connecté à la fois dans l'onglet. Chaque bouton du gate ("Continuer avec Google", "Se connecter", "Créer un compte", "Mot de passe oublié ?") ne se désactivait que lui-même pendant son propre appel — les trois autres restaient cliquables. Si la popup Google mettait quelques secondes (le temps de choisir un compte) et qu'entre-temps le trader remplissait et validait le formulaire classique, cet appel-là pouvait se terminer après celui de Google : `onAuthStateChanged` bascule alors toute l'app sur ce compte-là. Le compte Google n'était pas réellement supprimé (chaque compte a son propre document Firestore, sous un uid différent) — l'app affichait juste, sans prévenir, un compte différent de celui que le trader croyait utiliser.

Correctif : un verrou partagé désactive maintenant les quatre actions du gate dès que l'une d'elles est en cours, jusqu'à ce qu'elle se termine (succès ou erreur) — impossible de lancer une deuxième méthode de connexion pendant qu'une autre est en vol. Vérifié via Playwright avec une popup Google simulée lente : les trois autres boutons restent bien grisés pendant l'attente, un clic sur "Créer un compte" pendant ce temps est bien ignoré, et c'est bien le compte Google qui finit connecté.

**À déployer : uniquement `index.html`**.

### Panneau admin : nouveau bouton "Badges" pour attribuer/retirer manuellement n'importe quel badge

Demandé : pouvoir corriger un badge (en attribuer un qui aurait dû se débloquer tout seul, ou en retirer un obtenu par erreur/bug), directement depuis le panneau admin, sans devoir bidouiller Firestore à la main.

Nouveau bouton "Badges" à côté de "Solde" sur chaque ligne du tableau admin, qui ouvre une liste à cocher de tous les badges existants (ceux déjà obtenus sont pré-cochés) — cocher/décocher puis "Enregistrer" attribue ou retire exactement les badges dont l'état a changé. Un badge attribué manuellement est stocké exactement comme un badge gagné normalement (`badges.<id> = {earnedAt, ...}`, juste avec un `grantedByAdmin:true` en plus) — il apparaît donc pour le trader comme n'importe quel autre badge débloqué (même tuile, même date dans la fenêtre de détail), aucune différence visible.

Aucun changement de règles Firestore nécessaire : un admin peut déjà écrire n'importe quel champ sur n'importe quel compte (c'est ce qui permet déjà "Solde", "Activer EDB+", etc.) — ce bouton utilise exactement le même chemin.

Point technique découvert en testant : les cases à cocher ne doivent PAS porter l'attribut `data-badge-id` (utilisé ailleurs par le popup "détails d'un badge" au clic, en délégation globale sur tout le document) — sinon cliquer sur une case ouvrait le popup d'info du badge à la place et fermait la fenêtre d'attribution. Utilisé `data-manage-badge-id` à la place pour éviter la collision. Vérifié via Playwright (ouverture, coche/décoche plusieurs badges, sauvegarde, ré-ouverture pour confirmer que l'état sauvegardé est bien reflété).

**À déployer : uniquement `index.html`**.

### Refonte "Desk" (proposition alternative — version précédente conservée pour retour arrière)

Demandé : "propose-moi une alternative, carte blanche" — avec retour à la version d'avant si ça ne plaît pas. **La version d'avant est livrée telle quelle dans `version_avant_refonte/` (index.html + firestore.rules)** : pour revenir en arrière, il suffit de re-uploader ces deux fichiers.

**Design**
- Nouvelle structure d'app : barre latérale à gauche avec la navigation regroupée en 4 sections (Trading · Communauté · Apprendre · EDB+) au lieu de 12 onglets en ligne. Sur les écrans < 1600 px elle se replie en rail d'icônes (pour garder un graphique large dans le Terminal) ; bouton en bas pour l'agrandir/réduire, choix mémorisé par navigateur.
- Barre du haut simplifiée : titre de la page, statut live, équité + PnL ouvert, sélecteur de thème dans un petit menu (icône palette) au lieu des 6 pastilles permanentes, bouton widgets visible seulement sur le Terminal. Le compte (avatar, pseudo, équité) est en bas de la barre latérale.
- Mobile : barre d'onglets fixe en bas (Terminal, Classement, Chat, Apprendre, Menu) ; "Menu" ouvre la navigation complète en tiroir. L'en-tête mobile passe d'environ 240 px à 56 px.
- Typographie : Geist (texte) + Geist Mono (chiffres) à la place d'IBM Plex ; les textes explicatifs passent de ~9,5 px mono à 12,5 px sans-serif ; titres de cartes en casse normale ; boutons, champs et cartes arrondis et plus aérés. Palette Ember légèrement approfondie, mêmes couleurs de thème pour les 5 autres.
- Logo vectoriel (ruban + bougies) intégré dans l'app et sur l'écran de connexion, qui gagne un vrai titre ("Apprends les marchés en tradant. Sans risquer un euro.") et, sur mobile, affiche le formulaire en premier.
- Classement : podium pour le top 3, colonnes Trades et Taux de réussite, et les comptes qui n'ont jamais tradé sont listés à part ("Pas encore classés — un seul trade suffit") au lieu d'apparaître à +0,00 % au milieu du classement.
- Profil : Compte + Pseudo + Photo + Aide fusionnés en un en-tête (avatar cliquable, pseudo modifiable directement, statuts, 4 chiffres clés, déconnexion).
- Bug corrigé au passage : sur mobile, les champs TP/SL du ticket élargissaient la page (~430 px pour un écran de 390), ce qui décalait la bulle de chat et tout ce qui est fixé à l'écran.

**Fonctionnel**
- Nouveau compte : choix du pseudo dans une petite fenêtre avant le tutoriel (fini les "Trader-1234" méconnaissables dans le classement).
- Terminal : tant qu'aucun trade n'a été ouvert, le widget Positions affiche un mini guide "Prêt pour ton premier trade ?" (3 étapes).
- Écran de connexion : rappelle la méthode utilisée la dernière fois sur ce navigateur ("Dernière connexion : Google (m•••@gmail.com)") et met ce bouton en avant — c'est exactement le mélange Google / email qui avait créé le compte en double.

**Sécurité / coûts (important)**
- **Bug corrigé : les actions admin étaient écrasées si le trader avait l'app ouverte.** `persistAccount()` réécrivait tout le document du trader toutes les 10-30 s avec sa copie locale — donc un "Activer EDB+", "Passer admin" ou un badge attribué depuis le panneau admin était annulé dans les secondes qui suivaient si le trader était connecté. Désormais la sauvegarde passe par `.update()` et n'inclut plus jamais `isAdmin`, `edbPlus` ni `badges` (les badges gagnés sont écrits un par un). Limite restante : "Solde" et "Reset" touchent au cash/positions que le navigateur du trader réécrit lui-même — les faire de préférence quand le trader n'est pas connecté (ou lui demander de recharger la page).
- **`firestore.rules` : un trader ne peut plus s'activer EDB+ lui-même** (avant, seul `isAdmin` était protégé : `edbPlus: true` s'écrivait depuis la console du navigateur).
- **Lectures Firestore** : les 5 classements étaient écoutés en permanence par chaque onglet ouvert → chaque sauvegarde d'un trader déclenchait une lecture chez tous les autres connectés (coût qui croît comme le carré du nombre de connectés). Ils ne sont maintenant écoutés que quand la vue qui les affiche est ouverte (Classement ; Chat pour les badges des auteurs ; Connaissances pour les classements quiz/Superflash). Le compteur de temps passé n'écrit plus toutes les 30 s mais toutes les 3 min (et à la mise en arrière-plan de l'onglet).
- Rappel concours 400 € : le compteur `hardcore200kPasses` reste calculé dans le navigateur du trader (impossible à sécuriser totalement côté client) — vérifier l'historique du challenge dans le panneau admin avant tout versement.

Testé via Playwright (données simulées) : les 12 vues en desktop 1280/1440/1920 et en mobile 390 px, thèmes Ember/Azure/Ink, tiroir mobile, podium, création de compte (pseudo → tutoriel → premier trade → badge → entrée au classement), non-écrasement de edbPlus/badges par la sauvegarde client, nombre d'écouteurs actifs par vue. Aucune erreur JS.

**À déployer, dans cet ordre : `index.html` d'abord, puis `firestore.rules`** (Firebase → Firestore → Règles → coller → Publier). Dans l'autre ordre, un trader qui a encore l'ancienne page ouverte verrait ses sauvegardes refusées jusqu'à ce qu'il recharge.

### Chat refait (style messagerie)

Demandé : améliorer le design du chat.
- Le chat occupe maintenant toute la hauteur de l'écran : en-tête (titre, avatars des derniers participants, nombre de participants), fil de messages qui défile, zone d'écriture fixée en bas.
- Style messagerie : séparateurs de jour ("Hier", "Aujourd'hui", "lundi 22 septembre"), messages consécutifs d'une même personne (moins de 6 min d'écart) regroupés sous un seul avatar + pseudo, ses propres messages à droite dans la couleur du thème, heure discrète dans la bulle, "modifié" si édité.
- Photos de profil affichées dans le chat (les nouveaux messages enregistrent `authorPhotoURL` ; les anciens retrouvent la photo via le classement). Clic sur un avatar → profil du trader.
- Liens cliquables, `@pseudo` mis en couleur, et un message qui te mentionne est entouré en doré.
- Modifier / Supprimer et le 👍 n'apparaissent qu'au survol (au toucher sur mobile) ; le 👍 reste visible dès qu'il y a au moins une réaction.
- Zone d'écriture multi-lignes : Entrée envoie, Maj+Entrée va à la ligne ; la zone s'agrandit avec le texte ; bouton image et bouton envoyer en icônes.
- Si tu es remonté dans l'historique quand un message arrive, une pastille "Nouveaux messages" apparaît au lieu de te faire sauter en bas ; en revenant sur l'onglet Chat tu arrives toujours sur le dernier message, même après chargement des images.
- Bugs corrigés au passage : une barre vide s'affichait au-dessus du champ de saisie (l'aperçu d'image "caché" restait visible) ; la marge de 8 px par défaut du navigateur encadrait toute l'app.

Testé via Playwright (desktop + mobile) : envoi multi-lignes, modification, pastille nouveaux messages, retour sur l'onglet, aucune erreur JS.

**À déployer : uniquement `index.html`** (aucune règle Firestore à changer — le champ `authorPhotoURL` est déjà autorisé par la règle `globalChat` actuelle).

### Courbe d'équité (Profil), flèches de progression (Classement), anneaux de progression (Connaissances)

**Courbe d'équité — Profil**
- Nouvelle carte juste sous l'en-tête du Profil : l'équité du compte normal trade après trade, avec la valeur actuelle et la variation sur la période (7 j / 30 j / Tout).
- Construite depuis l'historique des trades clôturés, en partant du solde actuel et en remontant trade par trade — la courbe finit donc toujours sur le vrai chiffre, même si des trades anciens ont été retirés de l'historique (200 max) ou si le solde a bougé pour une autre raison (bonus quiz, ajustement admin). Commission d'ouverture comptée dans chaque trade. Courbe en escalier (l'équité ne change qu'à la clôture d'un trade), verte au-dessus du capital de départ (100 000 $), rouge en dessous ; dernier point = maintenant, positions ouvertes incluses.
- Survol (ou appui sur mobile) : ligne verticale + infobulle avec l'équité, la date et le trade (symbole, sens, résultat). Au clavier : flèches gauche/droite. "Voir les données" ouvre le tableau des 40 derniers points.
- Rien à stocker en plus : tout est calculé à partir des données déjà sauvegardées.

**Flèches de progression — Classement**
- À côté de chaque rang (tableau et podium) : ▲n / ▼n places gagnées ou perdues depuis lundi, "=" si inchangé. Calculé côté navigateur en reclassant les mêmes traders selon `weekStartEquity`, l'équité que la Cloud Function `weeklyLeaderboardReset` photographie chaque lundi — aucune donnée ni fonction nouvelle.

**Anneaux de progression — Connaissances**
- En haut de la liste des cours : 4 compteurs avec anneau (cours terminés, fiches lues, questions maîtrisées, sans-faute).
- Sur chaque cours : un anneau = part des questions du quiz maîtrisées (doré + ✓ quand le cours est terminé, c.-à-d. fiche lue ET toutes les questions maîtrisées), des pastilles "Fiche lue / Fiche à lire" et "x/y maîtrisées", et des boutons qui s'adaptent ("Lire la fiche" → "Relire", "Jouer" → "Continuer").
- "Fiche lue" = la fiche a été ouverte au moins une fois (déjà enregistré dans `connaissancesOpened`).

Testé via Playwright (desktop + mobile) : survol et changement de période de la courbe, flèches avec des classements de lundi différents, anneaux avec cours terminé / en cours / non commencé ; aucune erreur JS ; tests précédents (sauvegarde, création de compte, chat) toujours OK.

**À déployer : uniquement `index.html`.**

### Courbe d'équité — refaite (v2, plus "aesthetic")

Retour : la première version (escaliers, grille, aplat) n'était pas jolie. Nouvelle version :
- Courbe lissée (interpolation monotone : jamais de faux sommet ou faux creux entre deux trades), léger halo, dégradé qui s'estompe vers le bas au lieu d'un aplat.
- Une seule couleur selon le sens de la période : verte si tu finis au-dessus du début de la période, rouge sinon.
- Plus de grille ni d'axe chiffré : seuls le plus haut et le plus bas sont annotés, plus la ligne "Départ 100k" quand elle est dans le cadre. Le graphique va d'un bord à l'autre de la carte.
- Points espacés régulièrement trade par trade (une semaine sans trade ne crée plus un long plateau).
- Point final "live" qui pulse, tracé animé à l'affichage.
- En glissant le doigt / la souris, le grand chiffre en haut suit le point survolé (valeur + variation depuis le début de la période + date), et une petite étiquette indique le trade (symbole, sens, résultat).

**À déployer : uniquement `index.html`.**

### Terminal — retour à la version d'avant (après essai d'une version "compacte")

Une version plus compacte du Terminal a été essayée : lignes Marchés réduites, "Sessions de marché" déplacées en une ligne dans la barre du haut, graphique plus haut. Elle a été annulée parce que l'ancienne version plaisait plus. Le Terminal est donc revenu exactement comme avant : widget "Sessions de marché" affiché, lignes Marchés d'origine, graphique à sa hauteur d'origine.

Deux corrections trouvées pendant l'essai sont conservées, sans effet visuel sur la mise en page :
- **Bug corrigé (il existait déjà)** : la disposition des widgets (masqués ou déplacés) n'était jamais retrouvée après un rechargement. La vérification de la sauvegarde la rejetait à chaque fois, donc on revenait toujours à la disposition par défaut. Elle est maintenant bien conservée.
- Les prix max/min à droite du graphique interne ne sont plus coupés (ex. "$67,252.8" au lieu de "$67,252.85").
- Si quelqu'un a chargé la version compacte entre-temps, son widget "Sessions de marché" réapparaît automatiquement, une seule fois.

**À déployer : uniquement `index.html`.**

### Investissement — PEA + compte-titres, sans levier (nouvel onglet "Investir")

Un espace d'investissement long terme, séparé du compte de trading, dans la barre de gauche juste sous Terminal (sur mobile : Menu → Investir).

- **Mise de départ** : 100 000 $ de "liquidités à placer", ouvertes en un clic la première fois (écran d'intro qui explique PEA / CTO). On les verse ensuite librement sur deux enveloppes.
- **PEA** : uniquement des ETF éligibles (ETF S&P 500 et ETF Nasdaq-100 "éligibles PEA", synthétiques comme les vrais). Plafond de 150 000 $ de versements. Barre qui montre le temps restant avant les 5 ans. Avant 5 ans, on ne peut que **clôturer** le PEA (règle réelle) : il faut d'abord vendre toutes ses lignes, puis tout l'argent revient dans les liquidités.
- **Compte-titres (CTO)** : tout est accepté : ETF S&P 500 / Nasdaq-100 classiques, 10 actions US (Apple, Microsoft, Nvidia, Alphabet, Amazon, Meta, Tesla, Netflix, AMD, Eli Lilly), or / argent / pétrole (ETC), Bitcoin / Ethereum / Solana.
- **Réalisme** :
  - ordres au marché au dernier cours, sans levier ;
  - frais de 0,5 % par ordre, intégrés au PRU comme en vrai ;
  - parts entières (sauf crypto) ;
  - ordres acceptés **uniquement pendant les heures de Bourse** : Euronext 9h–17h30 pour les ETF et ETC, NYSE 15h30–22h (heure de Paris) pour les actions US, 24/7 pour la crypto. Les jours fériés ne sont pas gérés.
- **Fiscalité simulée ("Si tu retirais tout aujourd'hui")**, avec les taux 2026 (PFU à 31,4 % = 12,8 % d'impôt + 18,6 % de prélèvements sociaux) :
  - CTO : 31,4 % sur les plus-values réalisées de l'année + les latentes ;
  - PEA : 31,4 % avant 5 ans, 18,6 % après, avec l'économie obtenue en attendant les 5 ans.
  - L'impôt est affiché, jamais prélevé. Dividendes non simulés.
- **Classement** : nouvel onglet "Investissement" dans Classement, trié par performance depuis les 100 000 $, frais déduits, avant impôt.
- **2 nouveaux badges** : 🌱 Premier investissement, 🧺 Portefeuille diversifié (5 actifs différents).
- **Prix** :
  - les ETF, l'or, l'argent, le pétrole et la crypto reprennent les flux déjà utilisés par le Terminal. Les ETF suivent donc exactement le S&P 500 / Nasdaq-100, avec un prix par part réaliste.
  - Les actions US viennent de Hyperliquid (marchés "xyz" qui suivent le cours des vraies actions), en **une seule requête pour les 10**. Elle part toutes les 15 s quand l'onglet est ouvert, toutes les 60 s ailleurs si le portefeuille contient des actions US, et jamais sinon.
- **Données** :
  - tout est dans le document du trader : `invest` (enveloppes, lignes, historique), plus `investValue` / `investPerf` / `investLines` pour le classement ;
  - rien de nouveau côté Firebase (règles, index, Cloud Functions) ;
  - la valeur affichée dans le classement se met à jour quand le trader passe sur l'app ;
  - la réinitialisation admin d'un compte remet aussi l'espace investissement à zéro.

Testé via Playwright (desktop, mobile, thème clair) :
- versements, achats en PEA et en CTO, refus d'un actif non éligible au PEA, marché fermé puis ouvert (horloge simulée) ;
- ventes avec plus-value réalisée, refus de clôture du PEA tant qu'il reste des lignes ;
- sauvegarde et rechargement, classement ;
- aucune erreur JS, pas de débordement horizontal.

**À déployer : uniquement `index.html`.**

### Ticket d'ordre — champ "Prix limite" et message de levier restreint

- **"Prix limite" n'apparaît plus qu'en ordre Limite.** Le champ était déjà censé être masqué en ordre Marché, mais une règle de style de la refonte forçait son affichage.
- **Levier bloqué : un message explique pourquoi.** Cliquer sur un levier encore bloqué (x25 à x200 grisés) ne ramène plus le levier au maximum sans rien dire. Un encadré s'affiche :
  - le palier visé et le nombre de trades clôturés qui le débloque (ex. "x100 se débloque à 75 trades clôturés, tu en as 14, encore 61") ;
  - une barre de progression ;
  - toute l'échelle des paliers : x10 dès le début, x25 à 10 trades, x50 à 30, x100 à 75, x200 à 150.
  Sur le Challenge Prop Firm, le message rappelle le plafond fixe de x20. Le même encadré apparaît si on pousse le curseur de levier jusqu'au bout. Il disparaît après 9 s ou dès qu'on choisit un levier autorisé.

### Connaissances — images illustratives dans toutes les fiches (en cours de vérification)

- 23 images ajoutées dans les 7 autres fiches, sur le même principe que la fiche Order Flow. Elles sont hébergées ailleurs, avec source et licence indiquées sous chaque image.
  - Schémas Wikimedia Commons (licences libres) : anatomie d'une bougie, avalement haussier, marteau, courbe offre/demande, profondeur du carnet, taux de la Fed, courbe des taux, valeur d'un call, smile de volatilité, profils call/put.
  - Photos Unsplash.
  - Un graphique de drawdown QuantStats (Apache-2.0).
- ⚠️ Ces images n'ont pas pu être prévisualisées avant la mise en ligne. Une image introuvable est simplement masquée. À relire une fois en ligne.

**À déployer : uniquement `index.html`.**

### Essai gratuit EDB+ de 24 h (une fois par compte) — **nécessite de republier `firestore.rules`**

- **Où :** un bouton "✨ Essayer gratuitement 24 h" apparaît sous chaque "Découvrir EDB+" (toutes les pages verrouillées) et sur la page EDB+. Une fenêtre de confirmation explique ce qui se débloque et que l'essai ne sert qu'une fois.
- **Pendant l'essai :** tout ce qui est réservé à EDB+ est débloqué. La barre latérale affiche "Essai EDB+ · 23 h 12", la page EDB+ montre le temps restant et le bouton d'abonnement. À la fin des 24 h, tout se reverrouille automatiquement, même si la page est restée ouverte. La progression est gardée.
- **Ce qui ne change pas :** l'essai ne donne **pas** le badge 💎 EDB+ dans les classements et le chat, et ne touche pas au champ `edbPlus` géré par les admins.
- **Protection :** le début de l'essai est enregistré une seule fois avec l'heure du serveur, dans le champ `edbPlusTrialStartedAt` du document du trader. `firestore.rules` n'autorise ce champ que s'il était vide et qu'il vaut exactement l'heure du serveur. On ne peut donc ni relancer l'essai, ni l'antidater, ni le prolonger depuis la console du navigateur.
- **⚠️ À faire une fois :** Firebase console → Firestore Database → Règles → coller le nouveau `firestore.rules` → Publier. Sans ça, l'activation de l'essai est refusée et un message d'erreur s'affiche.

### Connaissances — les 7 fiches agrandies (toutes sauf Order Flow)

- Chaque fiche passe d'environ 400–700 mots à **1 500–1 800 mots**, sur 10 à 12 sections, au niveau de la fiche Order Flow. Tous les paragraphes d'origine sont gardés mot pour mot, car ils couvrent les questions des quiz.
- **Ajouts :**
  - des exemples chiffrés : taille de position, distance de liquidation avec la maintenance de 0,4 % du Terminal, espérance de gain, asymétrie des drawdowns, parité call-put, contango, funding, etc. ;
  - une section "Erreurs fréquentes de débutant" ;
  - une section "À retenir" en fin de fiche.
- **Nouvelles sections :**
  - Mix Général : levier en chiffres, drawdown, types d'ordres.
  - Price Action : supports et résistances, autres bougies, plan de trade.
  - Fondamental : calendrier économique, pétrole / or / géopolitique.
  - Offre & Demande : carnet d'ordres, spread / slippage, zones, déplacements des courbes.
  - Exécution : taille de position, marge / liquidation, frais.
  - Options : rappel des bases, vega / rho, spreads et straddle, parité en pratique, exercice anticipé.
  - Produits & Brokers : spot contre dérivés, actions / ETF / obligations, futures et roll, perpétuels, frais, régulation AMF / ESMA, arnaques.
- **9 images ajoutées** (schémas Wikimedia Commons) : doji, étoile filante, inflation US, prix du Brent, déplacements de l'offre et de la demande, put vendu, call vendu, contango. Comme les précédentes, elles n'ont pas pu être prévisualisées ; une image introuvable est masquée.

**À déployer : `index.html` + republier `firestore.rules`.**

### Challenge Prop Firm — page pleine largeur, redessinée

- La page occupe maintenant toute la largeur de l'écran, jusqu'à 1 480 px, au lieu d'une carte étroite.
- **Sans challenge en cours :**
  - un grand bandeau "Prouve que tu sais gérer un compte financé", avec les règles en pastilles et une courbe d'équité décorative (objectif +10 %, départ, perte max −10 %) ;
  - le parcours en 3 étapes : Challenge → Vérification → Compte financé ;
  - le tableau de comparaison est remplacé par **6 cartes de compte**. Elles affichent les objectifs et les limites **en dollars** pour chaque taille (ex. 25 000 $ : +2 500 $, puis +1 375 $, −1 250 $ par jour, −2 500 $ au total). La carte 25 000 $ est mise en avant ("Populaire"). La carte 200 000 $ porte le badge Concours EDB+ et le nombre d'ouvertures restantes ;
  - un bloc "Les règles, en clair".
- **Challenge en cours :**
  - un tableau de bord avec l'étape actuelle, l'équité et le PnL ;
  - le parcours avec l'étape en cours surlignée ;
  - 3 jauges : objectif, perte du jour, perte totale. Elles passent au rouge à partir de 70 % de la limite utilisée ;
  - un bouton "Trader ce compte →", qui bascule sur le compte prop firm et ouvre le Terminal ;
  - la chronologie et les trades côte à côte.
- L'ancienne photo de fond n'est plus utilisée dans le bandeau, car on y voyait le logo d'une vraie prop firm.
- Testé sur desktop 1440 et 1920 et sur mobile : aucune erreur, pas de débordement.

**À déployer : uniquement `index.html`.**

### Investissement — actions européennes, ETF CAC 40 / MSCI World et ordres en % du patrimoine — **nécessite de déployer les Cloud Functions et de republier `firestore.rules`**

**Nouveaux actifs (tous éligibles au PEA, et achetables aussi en CTO) :**
- **ETF :** CAC 40 (CAC), MSCI World (CW8), Stoxx Europe 600 (MEUD), Marchés émergents PEA (PAEEM).
- **Actions Europe** (nouveau filtre "Actions Europe") : LVMH, Hermès, L'Oréal, TotalEnergies, Airbus, Safran, Orange, BNP Paribas, Société Générale, Sanofi, Schneider Electric, Air Liquide, Danone, Kering, Capgemini, Dassault Systèmes, ASML (Amsterdam), SAP et Siemens (Francfort).
- **Cotation :** en euros. Le prix affiché est "612,50 € · ≈ $664.75", et la valeur du portefeuille est convertie en $ au taux EUR/USD en direct (le risque de change est donc réel). Les ordres ne passent que de 9h à 17h30.

**D'où viennent les cours :**
- Aucun flux gratuit n'est lisible directement depuis le navigateur pour ces titres. Une nouvelle Cloud Function, **`euQuotesRefresh`**, les récupère donc côté serveur toutes les 5 minutes pendant la séance (source : Yahoo Finance) et les écrit dans **un seul document** Firestore, `marketData/euQuotes`.
- Le navigateur n'écoute ce document que sur l'onglet Investir, ou si le portefeuille contient ces titres. Cela coûte environ 1 lecture par mise à jour et par personne connectée, soit quelques milliers de lectures par mois : négligeable.
- **Sécurité :** si le cours n'a pas été mis à jour depuis plus de 20 min, l'ordre est bloqué, pour éviter de trader sur un prix périmé.

**Ordres en % du patrimoine :**
- **À l'achat :** boutons 2 / 5 / 10 / 20 / 50 % **du patrimoine total** (liquidités + PEA + CTO).
- **À la vente :** boutons 25 / 50 / 75 / 100 % **de la ligne**.
- **Récapitulatif :** il affiche le poids de l'ordre ("8,6 % du patrimoine") et le poids de la ligne après l'ordre (avant → après). Au-delà de 25 % sur une seule ligne, un avertissement sur la concentration s'affiche.
- **Portefeuille :** chaque ligne affiche aussi son poids en % du patrimoine.

**⚠️ À faire une fois :**
1. Depuis le dossier du projet : `firebase deploy --only functions`. Cela déploie `euQuotesRefresh` à côté des fonctions existantes. Le premier remplissage se fait dans les 5 minutes, même un week-end.
2. Firebase console → Firestore → Règles : coller le nouveau `firestore.rules` (ajout de `marketData`, lecture seule), puis Publier.
3. Vérifier dans Firestore que le document `marketData/euQuotes` apparaît avec ~23 cours (`okCount`). Dans l'onglet Investir → filtre "Actions Europe", les prix s'affichent alors en €.

**Limite :** Yahoo Finance est une source gratuite non officielle. Si elle bloque un jour les serveurs de Google, les prix européens afficheront "—" et les ordres sur ces titres seront refusés, sans rien casser d'autre. Il faudrait alors changer de source.

**À déployer : `index.html` + `functions/index.js` (deploy) + `firestore.rules` (publier).**

### Cloud Functions passées à Node.js 22

`functions/package.json` passe de `"node": "20"` à `"node": "22"`, car Google arrête le runtime Node 20 le 30 octobre 2026. Déployé le 28/09/2026 depuis le dossier `paper-tape-deploy`. Les 3 fonctions (paperTapeMark, weeklyLeaderboardReset, euQuotesRefresh) tournent maintenant en Node 22. L'avertissement "outdated version of firebase-functions" peut être ignoré pour l'instant : la mise à jour apporte des changements incompatibles, à traiter à part.

### Cours européens v2 — Yahoo bloqué depuis les serveurs Google

Premier déploiement : les journaux affichaient `euQuotesRefresh: no quote fetched`. Yahoo refuse les requêtes qui viennent des serveurs de Google. La fonction essaie maintenant 3 sources dans l'ordre, et chaque passage journalise le résultat de chacune (code HTTP, nombre de cours par source) :
1. Yahoo "quote" groupé : une seule requête pour tous les titres, avec le cookie et le "crumb" que Yahoo exige.
2. Yahoo "chart", titre par titre. La fonction abandonne cette source après 3 échecs.
3. La page publique Google Finance du titre, d'où elle lit le prix (`data-last-price`).

Si une source ne donne pas la clôture de la veille, la variation du jour est recalculée à partir du dernier prix enregistré la veille. Dans Firestore, le champ `sources` indique combien de cours viennent de chaque source.

**À redéployer :** `functions/index.js`.

### Cours européens v3 — source Tradegate

Les journaux de la v2 montraient `0/23 quotes | yahooBatch crumb 429 ; yahooChart … 429 ; google … no price` : Yahoo et Google refusent tous deux les serveurs Google.

La source principale est désormais **Tradegate Exchange** (Berlin). Chaque titre y a un petit JSON public par code ISIN : dernier prix, clôture de la veille, variation. Les titres y sont cotés en euros, en continu, à des prix alignés sur Euronext et Xetra. J'ai vérifié à la main les ISIN de LVMH, Hermès, Airbus, Safran, Sanofi, Société Générale, Kering, Capgemini, Dassault Systèmes et des 4 ETF : tous renvoient un prix. Yahoo reste en secours, titre par titre.

Journal attendu : `euQuotesRefresh: 23/23 quotes {"tradegate":23}`.

**À redéployer :** `functions/index.js`.

### Ressources — nouveau lien MMT et nouvelle page

Le lien de la carte **MMT Terminal** pointe désormais vers `https://app.mmt.gg/w/Zpb32fbTYe2mz89K`.

La page Ressources a été refaite sur le même modèle que la page Challenge :
- un bandeau d'en-tête pleine largeur, avec un aperçu des outils ;
- des filtres par catégorie (Tout, Order flow, Data & graphiques, Argent réel) ;
- le layout MMT d'EDB mis en avant dans une grande carte « à la une », avec un mode d'emploi en 3 étapes ;
- une section par catégorie, avec des cartes plus grandes et le nom du site affiché ;
- un seul avertissement « argent réel » en tête de la section concernée, au lieu d'un par carte.

La page reste réservée à EDB+ et ne fait aucune lecture Firestore.

**À mettre en ligne :** `index.html` uniquement (rien à redéployer côté Firebase).

### Widget Compte — plus de débordement quand on le rétrécit

Quand on rétrécissait la colonne de droite, les montants du widget Compte dépassaient du cadre. Le widget s'adapte maintenant à sa largeur :
- large : grille de 2 × 2 ;
- moyen : une ligne par valeur, libellé à gauche et montant à droite ;
- très étroit : libellé au-dessus du montant.

Le titre affiche « Compte » suivi d'une étiquette « Normal » ou « Prop Firm », au lieu de « Compte — Normal » coupé sur deux lignes. Le widget Performance profite du même correctif.

**À mettre en ligne :** `index.html` uniquement.

### Ressources — images en haute définition et Interactive Brokers

Les aperçus de la page Ressources étaient des images de 640 px agrandies, d'où le flou. Ils sont maintenant générés à partir des captures d'origine :
- 960 px de large pour les cartes ;
- 1 280 px pour Velo et Godel, qui servent aussi dans le bandeau ;
- 1 800 px pour la grande carte MMT, avec le cadre gris de la capture retiré.

Nouvelle carte **Interactive Brokers** (catégorie Argent réel). Sa photo vient de Wikimedia Commons ; le crédit est affiché en bas de la page. Si la photo ne charge pas, la carte affiche un visuel de remplacement (« IB »).

### Terminal — nouveau système de redimensionnement des widgets

Tout le redimensionnement a été refait. Voici les défauts de l'ancien système que ça corrige.
- **Poignée du haut refaite.** L'ancienne faisait passer le widget par-dessus celui du dessus (marge négative), et les décalages s'accumulaient d'une visite à l'autre. L'ancien réglage enregistré est effacé automatiquement. La nouvelle version est décrite plus bas.
- **Défilement.** Quand un widget avait une hauteur fixe, toute la carte défilait, en-tête et poignée compris. Désormais seul le contenu défile ; l'en-tête et la poignée restent visibles.
- **Poignées gauche/droite supprimées.** Chaque widget avait ses propres poignées, qui faisaient doublon avec les séparateurs de colonnes. Il n'en reste qu'un : toute la gouttière entre deux colonnes est saisissable.
- **Graphique préservé.** Le graphique garde toujours au moins 420 px de large, même sur un petit écran avec des colonnes larges enregistrées.
- **Plus de décalage de 14 px.** Un widget déplacé en haut d'une colonne gardait sa marge, et les colonnes n'étaient plus alignées.
- **Plus de déplacement au simple clic.** Un clic dans l'en-tête « soulevait » le widget. Le déplacement ne démarre plus qu'après 5 px de mouvement.
- **Widgets libres toujours visibles.** Un widget libre (📌) pouvait sortir de l'écran ; il est maintenant toujours ramené dans la zone visible, et la page s'allonge pour le contenir.
- **Graphique interne net.** Il était une image fixe de 640 × 220 étirée ; il se redessine désormais à sa vraie taille, et remplit le widget quand on l'agrandit.
- **TradingView ne bloque plus.** Pendant un glissement, le graphique TradingView ne « vole » plus la souris.

Utilisation :
- bord bas d'un widget : hauteur ;
- bord droit et coin : largeur, uniquement pour un widget libre ;
- double-clic sur une poignée : taille automatique ;
- flèches du clavier sur une poignée : ±10 px (Maj : ±40 px) ;
- près du haut ou du bas de l'écran, la page défile toute seule pendant le glissement ;
- une petite étiquette affiche la taille pendant le réglage.

Sur mobile, les poignées sont masquées et les hauteurs enregistrées sont ignorées.

**À mettre en ligne :** `index.html` uniquement.

### Terminal — étirer un widget vers le haut

Chaque widget a de nouveau une poignée en haut, en plus de celle du bas. Tirer le bord haut vers le haut agrandit le widget, et le bord bas reste en place.
- **Widget docké :** la page défile au fur et à mesure, pour que tout ce qui est au-dessus remonte. Il n'y a plus de marge négative, donc plus aucun chevauchement.
- **Widget libre :** sa position remonte réellement, sans jamais dépasser le haut du terminal.

Au clavier, sur la poignée du haut, ↑ agrandit et ↓ réduit. Un double-clic remet la hauteur automatique.

Correctif associé : les poignées d'un widget docké passaient au-dessus d'un widget libre posé par-dessus, et « volaient » ses clics. Elles restent maintenant dessous.

### Ressources — correction Interactive Brokers

Interactive Brokers propose bien un PEA, depuis novembre 2024, pour les résidents fiscaux français : commissions dès 0,05 %, sans frais d'ouverture, de garde ni de transfert. La description de la carte a été corrigée.

**À mettre en ligne :** `index.html` uniquement.

### Connaissances & Quiz — nouvelle mise en page

Contenu inchangé : seule la présentation a été refaite.

**Accueil**
- Page pleine largeur, avec un bandeau en tête :
  - à gauche, un bouton « prochaine étape » (reprendre un quiz en pause, sinon le premier cours pas terminé) ;
  - à droite, la progression globale (anneau + 4 barres).
- Filtres : Tous / À commencer / En cours / Terminés.
- Cartes plus grandes : numéro du cours, statut, temps de lecture estimé, étapes « Fiche → Quiz » avec barre de progression.

**Lecture d'un cours**
- Fil d'Ariane et en-tête avec l'image du cours, le temps de lecture et le nombre de questions.
- À gauche, un sommaire collant qui surligne la section en cours de lecture ; à droite, un encart « Quiz de ce cours » et « Cours suivant ».
- Le texte est aligné à gauche dans une colonne de lecture confortable (au lieu d'être centré dans une carte étroite) : sections numérotées, texte plus grand et plus aéré, premier paragraphe de chaque section mis en avant.
- Barre de progression de lecture en haut de l'écran.
- En fin de cours, un appel au quiz et des boutons Cours précédent / Cours suivant.

**Quiz**
- Écran d'accueil du quiz : règles en 3 tuiles, et un panneau « Ta progression » (questions maîtrisées, score, essais, valeur d'une question au prochain essai).
- Questions :
  - une pastille par question (verte si réussie, rouge si ratée) ;
  - lettres A–D sur les réponses, et correction encadrée en vert ou en rouge avec le gain ;
  - raccourcis clavier : A–D ou 1–4 pour répondre, Entrée pour continuer.
- Écran de score : anneau de résultat, message selon le score, 3 tuiles, et une liste « À revoir » qui reprend les questions ratées avec la bonne réponse et l'explication.

**Mobile**
- Tout s'empile.
- Le sommaire devient un menu repliable.

**À mettre en ligne :** `index.html` uniquement.

### Terminal — la molette fait défiler la page, même au-dessus d'un widget

Avant, avec le curseur sur un widget, la molette faisait défiler le widget, ou zoomait le graphique, mais pas la page. Une fois le widget en bout de course, impossible de remonter ou de descendre. Nouvelle règle, comme sur Google Maps :

- **Par défaut** : la molette fait défiler la page, quel que soit le widget sous le curseur.
- **Après un clic dans un widget** : il s'active (léger liseré orange), et la molette défile alors son contenu, ou zoome le graphique interne. Il se désactive dès que le curseur en sort.
- **Petit rappel** : il s'affiche au besoin, par exemple « Clique dans le widget pour faire défiler son contenu ».
- **Graphique TradingView et calendrier économique** : ce sont des iframes, que la page ne peut pas écouter. Un voile transparent les recouvre : la molette fait défiler la page, et un clic retire le voile pour utiliser le graphique. Le voile revient dès que le curseur quitte le graphique.
- **Écrans tactiles** : aucun changement.

**À mettre en ligne :** `index.html` uniquement.

### Pages verrouillées EDB+ — version marketing

Chaque page réservée aux membres (Connaissances, Actus, Challenge, Trades EDB+, Ressources, Concours, thèmes) affiche maintenant une vraie page de vente, pleine largeur :

1. **Bandeau d'accroche.** Chaque fonctionnalité a son titre et son sous-titre (par exemple « Deviens incollable sur les marchés », « Passe une évaluation prop firm, sans risquer un euro »). En dessous, deux boutons : « Essayer gratuitement 24 h » (mis en avant tant que l'essai est disponible) et « Devenir membre · 25 €/an ». À droite, un aperçu flouté de ce qui est verrouillé, avec un cadenas.
2. **Chiffres clés.** 7 fonctionnalités, 8 cours et 100 questions (calculés automatiquement), 100 000 $ de prop firm à gagner, 2,08 € par mois.
3. **« Une seule adhésion, tout EDB+ ».** Une grille de toutes les fonctionnalités, avec celle de la page marquée « Tu es ici ».
4. **Tableau Gratuit / EDB+ et carte de prix.** Le tableau compare ligne par ligne ce que donne chaque formule. La carte affiche 25 € par an et les principaux avantages, avec les deux boutons.
5. **Questions fréquentes.** Paiement (Wero ou virement), fonctionnement de l'essai, conservation de la progression.

Une fois l'essai utilisé, le bouton d'essai disparaît et un message l'indique. L'image de la page Challenge, qui porte le logo d'une vraie prop firm, n'est plus utilisée sur cette page.

**À mettre en ligne :** `index.html` uniquement.

### Page EDB+, page News et logo Interactive Brokers

**Page EDB+ (« Devenir membre ») refaite en page de vente**, avec des photos Unsplash (licence libre, crédits en bas de page) :
1. **Bandeau plein écran :** photo de trader, accroche « Trade comme un pro, avant de risquer un euro. », boutons Essai 24 h / Devenir membre, 3 garanties, et 3 cartes flottantes (Challenge, Concours 100 000 $, Sans-faute).
2. **Chiffres clés.**
3. **4 blocs photo + texte en alternance :** Challenge prop firm, Concours EDB+, Connaissances & Quiz, Trades EDB+ & actus. Chaque bloc a 3 points forts et une mini-carte superposée.
4. **« Et aussi » :** thèmes, widgets pro, ressources.
5. **Tarifs :** carte Gratuit (0 €) face à la carte EDB+ (25 €/an, « Recommandé »).
6. **« Membre en 3 étapes »**, puis une FAQ.
7. **Bandeau final** avec appel à l'action.

L'ancienne photo du challenge, qui montrait le logo FTMO, n'est plus utilisée. Les pages verrouillées utilisent aussi la nouvelle photo pour le Challenge.

Les états « Essai en cours », « Demande envoyée » (avec les 3 étapes, dont la 1re cochée) et « Membre » ont leur propre bandeau. Les membres ont en plus des raccourcis vers chaque page EDB+.

**Page News refaite façon magazine :**
- en-tête « En direct » avec l'heure de mise à jour ;
- filtres par catégorie et par source, et une recherche ;
- un article « À la une » en grand avec image et résumé, puis 2 articles secondaires et une grille d'articles avec vignettes ;
- à droite, un « Fil en direct » chronologique, groupé par jour.

Les images et les résumés viennent des flux RSS : vignette de l'article, sinon première image du texte. Sans image, un visuel de remplacement s'affiche.

**Ressources :** la carte Interactive Brokers affiche le logo officiel, fourni par l'EDB, sur fond blanc.

**À mettre en ligne :** `index.html` uniquement.

### Chat façon Discord, conditions d'utilisation, texte de l'essai

**Chat**
- **Nouvelle mise en page à trois colonnes**, comme une messagerie :
  - à gauche, le « serveur » École de la Bourse avec ses salons (#général, #setups-et-analyses, #résultats, #actus-marchés, #entraide) et ton profil en bas ;
  - au centre, la conversation ;
  - à droite, la liste des membres par rôle (Bureau EDB, Membres EDB+, Membres), avec une pastille verte pour ceux qui ont écrit dans les 15 dernières minutes.
- **Messages alignés à gauche** avec avatar, pseudo coloré selon le rôle, étiquette BUREAU ou EDB+ et heure. Les messages qui se suivent sont regroupés. Au survol, une barre d'outils propose 👍, modifier et supprimer. Un message qui te mentionne est surligné en doré.
- **Retours à la ligne et raccourcis.** Un message d'accueil ouvre chaque salon. Un point ou un compteur @ signale les messages non lus. Pendant une modification, Échap annule et Entrée enregistre.
- **Stockage des salons.** Le salon est un simple champ `channel` sur chaque message de `globalChat` : même collection et même écouteur, donc aucune lecture Firestore en plus, et les règles ne changent pas. Les anciens messages vont dans #général, les cartes PnL dans #résultats.
- **Mobile.** Les salons deviennent une rangée de pastilles, et les membres s'ouvrent avec le bouton 👤.

**Conditions d'utilisation (avant la connexion)**
- Une case à cocher est obligatoire avant « Continuer avec Google », « Se connecter » et « Créer un compte ». Le lien ouvre le texte complet, avec un bouton « J'ai lu et j'accepte ».
- Le texte couvre : objet pédagogique et argent fictif ; l'EDB n'est pas conseiller en investissement ni agréée AMF ; aucune incitation à trader en argent réel ; risques du levier et des cryptos ; les performances passées ne préjugent pas des performances futures ; sites tiers et responsabilité de l'élève pour tout argent réel (avec le conseil de vérifier les listes de l'AMF) ; limitation de responsabilité ; concours ; règles du chat ; données personnelles.
- L'acceptation est enregistrée sur le compte : `termsAcceptedAt` (heure du serveur) et `termsVersion`. Pour une nouvelle version du texte, il suffit de changer `TERMS_VERSION`. Les règles Firestore actuelles autorisent déjà ces champs : rien à redéployer.
- Le texte est aussi accessible en bas des pages Ressources et EDB+.

**Essai gratuit** : « une seule fois par compte » devient « valable une seule fois » partout.

**À mettre en ligne :** `index.html` uniquement.

### Connexion épurée, cartes Positions, classement Prop Firm

**Page de connexion**
- La case à cocher ne dit plus que « J'ai lu et j'accepte les conditions d'utilisation et l'avertissement sur les risques ». Le détail reste dans le lien.
- La phrase « Connecte-toi — ton compte est créé automatiquement… » est supprimée.

**Widget Positions ouvertes rétréci**
- Les cartes s'adaptent à la largeur du widget :
  - large : 3 colonnes de valeurs ;
  - moyen : boutons en icônes (🎯 ⚖️ ✂️ 📤, avec info-bulle), « Fermer » sur toute la largeur, et 2 colonnes de valeurs ;
  - très étroit : une ligne par valeur.
- Plus rien ne dépasse. « Commission payée » devient « Frais ».

**Classement Prop Firm**
- **Un challenge en échec sort du classement.** Son équité flottante (position jamais coupée après le breach) ne compte plus.
- **Un compte financé reste acquis.** C'est vrai même s'il a été abandonné ensuite pour tenter un autre challenge.
- **Ordre du classement :** nombre de comptes financés obtenus, puis performance (%) du challenge en cours.
- **Nouvelles colonnes :** « Comptes financés » (🏆 nombre + tailles) et « Challenge en cours » (taille + étape, ou « Aucun en cours »).
- **Technique :** le classement lit le nouveau champ `propRank`, écrit à chaque sauvegarde du compte et supprimé quand le trader n'a ni challenge actif ni compte financé. Un trader apparaît donc au classement dès sa prochaine connexion. La réinitialisation admin efface aussi `propRank`. Rien à changer dans les règles Firestore.

**Ressources :** la description d'OpenMarket ne dit plus « dans le même esprit que les autres ci-dessus ».

**À mettre en ligne :** `index.html` uniquement.

### Ressources — ajout de TapeSurf

Nouvelle carte **TapeSurf** dans « Terminaux order flow ». Elle mène au dashboard partagé par l'EDB (`tapesurf.com/app?dashboard=ctknFPj3yQjCYRDj5B18`), avec une capture de ce dashboard : heatmap du carnet d'ordres avec footprint et VPVR, carnets agrégés, flux des gros trades.

**À mettre en ligne :** `index.html` uniquement.

### Application installable (PWA)

Paper Tape peut maintenant s'installer sur l'écran d'accueil d'un téléphone (et sur ordinateur via Chrome/Edge). Elle s'ouvre alors en plein écran, sans barre d'adresse, avec l'icône Paper Tape.

**Comment les élèves l'installent**
- **Android / Chrome / Edge :** un bouton **« Installer »** apparaît dans la barre latérale (dans le menu sur mobile) dès que le navigateur le permet. Un clic suffit.
- **iPhone / iPad :** Apple ne permet pas de bouton d'installation. Au bout de 20 s, un bandeau propose l'installation (masqué 14 jours après fermeture). Le bouton ouvre les étapes : Safari → Partager → « Sur l'écran d'accueil » → Ajouter.
- Dans l'app installée, le bouton et le bandeau disparaissent.
- **Raccourcis :** un appui long sur l'icône propose Terminal, Classement et Chat.

**Fichiers**
- `manifest.webmanifest` : nom, couleurs, icônes et raccourcis de l'app.
- `sw.js` : service worker. La page est toujours chargée depuis le réseau (jamais de vieille version servie). La copie en cache ne sert que hors ligne. Les icônes sont mises en cache. Firebase, Binance, TradingView et les polices ne sont pas touchés.
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` : icônes de l'app, tirées du logo sur fond sombre.
- `apple-touch-icon.png` : remplacée par la même icône sur fond sombre (l'ancienne, transparente, apparaissait sur fond noir sur iPhone).

**À savoir**
- Le service worker ne fonctionne qu'en **https**, ce qui est le cas sur GitHub Pages. En ouvrant `index.html` en local (file://), rien ne s'active et rien ne casse.
- Si un jour une ancienne version semble rester affichée dans l'app installée, change la valeur `CACHE_VERSION` en haut de `sw.js` et remets-le en ligne.

**À mettre en ligne (tous à la racine du dépôt, à côté de `index.html`) :** `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`.

### News — géopolitique et économie

- **Deux nouvelles catégories** dans chaque langue, avec leur filtre et leur couleur : « Géopolitique » (violet) et « Économie » (vert d'eau).
  - En anglais : BBC World et BBC Business.
  - En français : Le Monde International et Le Monde Économie.
- **Moins de crypto :** la crypto passe de 2 sources sur 3 à 2 sur 5 dans chaque langue. Le fil garde jusqu'à 60 articles au lieu de 40, pour qu'aucune source ne soit coupée.
- Le bouton « 🌍 International » devient **« 🇬🇧 En anglais »**, à côté de « 🇫🇷 En français ».
- rss2json (gratuit) limite le nombre de *nouveaux* flux convertis en peu de temps. Si une source apparaît vide juste après la mise en ligne, elle revient à la prochaine actualisation automatique (toutes les 5 min).

**À mettre en ligne :** `index.html` uniquement.

### Concours EDB+ — nouvelle page (v3)

Nouvelle page Concours pour les membres EDB+, dans le même style que la page EDB+ (grandes sections photo arrondies, gros titres, apparition au scroll), sans grille de petites cartes. La page verrouillée des non-membres ne change pas.

- **Bandeau photo :** « Gagne une vraie prop firm à 100 000 $. » (ou 400 €), bouton « Lancer mon Challenge 200k ». Le bouton devient « Continuer mon passage » quand un 200k est ouvert : il bascule alors sur le compte prop dans le Terminal.
- **En bas du bandeau :** la série en direct (x/5), une barre en 5 segments jusqu'au trophée, les tentatives restantes (x/30), et une ligne d'état. Pendant un passage, cette ligne affiche l'étape, le % de l'objectif et les trades qualifiés x/5.
- **« Comment ça marche » :** 3 étapes en colonnes, sans encadré.
- **« Ce que tu gagnes » :** 100 000 $ en très grand sur photo, puis « ou 400 € ».
- **Règlement :** sur photo, avec la mention « simulation, aucun argent réel ».
- Les règles et les compteurs du concours ne changent pas.

**À mettre en ligne :** `index.html` uniquement.

### Concours EDB+ — nouvelles photos

Les trois photos Pexels de la page Concours sont remplacées par des photos Unsplash (licence libre, chargées depuis `images.unsplash.com`) :
- **Bandeau :** trader de nuit devant ses écrans, lumière chaude (Oğuzhan Akdoğan). La même photo sert aussi à la page verrouillée du Concours pour les non-membres.
- **« Ce que tu gagnes » :** lingots d'or sur fond noir (Scottsdale Mint).
- **Règlement :** graphique en chandeliers sur fond sombre (Aedrian Salazar).

**À mettre en ligne :** `index.html` uniquement.

### EDB+ — images manquantes (Connaissances, Trades EDB+, Ressources)

Les tuiles « Connaissances & Quiz », « Trades EDB+ » et « Ressources trading » des pages EDB+ verrouillées n'avaient pas d'image. Elles pointaient vers des fichiers locaux (`quiz-hero.jpg`, `tradesedb-hero.png`, `resources-hero.png`) absents du dépôt. Elles utilisent maintenant des photos Unsplash, chargées en ligne :
- **Connaissances & Quiz :** bibliothèque (Susan Q Yin).
- **Trades EDB+ :** graphique en chandeliers haussier (Arturo Añez).
- **Ressources trading :** bureau de trader avec écrans, tablette et téléphone (Jakub Żerdzicki).

Ces photos servent aussi d'aperçu dans le bandeau des pages verrouillées correspondantes.

**À mettre en ligne :** `index.html` uniquement.

### Trades EDB+ — nouvelle mise en page

Nouvelle page Trades EDB+ pour les membres. La page verrouillée ne change pas, ni les données : mêmes collections `edbTrades` / `edbAnalyses`, et même formulaire de publication côté admin.

- **En-tête :** même style que la page News. Chiffres en direct : nombre de trades, % de trades gagnants (dès 3 trades avec résultat), nombre d'analyses, date du dernier post. Onglets « Trades » / « Analyses » avec compteurs.
- **Trade swing de la semaine :** carte mise en avant avec un bandeau doré et « En cours » tant qu'il est ouvert.
- **Cartes de trade :** texte à gauche, captures à droite (une grande, les autres en vignettes, clic pour voir en plein écran).
  - Liseré vert pour un long, rouge pour un short.
  - Niveaux Entrée / Stop / Objectif / Sortie en pastilles.
  - Auteur avec avatar, réaction 👍.
- **Résultat affiché automatiquement :** % si un prix de sortie est saisi, sinon le R écrit dans le commentaire (« +4.5RR » → « +4,5 R »).
- **Filtres :** Tous / Long / Short, et par actif dès qu'il y en a plusieurs.
- Sur mobile, les captures passent sous le texte.

**À mettre en ligne :** `index.html` uniquement.

**Ajout — fond graphique des cartes :** chaque carte de trade affiche en fond, sous le texte, un petit graphique en bougies qui monte (vert) pour un long et qui descend (rouge) pour un short. Il est plus visible au survol. Le dessin est généré automatiquement et reste le même pour un même trade. Aucune image à ajouter.

**Ajout — captures de même taille :** les captures ne sont plus « une grande + des vignettes ». Elles s'affichent toutes à la même taille, côte à côte sous le texte : jusqu'à 3 par ligne sur ordinateur, 2 sur mobile, clic pour voir en plein écran. Une capture seule s'affiche en format 16:9, sur 760 px de large maximum. Le fond graphique (hausse/baisse) est passé derrière le texte, en haut de la carte.

### Graphique TradingView — changement de symbole bloqué

Dans le graphique TradingView du Terminal, la recherche de symbole est désactivée (`allow_symbol_change: false`). Avant, un élève pouvait afficher EURUSD dans le graphique pendant que ses ordres partaient sur l'actif choisi dans Marchés. Le graphique suit maintenant toujours l'actif sélectionné dans Marchés : pour changer d'actif, on passe par le widget Marchés. Intervalles, indicateurs et outils de dessin restent disponibles.

**À mettre en ligne :** `index.html` uniquement.

### Concours EDB+ — version sobre

Le doré de la page Concours (membres) est retiré au profit d'accents neutres, pour un rendu plus professionnel :
- badge « Concours EDB+ » en contour discret, sans emoji ;
- titre en blanc, un peu plus petit ;
- bouton principal blanc cassé au lieu de doré ;
- barre de série en blanc ;
- « 100 000 $ » en blanc sans effet brillant ;
- numéros et petits titres en gris ;
- plus de halo ni de bordure dorés.

La mise en page, les photos et le fonctionnement ne changent pas.

**À mettre en ligne :** `index.html` uniquement.

### Concours EDB+ — nouvelle version (v4, sobre)

Nouvelle page Concours pour les membres EDB+, plus sobre. Elle remplace la version à grandes photos et la version « sans doré » d'avant. La page des non-membres, les règles et les compteurs ne changent pas.

- **Bandeau :** fond sombre avec la photo en noir et blanc très atténuée.
  - Titre « Cinq challenges 200k. D'affilée. » et bouton orange (couleur du site). Le bouton devient « Continuer mon passage » quand un 200k est ouvert.
  - Lien « Lire le règlement → ».
  - Trois chiffres séparés par de fins traits : série x/5, tentatives restantes x/30, passage en cours (étape et %).
- **Carte « compte financé » :** façon carte bancaire, légèrement inclinée, avec le logo, « Compte prop firm $100,000 », « ou 400 € » et une petite courbe. La pastille passe de « À gagner » à « Débloqué » une fois la série réussie.
- **« La série » :** frise des 5 passages jusqu'à la récompense (orange = validé, vert = en cours), avec une phrase d'état.
- **« Les conditions » :** tableau propre (palier, objectifs, pertes max, levier, trades qualifiés, série, ouvertures), suivi de 3 remarques.

**À mettre en ligne :** `index.html` uniquement.

**Ajout — conditions du Concours :** le tableau d'une seule colonne est remplacé par 3 blocs côte à côte (empilés sur mobile).
- **01 Objectifs :** +10 % et +5 % en vert.
- **02 Limites de risque :** −5 %, −10 % en rouge, et x20.
- **03 Pour le concours :** palier, trades qualifiés, série, ouvertures.

Chaque bloc a une petite note explicative en bas. Les 3 remarques sont regroupées dans un encadré « info » en dessous.

### Panneau admin simplifié + reset Investissement

**Nouvelle organisation :** au lieu de 5 grands blocs empilés, le panneau admin a un en-tête et 4 onglets.
- **En-tête :** chiffres clés (traders, membres EDB+, demandes en attente, retours) et un bouton « Tout actualiser ».
- **👥 Traders :**
  - recherche par pseudo ou email ;
  - filtres Tous / EDB+ / Demandes / Admins ;
  - tableau allégé : trader (pseudo + email), équité, dernière activité, temps passé, statut (Admin, EDB+, Demande EDB+, Challenge) ;
  - un seul bouton « Gérer » par ligne au lieu de 8 boutons.
- **« Gérer » :** ouvre la fiche du trader avec ses actions rangées par thème.
  - Accès : EDB+, admin.
  - Compte : ajuster le solde, badges.
  - Réinitialiser : Quiz, **Investissement**, Tout le compte.
  - Danger : supprimer.
  - Le détail complet du compte s'affiche en dessous.
- **💬 Demandes EDB+ :** les discussions EDB+, avec un compteur de demandes en attente sur l'onglet.
- **📈 Publier :** « Publier un trade » / « Publier une analyse », les mêmes formulaires qu'avant.
- **🐞 Retours :** bugs et idées, avec leur nombre sur l'onglet.

**Reset Investissement (nouveau) :** remet à zéro uniquement l'espace Investir (PEA + CTO).
- Effacés : portefeuilles, historique et place au classement Investissement (champs `invest`, `investValue`, `investPerf`, `investLines` supprimés).
- Non touchés : le compte de trading, le challenge et les quiz.
- Si le trader est connecté à ce moment-là, il doit recharger la page (même règle que les autres resets).
- Aucune règle Firestore à changer.

**À mettre en ligne :** `index.html` uniquement.

### Positions ouvertes — nouvelle carte + x200 pour les admins

**Carte de position :**
- **En-tête :** actif, sens, mode et levier à gauche ; PnL (montant + %) bien visible à droite, en vert ou rouge.
- **Liseré à gauche :** vert pour un long, rouge pour un short.
- **Actions :** une barre d'outils propre avec de vraies icônes au lieu des emojis 🎯 ⚖️ ✂️ 📤.
  - Outils : TP/SL, BE, Partiel, Partager.
  - Avec les libellés quand la place le permet, icônes seules quand le widget est étroit.
  - Un point orange sur TP/SL quand un TP ou un SL est posé.
- **Bouton « Fermer » :** rouge en contour, à droite. Il passe sous la barre quand le widget est très étroit.
- **« Liquidation proche » :** ne s'allume plus en permanence dès x10. Il s'affiche seulement quand le prix a parcouru plus de la moitié du chemin vers la liquidation.

**Levier :** les comptes admin ont le levier x200 débloqué d'office sur le compte normal, sans attendre les 150 trades clôturés. Le Challenge Prop Firm reste plafonné à x20 pour tout le monde.

**À mettre en ligne :** `index.html` uniquement.

### Admin — renommer un trader

Nouveau bouton **« Renommer »** dans Admin → Traders → Gérer → Compte. Il ouvre une fenêtre avec le pseudo actuel.
- Le nouveau pseudo doit faire de 2 à 16 caractères.
- Il est refusé s'il est déjà pris par un autre trader.

**Correctif lié :** avant, l'appli de chaque trader réécrivait son pseudo à chaque sauvegarde automatique. Un renommage fait par un admin aurait donc été écrasé dès que l'élève était connecté. Maintenant, le pseudo n'est réécrit que quand le trader le change lui-même (Profil, champ du haut, ou choix du pseudo à l'inscription).
- Le renommage tient même si l'élève est en ligne ; il voit son nouveau pseudo au prochain chargement de la page.
- Les anciens messages du chat gardent l'ancien nom.

Aucune règle Firestore à changer.

**À mettre en ligne :** `index.html` uniquement.

### Correctif — une position fermée « revenait » après rechargement

**Causes trouvées :**
1. **Plusieurs onglets ou appareils ouverts** (par exemple l'app installée sur le téléphone et le site sur le PC). Chaque appareil gardait sa propre copie du compte en mémoire et la réenregistrait toutes les ~10 s. Tu fermais une position sur l'un, l'autre réécrivait la position encore ouverte, et elle réapparaissait au rechargement.
2. **Le serveur (Cloud Function `paperTapeMark`)** traite les comptes inactifs depuis plus de 60 s (par exemple un onglet laissé en arrière-plan). S'il avait lu le compte juste avant ta fermeture, il pouvait écrire après et remettre la position.
3. Une fermeture suivie d'un rechargement immédiat pouvait aussi se perdre, à cause du délai de 150 ms avant la sauvegarde.

**Corrections (version économe en lectures) :**
- `index.html` :
  - **Un onglet caché n'écrit plus.** Il fait seulement une sauvegarde finale au moment de passer en arrière-plan. Au bout de 60 s, c'est le serveur qui gère ses ordres, comme prévu.
  - **Relecture au retour.** Quand l'onglet redevient visible ou reprend le focus, il relit son document une seule fois (au plus toutes les 15 s). Si un autre onglet, un autre appareil ou le serveur l'a modifié, il reprend l'état à jour (positions, ordres, compte prop, challenge, investissement) au lieu de réécrire sa vieille copie.
  - Chaque sauvegarde porte un champ `writerTab` (identifiant de l'onglet) ; aucune règle Firestore à changer.
  - La fermeture d'une position est enregistrée immédiatement, et toute sauvegarde en attente part quand on quitte ou recharge la page.
- `functions/index.js` : l'écriture du serveur sur un compte inactif est **conditionnelle** (`lastUpdateTime`). Elle est refusée si l'élève a sauvegardé depuis la lecture, sans aucune lecture supplémentaire.

**Coût en lectures Firestore :**
- Côté élève : +1 lecture chaque fois qu'il revient sur l'onglet ou la fenêtre (au plus toutes les 15 s).
- Côté serveur : aucune lecture en plus.
- Une première version (écoute en direct du document) aurait coûté 1 lecture par sauvegarde, soit environ 6 par minute avec une position ouverte ; elle a été remplacée avant la mise en ligne.

**À mettre en ligne :**
- `index.html` sur GitHub ;
- puis redéployer les fonctions : `firebase deploy --only functions` (depuis le dossier du projet Firebase, comme la première fois).

### Sécurité des comptes : connexion et appareils multiples

**Bugs trouvés et reproduits** (tests sur l'ancienne version) :
1. **Réinitialisation à la connexion.** Si une sauvegarde automatique partait pendant le chargement du compte (connexion un peu lente, onglet qui passe en arrière-plan…), l'appli créait un compte neuf (100 000 $, 0 position) **par-dessus le vrai compte**.
2. **Google puis email.** Une fois la fenêtre Google validée, les boutons de connexion redevenaient cliquables pendant le chargement du compte. On pouvait donc lancer une 2e connexion avec un autre email.
3. **Changement de compte dans le même onglet.** Le nouveau compte héritait des positions et du cash du compte précédent.
4. **PC + téléphone ouverts en même temps.** Le dernier qui sauvegardait écrasait l'autre : une position ouverte sur le téléphone pouvait disparaître à cause d'une sauvegarde du PC.

**Corrections (`index.html`) :**
- Aucune sauvegarde pendant le chargement d'un compte, ni vers un autre compte que celui connecté au moment de la demande. Si deux connexions se suivent, seule la dernière compte.
- Un compte n'est créé que s'il n'existe vraiment pas (transaction). En cas de souci réseau au chargement, l'appli réessaie au lieu de créer un compte vide.
- Changement de compte : l'état local repart de zéro avant de charger l'autre compte. Déconnexion : la page se recharge, rien ne reste en mémoire.
- Page de connexion : tous les boutons et champs restent verrouillés de la première tentative jusqu'à l'ouverture du compte (y compris au retour d'une connexion Google par redirection).
- Appareils multiples :
  - chaque sauvegarde porte un numéro de version `rev` ;
  - une sauvegarde partie d'une version dépassée est refusée par Firestore, et l'appli relit alors le compte (1 lecture) ;
  - si l'autre appareil n'a fait qu'une mise à jour d'équité, la sauvegarde est renvoyée avec le bon numéro ;
  - si l'autre appareil a vraiment changé quelque chose (position, ordre, cash…), on reprend son état. Rien n'est jamais écrasé en silence, et un message prévient si l'action locale n'a pas pu être enregistrée.
  - Les écritures sont envoyées une par une, dans l'ordre.

**`firestore.rules` :** une écriture du trader qui touche au trading (cash, positions, ordres, historique, stats, compte prop, challenge, investissement, compteurs du concours) doit porter `rev` = version enregistrée + 1. Les autres écritures (badges, conditions, essai EDB+) ne changent rien. Les admins et le serveur ne sont pas concernés.

**`functions/index.js` :** `paperTapeMark` incrémente aussi `rev` quand il traite un compte inactif. Un navigateur resté sur une ancienne version reprend alors l'état du serveur au lieu de l'écraser.

**Ordre de mise en ligne (important) :**
1. `index.html` sur GitHub, puis attendre quelques minutes que le site soit à jour.
2. Depuis le dossier `paper-tape-deploy` : `firebase deploy --only functions,firestore:rules`.

Si on déploie les règles avant le nouveau site, les onglets restés sur l'ancienne version ne peuvent plus sauvegarder jusqu'à leur rechargement.

### Superflash — nouvelle version

**Même barème qu'avant** (40 à 100 pts par bonne réponse selon la vitesse, 0 si faux ou temps écoulé, 24 questions, 12 s). Les records déjà enregistrés restent donc comparables. Mêmes champs Firestore (`superflashBest`, `superflashBestCorrect`, `superflashAttempts`), aucune règle ni fonction à redéployer.

**Changements (`index.html` uniquement) :**
- **Accueil** : règles en 3 chiffres, record perso, rang, nombre de parties et top 3 en direct.
- **Partie** :
  - compte à rebours 3-2-1 ;
  - chrono en anneau et barre qui passent du vert à l'orange puis au rouge ;
  - « en jeu » : les points encore gagnables, qui baissent en direct ;
  - compteur de série 🔥 et pastilles de progression vert/rouge ;
  - une bonne réponse passe toute seule à la suite après ~1 s ;
  - une erreur affiche l'explication et attend « Question suivante ».
- **Clavier** : `A`–`D` ou `1`–`4` pour répondre, `Entrée` pour lancer, passer à la suite ou rejouer.
- **Fin de partie** :
  - score animé, bonnes réponses, nouveau record ou écart avec le record ;
  - précision, temps moyen, meilleure série et rang ;
  - graphe des points question par question ;
  - liste « À revoir » avec la réponse donnée, la bonne réponse et l'explication.
- **Classement** : podium top 3 et tableau avec une barre de score.
- **Fiabilité** :
  - le chrono se calcule sur l'heure réelle (pas de dérive si l'onglet ralentit) ;
  - quitter l'onglet Superflash en pleine partie l'abandonne sans la compter ;
  - les raccourcis clavier du quiz classique ne se déclenchent plus quand l'onglet Superflash est affiché.

### Admin — réinitialisations séparées (trading, chaque quiz, Superflash)

**Dans « Gérer » → Réinitialiser :**
- **Trading** : remet à zéro uniquement le compte de trading normal :
  - cash à 100 000 $ ;
  - positions et ordres supprimés ;
  - historique, statistiques et calendrier PnL vidés ;
  - PnL de la semaine à 0.

  Le challenge prop firm, l'investissement, les quiz, les badges, le journal et le profil restent intacts.
- **Quiz…** : ouvre une fenêtre avec chaque quiz (score, questions maîtrisées, essais) et le Superflash.
  - Chacun a son bouton « Réinitialiser ».
  - Le total du classement quiz est recalculé et les badges liés sont retirés s'ils ne sont plus mérités (Sans-faute, Maître des options, Tous les quiz parfaits, Speedrunner).
  - Un bouton « Tout réinitialiser » fait l'ancienne remise à zéro complète des quiz.
- Après chaque action, le panneau du trader reste ouvert avec les chiffres à jour.

**Trader connecté pendant la réinitialisation :** avant, son appli pouvait réécrire ses anciennes données par-dessus la remise à zéro dans les secondes qui suivaient (quiz surtout).
- Chaque réinitialisation admin et chaque « Ajuster le solde » augmentent maintenant `rev` de 2 et un compteur `adminEpoch` de 1.
- La prochaine sauvegarde de son appli est refusée.
- L'appli recharge alors tout le compte et affiche « Un admin vient de réinitialiser une partie de ton compte ».

Rien à redéployer côté Firebase : les règles actuelles laissent déjà les admins écrire ces champs.

### Nouveaux marchés crypto + widget « Marchés » compact

**7 cryptos ajoutées** : XRP, ZEC (Zcash), ASTER, SUI, DOGE, LINK (Chainlink), AVAX (Avalanche). Les prix, le graphique interne et le carnet d'ordres passent d'abord par Binance. En secours :
- Crypto.com pour XRP, SUI, DOGE, LINK et AVAX ;
- les perps Hyperliquid (dex principal) pour ZEC et ASTER, qui ne sont pas sur Crypto.com.

Le graphique TradingView utilise les paires `BINANCE:…USDT`.

**Widget Marchés :**
- lignes compactes (environ 40 px au lieu de 110) ;
- mini-courbe à droite, masquée si la colonne est étroite ;
- filtres Tout / Crypto / Indices / Matières / Forex, mémorisés dans le navigateur ;
- champ de recherche : `Entrée` ouvre le premier résultat, `Échap` efface ;
- hauteur maximale avec défilement interne, sauf si on a redimensionné le widget soi-même.

L'ordre personnalisé (glisser-déposer) est conservé et les nouveaux marchés s'ajoutent à la fin.

**Moins de requêtes :** un seul appel Binance groupé (`/ticker/24hr?symbols=[…]`) pour tous les marchés à chaque rafraîchissement, au lieu d'un appel par marché. Les marchés manquants repassent par les secours habituels.

**`functions/index.js` (à redéployer) :**
- `paperTapeMark` connaît les 7 nouveaux marchés ;
- ajout d'un secours Hyperliquid, utile parce que Binance bloque souvent les serveurs américains de Google Cloud ;
- le pétrole (OIL), absent jusqu'ici côté serveur, est maintenant couvert lui aussi.

Sans ce redéploiement, TP, SL, ordres limites et liquidations ne seraient pas appliqués sur ces marchés pendant qu'un trader est hors ligne.

Commande : `firebase deploy --only functions`

### Forex : GBP/USD, USD/JPY, USD/KRW, indice dollar (DXY)

Nouveaux marchés dans la catégorie Forex, à côté d'EUR/USD :

| Marché | Source |
|---|---|
| GBPUSD | Hyperliquid, dex `xyz` |
| USDJPY | Hyperliquid, dex `xyz` |
| USDKRW | Hyperliquid, dex `xyz` |
| DXY | Hyperliquid, dex `xyz` |

Ce sont les perps FX de trade[XYZ] sur Hyperliquid, même source que le pétrole, cotés 24 h/24. Le graphique TradingView utilise OANDA (GBPUSD, USDJPY), FX_IDC (USDKRW) et TVC (DXY).

**Cotation :** si le yen ou le won arrivent en « dollar par yen » (prix < 1), l'appli inverse automatiquement : prix, bid/ask, carnet et bougies (le plus haut devient le plus bas). On garde ainsi la convention habituelle USD/JPY ≈ 150.

**Marchés « optionnels » :** ces 4 marchés n'ont pas pu être vérifiés en direct. Si l'un ne répond jamais (3 échecs de suite), sa ligne est masquée du widget Marchés, sans bandeau d'erreur général. Elle réapparaît dès qu'un prix arrive.

**Optimisation :** un seul appel Hyperliquid `metaAndAssetCtxs` par dex et par rafraîchissement, partagé entre le pétrole et les 4 marchés forex.

**`functions/index.js` (à redéployer) :** `paperTapeMark` connaît ces 4 marchés, avec la même inversion.

**Mise à jour :** DXY retiré (le graphique TradingView affichait Apple à la place). Il est marqué `delisted` : invisible partout, mais une position éventuellement ouverte reste valorisée et peut être fermée. Côté `functions/index.js`, il reste pour la même raison, donc rien à redéployer.

### E-mail « mot de passe oublié » personnalisé

**`index.html` :**
- L'e-mail part en français (`auth.languageCode = "fr"`).
- Il contient un lien de retour vers Paper Tape après le changement de mot de passe.
- Si le domaine du site n'est pas dans les domaines autorisés de Firebase, l'e-mail part quand même, sans lien de retour.

**Console Firebase (à faire une fois, à la main) :**
1. Paramètres du projet → Général → **Nom public** : `Paper Tape`. Ce nom remplace « project-611656704909 » partout (`%APP_NAME%`).
2. Authentication → **Modèles** → Réinitialisation du mot de passe → crayon :
   - Nom de l'expéditeur : `Paper Tape · École de la Bourse`
   - Objet et message : voir le texte fourni dans la conversation.
   - Langue du modèle : Français.

### Prix d'exécution alignés sur le graphique TradingView

Chaque marché s'exécute maintenant au prix de la même source que son graphique TradingView :

| Marché | Avant | Maintenant (= TradingView) | Secours |
|---|---|---|---|
| SPY / QQQ | perps Crypto.com × ratio fixe ETF → indice | Hyperliquid `xyz:SP500` / `xyz:XYZ100` | Crypto.com × ratio recalé en direct sur le dernier prix Hyperliquid (pas de saut de prix) |
| GOLD | PAXG (Binance) | Hyperliquid `xyz:GOLD` | PAXG Binance, puis Crypto.com |
| SILVER | perp Crypto.com XAGUSD | Hyperliquid `xyz:SILVER` | Crypto.com |
| HYPE | spot Binance | perp Binance USDⓈ-M (`fapi`) | spot Binance, puis Crypto.com |

Cryptos, OIL, GBP, JPY et KRW étaient déjà alignés. EURUSD reste sur Binance EURUSDT : OANDA n'a pas d'API publique, l'écart est de l'ordre du dixième de pip.

**Détails techniques :**
- Ordre des sources générique : `priceSources()` dans `index.html`, `fetchOne()` dans `functions/index.js`.
- Le spread Hyperliquid (carnet l2Book) n'est relu que toutes les 15 s par marché, pour rester loin de la limite de requêtes Hyperliquid.

**Effet sur les positions SPY/QQQ déjà ouvertes :** le prix passe du niveau « ETF × ratio fixe » au vrai niveau de l'indice. L'écart vient de la dérive du ratio depuis le 4 septembre et peut atteindre quelques dixièmes de %. Le PnL de ces positions bouge d'autant au moment de la mise en ligne.

**`functions/index.js` (à redéployer) :** mêmes sources, même ordre.

### Stop loss déplaçable en profit

Avant, TP et SL étaient bloqués par rapport au **prix d'entrée** : impossible de mettre un SL au point mort ou en profit, que ce soit en glissant la ligne du graphique interne ou dans la fenêtre TP/SL.

La règle est maintenant calée sur le **prix actuel** (prix de sortie) :
- long : SL sous le prix actuel, TP au-dessus ;
- short : l'inverse.

Un SL peut donc passer au-dessus de l'entrée d'un long gagnant (break-even, stop suiveur). Il ne peut pas dépasser le prix actuel, sinon il se déclencherait tout de suite : la ligne s'arrête juste avant, et la fenêtre affiche « … du prix actuel (X) ».

Les lignes TP/SL du graphique se mettent aussi à jour dès l'enregistrement de la fenêtre. Le ticket d'ordre, à l'ouverture, garde la règle par rapport au prix d'entrée, qui est alors égal au prix actuel.

### Mobile : poignées d'élargissement des colonnes retirées

Sur téléphone et tablette (≤ 1080 px), le terminal n'a qu'une colonne, mais les deux poignées « élargir la colonne » du bureau restaient affichées entre les widgets. Elles faisaient un grand trou vide et un glissement du doigt dessus déréglait la mise en page.

Cause : la règle CSS qui les masquait était écrasée par une règle déclarée plus loin dans le fichier. Elles sont maintenant masquées pour de bon sous 1080 px, et ignorées côté JavaScript (`pointerdown`, double-clic) quand il n'y a qu'une colonne. Le bureau n'est pas modifié.

### Badge « Trader régulier » (10 positions) corrigé

**Le problème :** le badge ne regardait que le compteur du compte affiché. Les positions ouvertes sur l'autre compte (normal ou prop firm) ne comptaient pas. Les trades des challenges passés non plus, puisque le compteur repart à zéro à chaque nouveau challenge. Et un trader déjà au-dessus de 10 n'avait le badge qu'à son prochain trade.

**Dans `index.html` :**
- Nouveau compteur à vie `tradesOpenedTotal`, tous comptes confondus, enregistré avec le compte. Il ne fait que monter, sauf avec « Tout le compte » côté admin.
- Les badges « Premier trade » et « Trader régulier » se jugent sur ce total.
- Rattrapage à la connexion : un trader qui a déjà 10 positions ou plus, en additionnant les deux comptes, reçoit le badge dès qu'il ouvre le site.
- Les positions déjà enregistrées avant cette mise à jour ne peuvent compter que si elles figurent encore dans les compteurs des comptes. Celles des challenges terminés avant aujourd'hui sont perdues.

**Dans `functions/index.js` (à redéployer) :**
- Les ordres limites exécutés hors ligne incrémentent aussi ce total.
- Le badge est attribué côté serveur sur ce même total.

### Nouvelle page : Replay (s'entraîner sur des séances passées)

Menu → Trading → **Replay**.

**Principe :**
- On rejoue une vraie séance passée en bougies 1 minute Binance, en accéléré : x60, x180, x600 ou x1800 (1, 3, 10 ou 30 bougies par seconde).
- On trade dessus en direct : Long / Short / Fermer, taille 10 à 100 % du capital, levier x1 à x20.
- Capital fictif de 10 000 $, totalement séparé du compte Paper Tape.
- Frais de 0,04 % par ordre. Liquidation si la perte atteint la marge, y compris sur une mèche.

**Séances proposées :**
- 6 séances historiques : faux tweet de la SEC (9 janv. 2024), krach du yen (4-5 août 2024), chute de FTX (8 nov. 2022), nuit électorale US (5-6 nov. 2024), flash crash du 10 oct. 2025, The Merge (ETH, 15 sept. 2022).
- La **séance mystère** : actif (BTC/ETH/SOL) et date tirés au hasard. Prix affichés en indice (100 au départ) pour ne rien trahir, et révélation à la fin.

**Fin de séance :**
- Performance, comparaison avec « acheter et garder », trades, drawdown max, meilleur trade et courbe du capital.
- Explication de l'événement réel.
- Classement top 10 de la séance (une seule lecture Firestore).
- Une séance sans aucun trade n'est pas classée.

**Commandes :**
- Ordinateur : `Espace` lecture/pause, `→` bougie suivante, `L` long, `S` short, `C` fermer.
- Mobile : barre Long / Short / Fermer directement sous le graphique.

**Données enregistrées :** `replayBest` (meilleur % par séance) et `replayPlays` sur la fiche du trader. Ce ne sont pas des champs de trading : rien à changer dans les règles Firestore ni dans les functions.

**À vérifier une fois en ligne :** les fenêtres horaires des séances ont été choisies d'après les dates connues des événements, sans pouvoir interroger Binance d'ici. Si une séance paraît « plate », il suffit de décaler son `start` dans `REPLAY_SCENARIOS`.

**Replay : choix de l'unité de temps (1m / 5m / 15m / 1h).**
- Boutons en haut à droite du graphique de séance.
- La séance avance toujours minute par minute : les bougies déjà révélées sont regroupées dans l'unité choisie, et la dernière est « en formation ».
- Pour avoir du recul avant le départ, les bougies 5m, 15m ou 1h antérieures à la séance sont chargées à la première sélection (1 appel Binance par unité). Seules celles déjà closes au départ sont gardées : elles ne contiennent jamais d'information future.
- En séance mystère, elles sont converties dans le même indice que le reste de la séance.
- Les flèches d'entrée et de sortie se placent sur la bonne bougie quelle que soit l'unité.
- L'échelle de prix s'élargit selon la longueur des prix pour ne plus être coupée.

**Replay v2 : choix de l'actif, séance personnalisée, nouvelle page d'accueil.**
- **Séance mystère :** choix de l'actif (ou « Au hasard »), parmi les marchés du terminal cotés au comptant sur Binance, hors forex (l'or passe par PAXG). La date reste cachée et les prix en indice. Si l'actif n'était pas encore coté à la date tirée, un nouvel essai plus récent est fait automatiquement.
- **Séance personnalisée :** actif, jour, heure de début (heure locale) et durée (1, 2, 4, 8 ou 12 h).
  - Raccourcis : ouverture US d'hier, nuit asiatique d'hier, il y a une semaine, il y a un mois.
  - L'heure précédente est chargée en contexte, pour que le trading commence pile à l'heure choisie.
  - Séance d'entraînement : non classée, et pas de record enregistré.
  - Message clair si l'actif n'était pas coté à cette date, ou si la séance n'est pas encore terminée.
- **Accueil repensé :**
  - hero avec 3 étapes et statistiques perso (séances jouées, meilleur résultat, moments classés) ;
  - blocs « Séance mystère » et « Séance personnalisée » côte à côte ;
  - grands moments de marché avec une courbe illustrative par événement et une difficulté colorée.
- Le navigateur retient le dernier actif choisi et la dernière durée.

**Replay : vitesse affichée en bougies par seconde.**
- Les boutons « x60 / x180 / x600 / x1800 » sont remplacés par « Bougies / s : 1 · 3 · 10 · 30 ».
- La vitesse est comptée dans l'unité de temps affichée : « 3 » en 15m = 3 bougies de 15 min par seconde.
- Changer d'unité pendant la lecture ajuste le rythme.
- « +1 » et la flèche droite avancent d'une bougie de l'unité affichée.

**Replay : axe des heures, renforcement et retournement de position.**
- **Axe des heures** sous le graphique :
  - un repère tous les ~80 px, calé sur des heures rondes (15 min, 1 h, 4 h… selon l'unité) ;
  - heure UTC pour les grands moments, heure locale pour les séances perso, « T+1h30 » pour la séance mystère (pour ne rien trahir).
- **Long sur un long (ou short sur un short) :** la position est **renforcée**.
  - Taille et marge s'additionnent, le prix d'entrée devient la moyenne pondérée.
  - Levier effectif et prix de liquidation sont recalculés.
  - Un message l'indique et la position affiche « renforcée ×N ».
  - Si le cash est épuisé : message « Plus de capital disponible pour renforcer la position ».
- **Ordre opposé :** la position en cours est fermée (PnL affiché), puis la nouvelle est ouverte dans l'autre sens.
- **Correctif :** la marge tient maintenant compte des frais d'ouverture, le cash ne peut plus passer légèrement sous zéro.

**Consommation du Replay :**
- **Binance (gratuit, depuis le navigateur de l'élève) :** 1 requête de bougies par séance, plus 1 par unité de temps choisie. Pas d'interrogation en continu pendant la lecture.
- **Firestore :**
  - 1 écriture à la fin de chaque séance (record + compteur) ;
  - 10 lectures maximum pour le classement à la fin d'un grand moment ;
  - rien pendant la séance, et rien pour les séances mystère et perso.

**Replay : PnL sur le graphique et TP/SL déplaçables.**
- **Ligne d'entrée** avec étiquette « LONG prix · PnL ($ et %) », mise à jour à chaque bougie. Ligne de liquidation en pointillé discret.
- **Créer un TP ou un SL :** pastilles « + TP » et « + SL » à droite de la ligne d'entrée ; on les glisse jusqu'au niveau voulu.
- **Déplacer :** on glisse la ligne. Chaque ligne indique le gain ou la perte si elle est touchée.
- **Retirer :** double-clic sur la ligne, ou ✕ dans le panneau de position (qui affiche aussi TP et SL).
- **Règle de placement (comme le terminal) :** TP et SL restent du bon côté du prix actuel. Le SL peut donc être remonté en profit, mais jamais au-delà du prix, et la ligne s'arrête juste avant.
- **Déclenchement :** sur la mèche de la bougie. Si SL et TP sont touchés dans la même bougie, c'est le SL qui est pris (hypothèse prudente). Un SL placé avant la liquidation la précède.
- Message « Take profit touché » ou « Stop loss touché » avec le résultat.
- Le TP/SL est conservé quand on renforce la position, et retiré quand on la retourne.
- **Mobile :** glisser au doigt fonctionne (le défilement de page est bloqué sur le graphique seulement quand une position est ouverte).

**Replay : corrections et nouvel en-tête.**
- **HYPE (et autres actifs surtout cotés en perp) :** si le spot Binance n'a pas de bougies à la date demandée, le Replay prend les bougies du perp Binance (USDⓈ-M) du même symbole. Les unités 5m, 15m et 1h utilisent ensuite la même source. Avant : « Pas de données pour HYPE ».
- **Or (PAXG) retiré du Replay :** en 1 minute, la paire PAXG est trop peu liquide (bougies plates, trous). Une ancienne préférence « or » repasse sur « Au hasard ».
- **Horloge de la séance mystère :** affichage « T+1h04 » (au lieu de « T+1 h 04 »).
- **En-tête redessiné :**
  - deux boutons : « Lancer une séance mystère » et « Les grands moments ↓ » ;
  - à droite, un mini-lecteur illustré : bougies passées, curseur « maintenant », suite cachée (hachures et « ? »), position LONG, barre de lecture ;
  - les statistiques en dessous, avec une barre de progression pour les moments classés.

### Graphique interne du terminal : nouvelle version

Seul `index.html` change. Pas de nouvel appel réseau : le volume vient des bougies déjà chargées.

- **Axes** : prix gradués à droite (pas « ronds » adaptés au zoom) et heures en bas (la date s'affiche à minuit), avec une grille légère.
- **Réticule** : au survol (ou d'un appui sur mobile), le graphique affiche le prix sous le curseur et l'heure de la bougie. La légende en haut à gauche donne O / H / L / C et la variation de la bougie.
- **Dernier prix** : étiquette colorée sur l'axe, avec le compte à rebours avant la clôture de la bougie. La bougie suivante s'ouvre toute seule à la fin de la période, sans attendre le rechargement toutes les 45 s.
- **Indicateurs** (bouton « ƒx Indicateurs », choix mémorisé dans le navigateur) :
  - volume ;
  - moyenne mobile exponentielle 20 et 50 ;
  - « Mes trades » : ▲ achat / ▼ vente au prix exact d'exécution, triangle plein pour une entrée, vide pour une sortie.
- **Positions** :
  - ligne d'entrée avec une pastille « LONG x10 · PnL (ROE %) » ;
  - TP / SL avec le PnL à ce prix et le prix sur l'axe, toujours déplaçables à la souris (pastilles « + TP » / « + SL » pour les créer) ;
  - ligne de liquidation.
- **Ordres limites** : une ligne est tracée pour chaque ordre limite en attente.
- **Niveaux hors de l'écran** : un niveau trop loin (liquidation, ordre limite) apparaît en pastille « ↑ / ↓ » au bord du graphique au lieu d'écraser l'échelle.
- **Historique** : faire glisser le graphique vers la droite remonte dans le temps. Le bouton « Direct ⇥ » ou un double-clic revient au direct. Changer de marché ou d'unité de temps revient aussi au direct.
- **Couleurs** : elles suivent le thème de l'interface (clair / sombre) et le thème de bougies choisi.
- **Mobile** : le graphique passe de 240 à 290 px de haut.

### TP / SL / liquidations touchés pendant l'absence (rattrapage)

Seul `index.html` change.

**Problème constaté** : une position OIL longue avait son SL à 93,41. Pendant que le trader était hors ligne, le prix est resté environ 15 min en dessous, et le SL ne s'est jamais déclenché. Hors ligne, c'est la fonction `paperTapeMark` qui doit fermer les positions, une fois par minute. OIL n'a été ajouté à cette fonction qu'avec la version du 14 octobre. Si cette version n'a pas été déployée (`firebase deploy --only functions`), les positions OIL ne sont jamais traitées côté serveur.

**Rattrapage** : quand l'appli se rouvre ou sort de veille (onglet de nouveau visible ou au premier plan), elle relit les bougies de la période d'absence, depuis la dernière activité enregistrée `lastActiveAt`. La relecture se fait en bougies 1 min (jusqu'à 16 h d'absence), puis en 5 min, 15 min ou 1 h. Elle couvre les deux comptes (normal et prop). Si un TP, un SL ou une liquidation (marge isolée) a été touché :

- la position est clôturée au prix de l'ordre (ou au prix d'ouverture de la bougie s'il y a eu un trou de cotation) ;
- l'heure de clôture est celle où le niveau a été touché ;
- l'historique, le calendrier PnL et le solde sont corrigés ;
- un message résume ce qui s'est passé, par exemple « Pendant ton absence : Stop loss OIL touché à $93.41 (11:52) · -$5 229 ».

**Règles** :

- Si le TP et le SL sont touchés dans la même bougie, on retient le SL (hypothèse prudente).
- Un TP ou un SL partiel (%) ferme seulement la partie prévue, puis le rattrapage continue sur le reste.
- Les marchés sans historique par période (source Crypto.com seule) ne sont pas rattrapés. Le serveur reste seul juge pour eux.
- La liquidation en marge croisée n'est pas rejouée (elle dépend de l'équité de tout le compte). Le serveur s'en occupe.

**Coût** : un appel de bougies par marché ayant une position ouverte, seulement au retour après plus de 90 s d'absence.

**Correctif annexe** : `fmtPrice` affiche « — » au lieu de planter quand un prix n'est pas encore reçu. Juste après le chargement du compte, la carte d'une position pouvait déclencher une erreur.

### Sauvegarde fiable des actions de trading (pastille « Enregistré »)

Fichiers modifiés : `index.html` et `firestore.rules`. Les règles sont à redéployer :

```
firebase deploy --only firestore:rules
```

**Problème constaté** : on fermait une position, l'appli l'affichait bien comme fermée, mais après un rafraîchissement elle était de nouveau ouverte. Deux causes :

1. **Règles Firestore, comptes admin** : un admin pouvait écrire sur son propre compte sans le contrôle de version (`rev`). Un vieil onglet, l'appli du téléphone ou une autre fenêtre restée avec l'ancien état pouvait donc réécrire la position déjà fermée. Désormais, sur son propre compte, un admin passe par le même contrôle de version que tout le monde. Exception : une action admin (`adminEpoch` + 1, voir `adminOverridePatch`). Les écritures d'un admin sur le compte des autres ne changent pas.
2. **Sauvegarde ratée silencieuse** : une écriture qui échouait (réseau, coupure) n'était ni signalée ni retentée. Après la fermeture de la dernière position, plus rien ne sauvegardait automatiquement, donc la fermeture était perdue au rafraîchissement.

**Ce qui change dans l'appli** :

- **Pastille dans la barre du haut** : « ✓ Enregistré », « Enregistrement… », « ⏳ En attente de connexion… » ou « ⚠ Non enregistré · réessayer » (cliquable). Sur mobile, seule l'icône s'affiche.
- **Moment où une action est enregistrée** : une ouverture, une fermeture, un TP/SL ou un ordre marché ou limite ne compte comme enregistré qu'une fois l'écriture acceptée par Firestore. La comparaison se fait sur l'empreinte de trading, `tradingSig`.
- **Échec** : nouvel essai automatique au bout de 3 s, puis 6 s, 12 s… jusqu'à 30 s.
- **Filet de sécurité** : toutes les 4 s, une modification de trading pas encore envoyée part, quel que soit le chemin qui l'a produite.
- **Fermer ou recharger la page** pendant qu'une action n'est pas encore enregistrée fait apparaître l'avertissement du navigateur (« Quitter le site ? »).

**Coût** : aucune lecture en plus. Une écriture en plus seulement en cas d'échec, ou si une modification n'avait pas été envoyée.

### Graphique interne : zoom et défilement fluides

Seul `index.html` change.

- **Zoom continu** : il n'y a plus de paliers fixes (15 / 25 / 40 / 60…). Le zoom va de 12 à 300 bougies, sans palier entre les deux.
  - La molette avance par petits pas.
  - Le pincement du trackpad (Mac) zoome sur le graphique, pas sur la page.
  - Le pincement à deux doigts fonctionne sur mobile et tablette.
  - Les boutons −/+ zooment de façon animée (×1,6 en 180 ms).
- **Point de zoom** : en direct, le zoom reste collé à la dernière bougie. Quand on regarde l'historique, il se fait autour du curseur.
- **Défilement au pixel près** : glisser à la souris ou au doigt, ou balayer le trackpad horizontalement (sans avoir à cliquer sur le graphique avant). Après un glissé rapide, le graphique continue un peu sur sa lancée. Le retour au direct (bouton « Direct » ou double-clic) est animé.
- **Échelle des prix** : pendant un zoom ou un défilement, elle glisse en douceur au lieu de sauter. La largeur de l'axe reste stable.
- **Rendu** : les bougies et le volume sont dessinés en quelques tracés au lieu de centaines d'éléments, ce qui rend le dessin bien plus rapide. Le dessin est regroupé à une fois par image d'écran (`requestAnimationFrame`).
- **Préférence** : le zoom choisi est mémorisé dans `paperTapeChartZoomCount`. L'ancien réglage (`paperTapeChartZoomIndex`) est repris une seule fois.

### Prix et PnL en direct (environ 1 s au lieu de 5 s)

Seul `index.html` change. Aucun coût Firebase : les prix vont directement des API publiques au navigateur. Les sauvegardes du compte restent toutes les 10 s.

- **Binance en flux continu** (cryptos spot + HYPE en perp) : une connexion WebSocket reçoit le ticker de chaque crypto chaque seconde. C'est gratuit et ça ne compte pas dans la limite de requêtes Binance.
  - Spot : `wss://stream.binance.com:9443`, flux `@ticker`.
  - Perp : `wss://fstream.binance.com`, flux `@ticker` + `@bookTicker` pour le bid / ask.
  - Si la connexion tombe, elle se reconnecte toute seule (2 s, 4 s… jusqu'à 60 s). Elle repart immédiatement quand l'onglet revient au premier plan.
- **Hyperliquid allégé** (indices, matières premières, forex) : la limite est de 1 200 points / min / IP, et tout le campus partage la même IP.
  - Le prix est relu toutes les 1,5 s via `allMids` (2 points), au lieu de `metaAndAssetCtxs` (20 points) toutes les 5 s, ou toutes les 2 s en challenge.
  - La variation du jour vient de `metaAndAssetCtxs`, relu seulement toutes les 30 s.
  - Le spread (`l2Book`) est relu toutes les 15 s pour le marché affiché ou un marché avec position / ordre, toutes les 60 s sinon.
  - Consommation : environ 150 à 200 points / min par utilisateur, contre environ 500 avant (et environ 1 200 en challenge).
  - Si `allMids` ne répond pas, retour au prix « mark » relu toutes les 3 s.
- **Secours** : le rafraîchissement classique toutes les 5 s ne traite plus que les marchés qui n'ont rien reçu en direct depuis quelques secondes (flux coupé, onglet en veille).
- **Affichage** : le PnL, les positions et le graphique, ainsi que les vérifications TP / SL / liquidations, suivent au plus deux fois par seconde. La mini-courbe des marchés garde un point toutes les ~5 s, comme avant.
- **Clics protégés** : les listes Positions, Ordres et Historique ne sont pas redessinées pendant qu'on appuie dessus ou qu'on tape dans un de leurs champs. Sinon, avec une mise à jour chaque seconde, un clic sur « Fermer » pouvait se perdre.

### Widget « Historique récent » : hauteur bornée

Seul `index.html` change.

- **Hauteur bornée** : la liste ne rallonge plus le widget à chaque trade clôturé. Elle a une hauteur fixe (300 px, ou 45 % de l'écran si c'est plus petit) et défile à l'intérieur.
- **Plus d'historique** : le widget affiche désormais les 50 derniers trades au lieu de 15.
- **Hauteur réglée par l'utilisateur** : si on a choisi soi-même la hauteur du widget (poignée de redimensionnement), la liste remplit le widget.
- **Défilement conservé** : la liste n'est redessinée que si son contenu change, donc la position de défilement ne saute plus à chaque mise à jour des prix.

### Ticket d'ordre : nouvelle présentation

Seul `index.html` change. Les identifiants des champs et la logique d'ordre sont inchangés.

- **Long / Short** : un seul sélecteur avec flèches. L'onglet actif s'allume en vert ou en rouge et glisse de l'un à l'autre.
- **Type d'ordre et mode de marge** : côte à côte, en pilules compactes. Ils passent l'un sous l'autre quand le widget est étroit.
- **Levier** : bloc dédié avec un badge de risque selon le levier (Prudent ≤ x5, Modéré ≤ x20, Risqué ≤ x50, Extrême au-delà). Le curseur se remplit d'un dégradé qui passe du vert au rouge, et les préréglages sont en boutons alignés.
- **Taille** : le champ et les unités (Marge / Unités / USD) sont dans un seul cadre. Le pourcentage du disponible devient rouge au-delà de 100 %.
- **TP / SL** et **prix limite** : champs avec étiquette intégrée (TP en vert, SL en rouge, @ pour le prix limite).
- **Récapitulatif** :
  - trois chiffres clés en grand : notionnel, marge requise, liquidation estimée ;
  - une jauge de la marge disponible engagée (verte → orange → rouge si insuffisante) ;
  - les détails (taille, spread, commission, marge disponible) en dessous.
- **Bouton d'envoi** : dégradé et lueur, avec une deuxième ligne de résumé, par exemple « x10 · Isolated · notionnel $20,000.00 » ou « Vente à $83,000.00 · x50 · $50,000.00 ».
- **Message d'erreur** : affiché en alerte avec une icône.
- **Thèmes** : clair et sombre sont gérés.

### Graphique interne : trader depuis le graphique + échelle des prix étirable

Seul `index.html` change.

- **Boutons Short / Long en haut à gauche du graphique** (prix vendeur / acheteur et spread affichés) :
  - un clic ouvre la position au marché, avec les réglages du ticket d'ordre : taille, levier, mode de marge, TP / SL. Le passage par `submitOrder()` garantit les mêmes contrôles que le bouton du ticket (marge suffisante, TP / SL cohérents…) ;
  - un message confirme dans le graphique (« Long BTC ouvert à $84,120.41 · x10 ») ou affiche le refus ;
  - sous les boutons, un rappel de la taille utilisée (« x10 · marge $2,000.00 · Isolated »).
- **« + » sur le réticule** (au bord de l'axe des prix) : ouvre un menu d'ordre limite au prix visé.
  - « Long limite » n'est possible que sous le prix actuel, « Short limite » qu'au-dessus.
  - L'ordre utilise aussi la taille et le levier du ticket. Le ticket revient ensuite au type d'ordre qu'il avait.
- **Désactivable** : « ƒx Indicateurs » → « Trader depuis le graphique ».
- **Échelle des prix étirable** :
  - glisser l'axe des prix vers le haut étire le graphique, vers le bas l'écrase (molette sur l'axe aussi, une fois le graphique cliqué) ;
  - tant que l'échelle est réglée à la main, on peut aussi déplacer le graphique verticalement en le faisant glisser ;
  - le bouton « Auto » (sous l'axe) ou un double-clic sur l'axe rend l'échelle automatique. Changer de marché ou d'unité de temps aussi.
- **Mobile** : l'étirement de l'axe marche aussi au doigt.

### Paiement EDB+ par Stripe (carte, Apple Pay, Google Pay) avec activation automatique

Fichiers modifiés : `index.html`, `functions/index.js` (nouvelle fonction `stripeWebhook`) et `firestore.rules`.

**Fonctionnement**

1. Sur la page EDB+, « Devenir membre » propose « 💳 Payer 25 € par carte ». Le bouton ouvre le lien de paiement Stripe (`EDB_PLUS_STRIPE_LINK` dans `index.html`), avec l'identifiant du compte (`client_reference_id`) et l'e-mail déjà rempli.
2. Une fois le paiement validé, Stripe appelle la fonction Firebase `stripeWebhook`. Elle vérifie la signature Stripe, puis active EDB+ sur le compte pour un an. Si l'adhésion est encore en cours, elle la prolonge d'un an.
   - Champs écrits sur le compte : `edbPlus`, `edbPlusUntil`, `edbPlusPaidAt`, `edbPlusSource:"stripe"`.
   - Chaque paiement est enregistré dans la collection `payments` (une seule fois par session Stripe). Un paiement impossible à rattacher à un compte y figure avec `matched:false`, pour que le bureau l'active à la main.
3. Stripe renvoie ensuite vers `…/paper-tape/?edbplus=merci`. L'appli attend l'activation (quelques secondes) et affiche « EDB+ est activé 🎉 ».

**Règles**

- **« Autre moyen (Wero, virement, espèces) »** reste disponible. C'est l'ancien parcours : demande au bureau, puis activation manuelle.
- **Échéance** : une adhésion payée par Stripe prend fin à `edbPlusUntil`, et l'appli repasse alors le compte en gratuit avec un message de renouvellement.
  - Les membres activés à la main par un admin n'ont pas de date de fin. Une activation manuelle efface aussi la date de fin.
  - `firestore.rules` empêche un trader de modifier lui-même `edbPlusUntil`.
- **Tant que `EDB_PLUS_STRIPE_LINK` est vide**, rien ne change pour les utilisateurs (ancien parcours).

**Coût** : Stripe prend environ 1,5 % + 0,25 € par paiement par carte européenne, soit environ 0,63 € sur 25 €. La fonction n'est appelée qu'une fois par paiement : gratuit dans les quotas Firebase. Le secret occupe une version dans Secret Manager, dans le quota gratuit.

**Mise en place (une fois)**

1. **Compte Stripe de l'association** (stripe.com) : statut association, IBAN de l'EDB. Commencer en **mode test**.
2. **Lien de paiement** : Stripe → Liens de paiement → Créer.
   - Produit « Adhésion EDB+ (1 an) », 25 €, paiement unique, sans quantité modifiable.
   - Onglet « Après le paiement » : « Ne pas afficher de page de confirmation » → rediriger vers `https://edb-trading.github.io/paper-tape/?edbplus=merci`.
   - Copier le lien (`https://buy.stripe.com/…`) et le coller dans `EDB_PLUS_STRIPE_LINK`.
3. **Secret provisoire et déploiement**. Créer le secret avec une valeur provisoire (par exemple `temp`), déployer, et noter l'URL « Function URL (stripeWebhook) » affichée à la fin :

   ```
   cd ~/Documents/paper-tape-deploy && firebase functions:secrets:set STRIPE_WEBHOOK_SECRET
   cd ~/Documents/paper-tape-deploy && firebase deploy --only functions,firestore:rules
   ```

4. **Webhook Stripe** : Stripe → Développeurs → Webhooks → Ajouter une destination.
   - URL : celle de l'étape 3.
   - Événements : `checkout.session.completed` et `checkout.session.async_payment_succeeded`.
   - Copier le « secret de signature » (`whsec_…`).
5. **Vrai secret** : remettre le secret avec la valeur `whsec_…`, puis redéployer la fonction :

   ```
   cd ~/Documents/paper-tape-deploy && firebase functions:secrets:set STRIPE_WEBHOOK_SECRET
   cd ~/Documents/paper-tape-deploy && firebase deploy --only functions:stripeWebhook
   ```

6. **Test** : payer avec la carte de test `4242 4242 4242 4242` (date future, CVC quelconque). Vérifier qu'EDB+ s'active et qu'un document apparaît dans `payments`.
7. **Passage en réel** : refaire les étapes 2, 4 et 5 en **mode live**. Le lien et le secret ne sont pas les mêmes en test et en live.

### Graphique interne : décalage vers la gauche + zoom libre (largeur et hauteur)

Seul `index.html` change.

- **Décaler le prix vers la gauche** : en direct, faire glisser le graphique vers la gauche (clic maintenu) pousse la dernière bougie vers la gauche et laisse de l'espace libre à droite. La dernière bougie peut aller jusqu'au premier cinquième de la largeur. Le graphique reste en direct pendant ce temps : le dernier prix et le compte à rebours restent affichés.
- **Zoom libre autour d'un point**, pour aller directement sur une bougie précise :
  - **Ctrl + défilement** (Mac : Control + deux doigts sur le trackpad) ou pincement du trackpad : zoom en largeur et en hauteur à la fois, centré sur le curseur ;
  - **clic droit maintenu + glisser** (ou Ctrl + clic maintenu sur Mac) : vers la droite pour resserrer en largeur, vers la gauche pour élargir ; vers le haut pour étirer en hauteur, vers le bas pour écraser. La bougie et le prix sous le point cliqué restent fixes. Défiler en tenant le clic droit zoome aussi ;
  - le menu contextuel du navigateur ne s'ouvre plus sur le graphique interne.
- **Inchangé** : la molette seule zoome en largeur, et l'axe des prix reste étirable.
- **Retour en automatique** : un **double-clic** remet tout (direct + échelle des prix automatique). Le bouton « Auto » est toujours là.

### Ordres limites (widget + graphique) et quantité directe sur le graphique

Seul `index.html` change.

- **Widget « Ordres en attente » corrigé** :
  - la ligne de modification restait toujours affichée : un style `display:flex` écrit dans le code HTML l'emportait sur l'attribut `hidden` ;
  - en largeur étroite, les boutons se chevauchaient ; ils sont maintenant sur une grille de 2 boutons (« ✎ Modifier », « ✕ Annuler »), et la ligne de modification passe en colonne dans un widget étroit ;
  - la ligne de modification reste ouverte malgré les mises à jour des prix chaque seconde, et la liste n'est redessinée que si son contenu change.
- **Ordres limites sur le graphique interne** :
  - « ✕ » sur la ligne de l'ordre, ou sur sa pastille ↑ / ↓ quand il est hors de l'écran : annule l'ordre (la marge réservée est rendue) ;
  - glisser la ligne déplace l'ordre (`modifyPendingOrder`). Un long limite reste sous le prix actuel et un short au-dessus, sinon il serait exécuté tout de suite ;
  - l'étiquette affiche aussi le notionnel.
- **Quantité directe sous les boutons Short / Long du graphique** (en unités de l'actif, mémorisée par marché) :
  - vide : la taille du ticket d'ordre est utilisée, comme avant ;
  - remplie : l'ordre (au marché, ou limite via le « + ») porte exactement cette quantité. Si la marge disponible ne suffit pas au levier du ticket, le levier monte tout seul jusqu'au minimum nécessaire (marge + commission ≤ marge disponible), sans dépasser le levier maximum autorisé (curseur du ticket). L'appli l'annonce (« x17 (levier ajusté) ») ;
  - si même le levier maximum ne suffit pas : message « Trop grand pour ta marge · max ≈ 7,9 BTC à x200 » et pas d'ordre ;
  - le ticket d'ordre retrouve ensuite ses propres réglages (unité, taille, levier).

### Graphique interne : beaucoup plus d'historique

Seul `index.html` change.

- **Chargement** :
  - à l'ouverture d'un marché ou d'une unité de temps, 1 000 bougies au lieu de 300 ;
  - en remontant le temps jusqu'au début de ce qui est chargé, 1 000 bougies plus anciennes s'ajoutent automatiquement, jusqu'à 6 000 par marché (≈ 4 jours en 1 min, 2 mois en 15 min, 8 mois en 1 h) ;
  - Binance et Hyperliquid fournissent l'historique par date. Le secours Crypto.com reste limité aux ~300 dernières bougies.
- **Zoom arrière** : jusqu'à 1 500 bougies à l'écran. Le dessin reste rapide (≈ 8 ms) grâce au rendu en tracés.
- **Rafraîchissement plus léger** : toutes les 30 s, seules les 30 dernières bougies sont rechargées et fusionnées. Avant, les 300 étaient rechargées toutes les 45 s. On charge plus d'historique mais moins de données en continu.
- **Pastilles « + TP / + SL »** : elles sont maintenant à droite du tracé, car le coin haut-gauche est occupé par les boutons Short / Long.

### Paiement EDB+ : lien Stripe en service

Seul `index.html` change.

- `EDB_PLUS_STRIPE_LINK` = `https://buy.stripe.com/3cI28q7jN2Dq37ggprbMQ00`. Il s'agit du produit « Adhésion EDB+ (1 an) » à 25 €, payable une seule fois, en mode réel. Après le paiement, Stripe renvoie vers `…/paper-tape/?edbplus=merci`.
- « Devenir membre » propose maintenant « 💳 Payer 25 € par carte », qui ouvre ce lien avec le compte et l'e-mail déjà remplis. « Autre moyen (Wero, virement, espèces) » reste disponible en second choix.
- Pour que l'activation soit automatique, la fonction `stripeWebhook` doit être déployée et le webhook Stripe configuré (étapes 3 à 5 ci-dessus). Sinon, le paiement est encaissé mais EDB+ reste à activer à la main depuis l'admin.

### Page EDB+ refaite : carte de membre, aperçus de l'appli, comparatif

Seul `index.html` change.

- **Plus de photos Unsplash** sur la page EDB+. Ces photos génériques donnaient un air de modèle de site, et elles dépendaient d'un site externe. La page montre maintenant le produit lui-même.
- **En-tête** :
  - titre « Passe en EDB+. », prix « 25 € / an · soit 2,08 € par mois » et boutons « Essayer 24 h gratuitement » et « Devenir membre · 25 € » ;
  - mentions de confiance : paiement Stripe, paiement unique sans reconduction, progression conservée ;
  - à droite, une **carte de membre EDB+** noire et or, au pseudo du trader, avec les dates de validité. Sur ordinateur, elle s'incline et reflète la lumière sous la souris ; elle flotte doucement sinon. Sous la carte : « Ta carte de membre t'attend, @pseudo. ».
- **« Ce que tu débloques »**, une grille de 6 tuiles avec des aperçus dessinés en HTML/SVG à la place des photos :
  - Concours : « 100 000 $ » qui défile en compteur, et les 5 challenges ;
  - Challenge prop firm : jauges d'objectif, de perte journalière et de drawdown ;
  - Cours & quiz : une question exemple ;
  - Trades du bureau : mini-graphique avec entrée, stop et objectif ;
  - Actus en direct ;
  - Thèmes & outils pro : les 6 couleurs.
- **Comparatif Gratuit / EDB+** sous forme de tableau, à côté du prix et des boutons.
- **3 étapes et FAQ** sur deux colonnes. La FAQ est à jour : paiement unique par Stripe, Paper Tape ne voit pas la carte, autres moyens de paiement possibles.
- **Barre collante** en bas de l'écran : « EDB+ · 25 € / an » et les boutons. Elle apparaît dès que les boutons du haut ne sont plus visibles et disparaît sur l'appel final. Sur mobile, elle se place au-dessus de la barre d'onglets, sans recouvrir la bulle de feedback.
- **Pages membre, essai et demande en cours** : même style. La carte montre la vraie date de fin d'adhésion (ou le temps d'essai restant), et les liens vers les espaces EDB+ ont des icônes à la place des emojis.
- Les animations sont coupées si l'appareil demande moins d'animations. La page s'adapte aux 6 thèmes.

### Nouvelle page « Défi du jour » + certificat de Challenge réussi

`index.html` et `firestore.rules` changent. **Déploie les règles** (`firebase deploy --only firestore:rules`), sinon le Défi du jour ne peut pas enregistrer les parties.

**Défi du jour** (menu Trading → « Défi du jour ») :
- Principe :
  - chaque jour, 5 graphiques mystères, les mêmes pour tout le monde ;
  - on voit 60 bougies et on parie « ça monte » ou « ça descend » sur les 12 suivantes, avec 15 s par graphique (clavier ↑ / ↓ possible) ;
  - une bonne réponse rapporte 100 points + un bonus de rapidité, jusqu'à 250 par graphique ;
  - après chaque réponse, la suite du graphique se dévoile avec l'actif, l'unité de temps, la période et la variation réelle.
- Tirage et données :
  - le tirage (actif parmi 10 cryptos et l'or, bougies 1 h, 4 h ou 1 jour, date entre 2021 et il y a 30 jours) dépend uniquement de la date de Paris ;
  - les bougies viennent de l'historique public Binance (`data-api.binance.vision`, sinon `api.binance.com`) ;
  - nouveau défi à minuit, heure de Paris, avec le compte à rebours affiché.
- Une seule partie par jour : elle est enregistrée dans `daily/{jour}/plays/{uid}` dès le lancement, puis réponse par réponse. Recharger la page reprend la partie là où elle s'est arrêtée, sans pouvoir rejouer un graphique.
- Résultat :
  - score sur 5, points, rang du jour, série de jours (🔥) et récapitulatif des 5 graphiques ;
  - bouton « Partager mon résultat », qui copie un texte façon Wordle (🟩🟥) avec un lien `?defi` ouvrant directement la page.
- Classement du jour (top 10, plus ta place si tu es plus loin) et classement des meilleures séries en cours (`dailyStats/{uid}`).
- **Archives EDB+** : rejouer les défis des 7 derniers jours, en entraînement et sans score. Les non-membres voient les jours avec un cadenas qui renvoie vers la page EDB+.
- Une pastille or sur « Défi du jour » dans le menu rappelle qu'on n'a pas encore joué aujourd'hui.
- 3 nouveaux badges : « Premier défi », « Flair parfait » (5/5) et « Défi — 7 jours ».
- Coût Firebase : environ 7 écritures par joueur et par jour, plus environ 65 lectures à chaque ouverture de la page (classements). Ça reste dans le quota gratuit pour l'association.
- Règles (`firestore.rules`) : une partie se crée vide, chaque mise à jour ajoute exactement une réponse sans toucher aux précédentes (250 points max par réponse), et elle se clôt à 5 réponses. Pas de suppression possible.
- Limite connue : le tirage se fait dans le navigateur, donc un élève très motivé pourrait retrouver les réponses avec la console. Pour un jeu entre étudiants, c'est acceptable ; on pourra passer le tirage côté serveur si besoin.

**Certificat de Challenge** (page Challenge) :
- Accès :
  - dès qu'un challenge est réussi (Étape 1 + Étape 2), un bouton « 🎓 Mon certificat » apparaît dans le panneau du challenge, et « 🎓 Certificat » dans l'historique pour les anciens challenges réussis ;
  - un message prévient au moment du financement.
- Le certificat :
  - image noire et or, au format d'un post LinkedIn ;
  - il indique le nom choisi par l'élève (modifiable, son pseudo par défaut), la taille du compte, les dates de validation des 2 étapes, la performance, la durée, un sceau « EDB · VALIDÉ » et le lien de vérification ;
  - il précise clairement « compte de démonstration : aucun capital réel engagé ».
- Boutons :
  - image PNG haute définition, PDF A4 paysage (fabriqué dans le navigateur, sans bibliothèque) ;
  - « Ajouter à mon profil », qui ouvre LinkedIn avec la certification préremplie (nom, organisme, date, lien et numéro) ;
  - « Publier un post », « Copier le lien ».
- **Vérification publique** :
  - le lien `…/paper-tape/?cert=<uid>.<code>` ouvre, même sans compte, une page « Certificat authentique ». Elle reprend pseudo, épreuve, dates, performance et durée, ou affiche « Certificat introuvable » ;
  - elle relit simplement le compte du trader, qui est déjà en lecture publique : rien de plus n'est stocké.
- Les challenges archivés gardent maintenant leur valeur au financement (`fundedValue`), pour afficher la performance sur les certificats des anciens challenges.

### Défi du jour plus juste, séances Replay longues, graphique activable au toucher sur mobile

Seul `index.html` change.

**Défi du jour : plus de contexte, moins de hasard**
- **150 bougies** visibles au lieu de 60 (90 sur petit écran).
- **L'actif et l'unité de temps sont affichés** : « Bitcoin (BTC) · Bougies 4 h · Horizon : 12 bougies = 2 jours ». Seule la date reste cachée, avec l'axe en %.
- **Outils d'analyse** sur le graphique (choix mémorisés) :
  - EMA 20, EMA 50 et volume, à afficher ou masquer ;
  - **vue d'ensemble** sur l'unité de temps supérieure (1 h → 4 h, 4 h → 1 jour, 1 jour → 1 semaine), touche V au clavier. La dernière bougie de cette vue est recalculée à partir des bougies visibles, pour ne jamais montrer la suite.
- **Fini les tirages à pile ou face** :
  - chaque jour, 15 graphiques candidats sont tirés, et seuls ceux où le prix a vraiment bougé (au moins 1 ATR sur les 12 bougies) sont retenus ;
  - les petits mouvements de bruit ne comptent plus.
- **Plus de temps pour analyser** : 30 s par graphique (avant 15 s), avec les secondes affichées. Une bonne réponse vaut toujours 100 points + un bonus de rapidité, jusqu'à 250.
- Le tirage change de version (`v2`) : les défis passés et ceux du jour sont tirés avec la nouvelle méthode.

**Replay : séance personnalisée jusqu'à 14 jours**
- Les durées proposées passent à 1 h, 4 h, 12 h, 1 j, 3 j et 7 j. Un champ « Autre » accepte n'importe quelle durée de 1 h à 14 jours, en heures ou en jours.
- **Chargement** : les bougies 1 min sont chargées en plusieurs morceaux de 1 000 (7 jours = 11 requêtes), avec un pourcentage de progression.
- **Affichage des longues séances** :
  - une séance de plus de 24 h démarre en 15 min, et une de plus de 4 jours en 1 h (on peut changer) ;
  - nouvelle unité de temps 4h ;
  - l'en-tête affiche les dates de début et de fin.

**Mobile : graphique activable d'un toucher** (interne et TradingView)
- **Avant d'être activé**, le graphique ne capte rien : faire glisser le doigt dessus fait défiler la page normalement. Un message « 👆 Touche pour manipuler le graphique » l'indique.
- **Activé d'un toucher**, la page est figée : on peut glisser, zoomer et pincer le graphique sans que le site bouge. Le widget est encadré et un bandeau « Graphique actif · touche en dehors pour faire défiler » s'affiche.
- **Toucher n'importe où en dehors du graphique** (ou le bandeau) libère le défilement. Changer de page le libère aussi.
- Sans effet sur ordinateur.

### Défi du jour : 30 bougies d'horizon, surtout en 15 min, et mode illimité EDB+

Seul `index.html` change.

- **Horizon plus long** :
  - on devine maintenant la direction **30 bougies** plus tard, au lieu de 12 ;
  - l'horizon est affiché en temps réel : « 30 bougies = 7 h 30 » en 15 min, « 30 h » en 1 h, « 5 jours » en 4 h ;
  - la révélation de la suite est un peu plus lente.
- **Unités de temps** : 15 min la plupart du temps (1 tirage sur 2), sinon 1 h, ou 4 h plus rarement. Le 1 jour n'est plus tiré. La vue d'ensemble d'un graphique 15 min passe en 1 h.
- Un graphique n'est retenu que si le prix a bougé d'au moins **1,5 ATR** sur les 30 bougies, pour éviter les fins à plat.
- Le tirage passe en version `v3` : les défis du jour et les archives sont tirés avec ces nouvelles règles.
- **Mode illimité (EDB+)** :
  - bouton « ♾ Jouer sans limite » dans le panneau de droite ;
  - les graphiques s'enchaînent sans fin, tirés au hasard par séries de 5 et préchargés à l'avance, avec un bouton « Arrêter » à chaque réponse ;
  - le compteur de bonnes réponses et la série en cours (🔥) restent affichés ;
  - à la fin, on voit le taux de réussite de la session, la meilleure série, le record et le total depuis le début, gardés sur l'appareil ;
  - hors classement, aucune écriture Firebase ;
  - les non-membres voient « 🔒 Débloquer avec EDB+ ».

### Plus d'indicateurs (graphique interne + Défi du jour), nouvel écran d'accueil du Défi, couleurs selon le thème

Seul `index.html` change.

- **Indicateurs partagés** (module `TA`, calculés dans le navigateur) :
  - sur le prix : MME 20 / 50 / 200, Bandes de Bollinger (20, 2) avec zone colorée, VWAP de séance (remis à zéro à minuit UTC) ;
  - sous le graphique : RSI 14 (niveaux 30 / 70) et MACD (12, 26, 9) avec son histogramme.
- **Graphique interne (terminal)** : nouvelles cases dans le menu « ƒx Indicateurs », rangées en 3 groupes (sur le prix, sous le graphique, affichage), et choix mémorisés.
  - Les panneaux RSI / MACD s'empilent sous le volume.
  - Le réticule descend dans les panneaux et leurs valeurs suivent la souris.
  - La légende affiche aussi BB et VWAP, et passe à la ligne sur petit écran.
- **Défi du jour** : les mêmes indicateurs en boutons au-dessus du graphique (choix mémorisés, rangée qui défile sur mobile), dans le graphique principal comme dans la vue d'ensemble.
  - Les indicateurs s'arrêtent à la dernière bougie visible, puis se prolongent pendant la révélation.
  - Le graphique s'agrandit quand RSI ou MACD sont affichés.
- **Nouvel écran d'accueil du Défi du jour** :
  - titre « 5 graphiques. 30 secondes chacun. » ;
  - mini-graphique animé : bougies qui apparaissent une à une, moyenne qui se trace, puis zone « ? » qui pulse entre ▲ et ▼ ;
  - les 5 cases du jour (✓ / ✗ si la partie a été interrompue) et un gros bouton « Lancer le défi → » ;
  - 4 repères : +100 par bonne réponse, +150 de bonus max, série 🔥, nombre de joueurs du jour ;
  - la liste des outils disponibles pendant la partie.
- **Couleurs selon le thème** : toute la page Défi du jour (boutons, chrono, zone « ? », cases, pastille du menu) suit maintenant la couleur du thème choisi (orange Ember, vert Sage, noir sur fond clair Ink, blanc Noir, or Gold, bleu Azure) au lieu d'être toujours dorée.

### Graphique interne par défaut, Long/Short dans l'en-tête, EMA 200 du Défi corrigée, FundedNext retiré

- **Graphique interne par défaut** : le terminal s'ouvre désormais sur le graphique interne (TradingView reste accessible via le sélecteur de source).
- **Long / Short rapide déplacé** : le bloc d'achat/vente rapide est maintenant dans l'en-tête du graphique, entre le nom de l'actif (ex. « BTC Bitcoin ») et le prix. Il reste visible et utilisable aussi en mode TradingView. Sur mobile, il passe sur sa propre ligne sous le nom et le prix.
- **Défi du jour : EMA 200 corrigée** :
  - avant, seules 50 bougies étaient chargées avant la zone visible, donc l'EMA 200 était fausse ou absente ;
  - maintenant, 250 bougies sont chargées (430 au total par graphique, une seule requête Binance), ce qui suffit pour une EMA 200 correcte dès la première bougie affichée ;
  - la vue d'ensemble (unité de temps supérieure) charge 400 bougies au lieu de 200 ;
  - les défis tirés restent identiques : le tirage utilise toujours l'ancienne fenêtre (constante `DAILY_PLAN_WARM = 50`) ;
  - si un actif est coté depuis trop peu de temps, le graphique est calé sur la bonne bougie de coupure, et les moyennes mobiles n'apparaissent qu'une fois assez d'historique réel disponible (pas de valeur inventée).
- **Ressources** : la carte FundedNext (prop firm) est supprimée, ainsi que son image.

### Défi du jour : 1 minute par graphique

- Le chrono passe de 30 secondes à **1 minute** par graphique (constante `DAILY_TIME = 60`), pour le défi du jour comme pour le mode illimité.
- Le bonus de rapidité reste plafonné à **+150** (100 + 150 × temps restant / 60 s), donc 250 points max par bonne réponse : les règles Firestore n'ont pas besoin d'être modifiées.
- Les textes de l'écran d'accueil (« 1 minute chacun ») sont mis à jour.

### Short / Long de l'en-tête : la quantité remplace le spread

- La case entre **Short** et **Long** affiche maintenant la **quantité de l'ordre** (ex. « 0.237778 BTC ») au lieu du spread.
- Elle vient de la quantité saisie sous les boutons si le champ est rempli, sinon du ticket : marge × levier ÷ prix (ou la taille en $ / en unités selon l'unité choisie).
- Elle se met à jour dès que la marge, la taille, l'unité ou le levier du ticket changent.

### Admin : réinitialiser le prop firm d'un trader

- Nouveau bouton **« Prop firm… »** dans Admin › Gérer › Réinitialiser. Il ouvre une fenêtre qui montre l'état du prop firm du trader et propose deux niveaux :
  - **Challenge en cours** : supprime le challenge actuel (compte prop, positions, ordres, statut). L'historique des tentatives, les comptes financés et les certificats sont gardés. Le trader peut relancer un challenge.
  - **Tout le prop firm** : en plus, efface l'historique des tentatives. Les comptes financés disparaissent alors du classement Prop firm et les certificats ne sont plus vérifiables. Les ouvertures de challenge 200k sont aussi remises à 0.
- Le classement Prop firm (`propRank`) est recalculé à partir de ce qui reste.
- Ne touche jamais au compte de trading normal, à l'investissement, aux quiz ni au reste du profil.
- Si le trader a l'appli ouverte, elle se recharge toute seule (même mécanisme que les autres remises à zéro admin).
- Aucune modification des règles Firestore.

### Replay réservé aux membres EDB+

- La page **Replay** est maintenant réservée aux membres EDB+ (et à l'essai gratuit de 24 h). Les autres voient la page d'adhésion habituelle, avec un texte propre au Replay.
- Cadenas sur l'onglet Replay dans le menu pour les non-membres.
- Replay ajouté à la liste des avantages EDB+ (tableau Gratuit / EDB+, tuiles « Tout est inclus », texte de l'essai 24 h).
- Si l'essai se termine pendant une séance, la séance s'arrête et la page d'adhésion s'affiche. Les records déjà enregistrés sont gardés.
- Aucune modification des règles Firestore : le Replay ne fait que lire des bougies Binance et enregistrer le record du trader.

### TP / SL déplaçables : plus de zone bloquée près du prix

- Avant, un TP ou un SL glissé sur le graphique interne s'arrêtait à 0,05 % du prix actuel, soit environ 40 $ sur BTC. Le Replay avait le même blocage.
- Maintenant, la ligne peut aller jusqu'à **un seul pas de cotation** du prix actuel (0,01 $ sur BTC, selon les décimales de l'actif). Elle reste toujours du bon côté du prix, pour ne pas se déclencher sur-le-champ.
- La saisie des TP/SL dans la fenêtre « TP / SL » n'avait pas ce blocage et ne change pas.

### Terminal : la page ne se bloque plus en descendant quand les widgets sont grands

- **Le problème** : un clic n'importe où dans un widget (bouton Long/Short, ticket, poignée de taille…) l'« activait ». Ensuite, tant que le curseur restait dessus, la molette faisait défiler son contenu ou zoomait le graphique au lieu de la page. Avec des widgets agrandis qui couvrent tout l'écran, impossible de descendre.
- **Activation** : un widget ne s'active plus que si on clique dans la zone qui défile ou zoome vraiment (le tracé ou l'axe des prix du graphique, ou une liste qui a du contenu à faire défiler). Les boutons, champs, en-têtes et poignées n'activent plus rien.
- **Butée** : quand la liste d'un widget activé arrive en bout de course, la molette fait aussitôt défiler la page, au lieu de rester accrochée à la liste pendant tout le geste du trackpad.

### Défi du jour : réponses enregistrées de façon fiable, plus de pop-up, plus d'emojis

- **Bug corrigé (partie absente du classement)** : si l'envoi d'une seule réponse échouait (coupure réseau, règles pas encore déployées…), toutes les réponses suivantes étaient refusées par le serveur. La partie restait alors « en cours » et n'apparaissait pas au classement du jour.
  - Maintenant, en cas d'échec, l'appli relit le serveur et renvoie les réponses manquantes une par une, avec de nouveaux essais automatiques (3 s, 6 s… jusqu'à 30 s).
  - Le classement se recharge dès que la partie est bien enregistrée.
- **Plus de pop-up** :
  - le message « Réponse non enregistrée… elle sera perdue » est supprimé ;
  - la fenêtre du navigateur « Quitter la page ? » ne s'affiche plus (un dernier envoi est quand même tenté) ;
  - l'état de la sauvegarde passe uniquement par la pastille en haut de l'écran (« ✓ Enregistré » / « Enregistrement… » / « ⚠ Non enregistré »), qui prend aussi en compte les réponses du Défi.
- **Plus d'emojis 🟩🟥** :
  - sur l'écran de résultat, ce sont maintenant des pastilles ✓ / ✕ dessinées en CSS, vertes ou rouges selon le thème ;
  - dans le texte à partager, ce sont des symboles ✓ / ✗.
- Rappel : les règles Firestore du Défi doivent être déployées (`firebase deploy --only firestore:rules`), sinon aucune réponse ne peut être enregistrée.

### Défi du jour : règle Firestore des réponses corrigée (⚠ redéployer les règles)

- **Symptôme** : la pastille restait sur « ⚠ Non enregistré » pendant toute la partie. La partie restait à 0 réponse côté serveur, donc absente du classement du jour.
- **Cause probable** : la règle vérifiait que les anciennes réponses étaient inchangées avec une tranche de liste `answers[0:n]`. Pour la toute première réponse, c'est la tranche vide `[0:0]`, et la règle échouait.
- **Correctif** : on vérifie maintenant avec `answers.hasAll(anciennes réponses)` plus le contrôle « exactement une réponse de plus ». Il reste impossible de modifier ou retirer une réponse déjà donnée.
- **À faire** : `cd ~/Documents/paper-tape-deploy && firebase deploy --only firestore:rules`.
- Si l'onglet du Défi est resté ouvert, les réponses en attente partent toutes seules au prochain essai (ou au clic sur la pastille).
- Diagnostic : au survol de la pastille « ⚠ Non enregistré », le code d'erreur du serveur s'affiche (ex. `permission-denied`).

### Graphique interne : outils de dessin (tendance, horizontale, verticale, Fibonacci)

- Nouvelle barre d'outils dans les réglages du graphique interne (masquée en mode TradingView) :
  - **ligne de tendance** : clic sur 2 points, ou cliquer-glisser ;
  - **ligne horizontale** : un clic, avec son prix affiché sur l'axe ;
  - **ligne verticale** : un clic ;
  - **Fibonacci** : clic sur 2 points ou cliquer-glisser. Le 1ᵉʳ point est le niveau 1, le 2ᵉ le niveau 0, comme sur TradingView. Seuls les niveaux 0 et 1 sont tracés, plus la golden zone 0,618 – 0,65 en doré, avec les prix affichés ;
  - **corbeille** : efface le dessin sélectionné, ou tous les dessins du marché (avec confirmation).
- **Modifier** : un clic sur un dessin le sélectionne et fait apparaître des poignées. On glisse le dessin pour le déplacer, une poignée pour changer un point. Suppr / ⌫ efface, Échap annule un tracé en cours.
- **Ancrage** : les points sont enregistrés en heure + prix, calés sur la bougie la plus proche. Les dessins restent en place quand on change d'unité de temps, de zoom ou qu'on fait défiler le graphique.
- **Stockage** : les dessins sont rangés par marché, sur l'appareil (localStorage). Aucun coût Firestore, mais ils ne se synchronisent pas entre l'ordinateur et le téléphone.
- Marche aussi au doigt sur mobile, une fois le graphique activé.

### Graphique en plein écran

- Nouveau bouton **plein écran** (icône ⛶) dans l'en-tête du widget Graphique. Il marche avec le graphique interne comme avec TradingView.
- **En plein écran** :
  - le graphique remplit tout l'écran, avec Short / Long, la quantité, les unités de temps, le zoom, les outils de dessin et les indicateurs ;
  - sur ordinateur et Android, c'est aussi le plein écran natif du navigateur ;
  - sur iPhone, le graphique remplit la fenêtre, car Safari n'autorise pas le plein écran natif d'une page.
- **Sortie** : bouton « Quitter », touche Échap (qui annule d'abord un dessin en cours), ou changement de page.
- La disposition des widgets n'est pas modifiée : le graphique reprend exactement sa place et sa taille.
- Sur mobile, le graphique est directement manipulable en plein écran, sans le « toucher pour activer ».

### Dessin : segment horizontal

- Nouvel outil **segment horizontal** dans la barre de dessin, entre la ligne horizontale et la ligne verticale. C'est un trait qui commence et s'arrête où on veut, mais qui reste toujours parfaitement horizontal.
- **Tracer** : clic sur le début puis sur la fin, ou cliquer-glisser. Le 2ᵉ point garde automatiquement le prix du 1ᵉʳ. Le prix est affiché sur l'axe.
- **Modifier** : glisser une poignée allonge ou raccourcit le trait (et le monte ou le descend en entier, sans jamais l'incliner). Glisser le trait le déplace en entier.

### Dessins : couleurs, rectangle, annuler / rétablir

- **Couleur de chaque dessin** : quand un dessin est sélectionné, une petite barre de style s'affiche en haut du graphique.
  - On choisit dans 9 couleurs, ou n'importe quelle couleur avec le sélecteur.
  - Pour le Fibonacci, on peut changer la couleur des lignes 0 / 1 et celle de la golden zone.
  - La dernière couleur choisie pour un outil devient celle des prochains dessins de cet outil.
- **Nouvel outil Rectangle** (toujours droit, côtés horizontaux et verticaux) :
  - tracé par clic sur 2 coins opposés, ou cliquer-glisser ;
  - 4 poignées aux coins pour le modifier ;
  - réglages : couleur du contour, rempli ou vide, couleur du fond et opacité du fond ;
  - vide, il ne bloque pas le défilement du graphique à l'intérieur.
- **Annuler / rétablir** :
  - Ctrl+Z / ⌘Z annule, Ctrl+Maj+Z / ⌘⇧Z / Ctrl+Y rétablit ;
  - concerne création, suppression (même « tout effacer »), déplacement, modification et changement de couleur ;
  - l'historique est propre à chaque marché (100 étapes) ;
  - inactif quand on tape dans un champ.

### Golden zone 0,618 – 0,786, étiquettes de prix sur l'axe, VWAP hebdo

- **Fibonacci** : la golden zone va maintenant de **0,618 à 0,786** (au lieu de 0,65). Ses deux bornes ont leur étiquette sur l'axe des prix, façon TradingView : le niveau (« 0.618 », « 0.786 ») et le prix de l'actif à ce niveau, dans la couleur de la zone. Les Fibonacci déjà tracés passent automatiquement à 0,786.
- **VWAP** : étiquette sur l'axe des prix avec le nom (« VWAP ») et sa valeur actuelle, dans sa couleur. Elle s'affiche quand la ligne est dans la partie visible du graphique.
- **Nouveau : VWAP hebdo** (menu ƒx Indicateurs, couleur rose) :
  - remis à zéro chaque lundi à 00:00 UTC ;
  - même calcul que le VWAP de séance (prix typique × volume), avec la même étiquette d'axe (« VWAP W ») ;
  - sa valeur apparaît aussi dans la légende en haut à gauche.

### Bas de page : plus de « retour en arrière » en scrollant

- **Problème** : tout en bas d'une page (surtout le Terminal), dès qu'un widget rapetissait un instant en se mettant à jour, la page raccourcissait et le navigateur remontait le défilement. Exemples : carnet d'ordres avec moins de niveaux, liste rechargée, graphique redessiné. Ça donnait un « roll back » à chaque mise à jour.
- **Correctif** : tant qu'on est en bas de la page, la hauteur de la zone principale ne peut plus diminuer. Le verrou est retiré dès qu'on remonte un peu, qu'on change de page ou qu'on redimensionne la fenêtre.
- Test : une page qui raccourcit de 250 px pendant qu'on est en bas ne bouge plus (avant : remontée de 250 px).

### Terminal : les 3 colonnes finissent sur la même ligne

- Sur grand écran (plus de 1080 px), le dernier widget de chaque colonne s'étire jusqu'au bas de la colonne la plus haute. Par défaut, c'est Marchés à gauche, Ticket d'ordre au centre et Performance à droite : leurs bas sont parfaitement alignés.
- **Marchés** profite de la place : la liste s'allonge et montre plus de marchés au lieu de s'arrêter à 420 px. Elle défile toujours si elle est plus longue que la place.
- **Mise à jour automatique** : l'alignement suit les changements, par exemple un widget masqué ou déplacé, ou un ticket qui grandit en ordre limite. Ce sont alors les nouveaux derniers widgets qui s'étirent.
- **Exceptions** : un widget dont on a réglé la hauteur à la main garde sa hauteur. Sur mobile et petit écran (une seule colonne), rien ne change.

### Dessins : trait continu, pinceau, texte, texte sur les dessins

- **Trait continu** (nouvel outil) :
  - chaque clic pose un point et démarre aussitôt un nouveau trait collé au précédent ;
  - double-clic (ou Entrée) pour terminer, Échap pour annuler ;
  - une fois tracé, chaque point a sa poignée pour le déplacer.
- **Pinceau** (nouvel outil) : maintenir le clic (ou le doigt) et dessiner à main levée. Le tracé est libre, sans calage sur les bougies, et il suit le graphique quand on zoome ou change d'unité de temps.
- **Texte** (nouvel outil) :
  - un clic là où écrire ; la zone de saisie s'ouvre directement dans la barre de style ;
  - choix de la taille (11 à 26) et de la couleur ;
  - on le déplace en le glissant.
- **Écrire sur un dessin** : la barre de style de chaque dessin a un champ « Écrire dessus… ».
  - Le texte s'affiche dans le coin haut-gauche d'un rectangle, au-dessus d'une ligne horizontale, de tendance, d'un segment ou d'un trait, en haut d'une ligne verticale, et au-dessus du niveau 0 d'un Fibonacci.
  - Il prend la couleur du dessin.
- Tout est annulable avec ⌘Z / Ctrl+Z. Quand on tape dans un champ de texte, Suppr / ⌫ efface les lettres, pas le dessin.

### Terminal : colonne de droite plus étroite par défaut

- Largeur par défaut de la colonne de droite (Compte, Positions, Ordres, Historique, Performance) : **290 px** au lieu de 340 px. Le graphique et le ticket gagnent 50 px.
- Les cartes Compte / Performance passent alors sur une ligne par chiffre (libellé à gauche, valeur à droite), toujours lisibles.
- Ne change que le réglage par défaut. Un trader qui a déjà élargi ou réduit la colonne garde sa largeur ; un double-clic sur la gouttière la remet à la nouvelle valeur par défaut.

### Terminal : fin du « retour en arrière » en scrollant au-dessus d'un widget

- **Cause** : quand la souris passait au-dessus d'une liste qui défile (Historique récent dans la colonne de droite, Marchés…), la molette était interceptée et le défilement de la page rejoué en JavaScript (`window.scrollBy`). Pendant ce temps, le navigateur animait déjà son propre défilement doux : les deux se contrariaient et la page revenait en arrière.
- **Correctif** :
  - la page défile maintenant toujours nativement, sans JavaScript ;
  - à la souris, tant qu'un widget n'a pas été activé d'un clic, ses listes (Historique, Marchés, widgets à hauteur fixe) ne défilent pas, donc la molette passe directement à la page ;
  - un clic dans la liste l'active et la molette fait alors défiler la liste, comme avant ;
  - au doigt (mobile/tablette), rien ne change.
- L'Historique récent n'empêche plus la page de prendre le relais quand on arrive en bas de la liste (`overscroll-behavior: contain` retiré).

### Mode rattrapage : compte à 0 → 5 000 $ hors classement

- **Déclenchement** : le compte normal tombe à 0, c'est-à-dire aucune position ouverte et moins de 10 $ de cash. Le trader passe alors en **mode rattrapage** :
  - il reçoit un compte de **5 000 $** ;
  - ses ordres limites en attente sont annulés ;
  - une fenêtre lui explique les règles.
- **Règles pendant le rattrapage** :
  - **hors classement** : il n'apparaît ni au classement général ni au classement de la semaine ;
  - **levier x10 maximum** (le curseur et les boutons du ticket sont plafonnés) ;
  - s'il retombe à 0, il **repart à 5 000 $** (tentative n°2, n°3…).
- **Sortie** : à **+5 % (5 250 $)**, positions fermées, il récupère automatiquement ses **100 000 $** de départ et revient au classement. Si l'objectif est atteint avec des positions encore ouvertes, un bouton « Encaisser et récupérer 100 000 $ » ferme tout et valide.
- **Bandeau** en haut de l'écran pendant le rattrapage : montant, levier max, n° de tentative, barre de progression vers 5 250 $.
- **PnL de la semaine** : les 5 000 $ et les 100 000 $ redonnés ne comptent pas comme des gains (`weekStartEquity` est décalé du même montant).
- **Champ Firestore** `recovery` sur le document du trader : `{active, attempts, startedAt, restores, lastRestoredAt}`. Remis à zéro par les réinitialisations admin « Trading » et « Tout le compte ».
- Ne concerne que le compte normal, jamais le compte Challenge Prop Firm.
- Aucune modification des règles Firestore ni des Cloud Functions.

### Graphique interne : ordre limite en brouillon (entrée + TP + SL à glisser)

- Le menu « + » du graphique (Long limite / Short limite) ne place plus l'ordre directement. Il pose un **brouillon** composé de trois lignes :
  - **entrée** (orange), avec la quantité ;
  - **TP** (vert), avec le gain en $ et le ratio en R ;
  - **SL** (rouge), avec la perte en $.
- Les zones TP et SL sont légèrement colorées. La proposition par défaut est à **2R**.
- **Glisser l'entrée** déplace tout le bloc : le R:R est conservé, et l'entrée reste du bon côté du marché.
- **Glisser le TP ou le SL** fonctionne comme sur une position ouverte : il suffit de rester à un pas de cotation de l'entrée.
- **« Placer »** envoie l'ordre limite avec son TP et son SL ; les TP/SL saisis dans le ticket ne sont pas touchés. **✕** ou **Échap** abandonne le brouillon.
- Les **ordres limites en attente** affichent maintenant aussi leurs lignes TP / SL, que l'on peut glisser comme sur une position.
  - Déplacer l'ordre déplace son TP et son SL avec lui.
  - « + TP » / « + SL » permet d'ajouter une jambe manquante.
- Aucune modification des règles Firestore ni des Cloud Functions.

### Défi du jour : 4 nouveaux modes, thème du jour, confiance, classements par mode

- **Onglets de modes** sous l'en-tête : Classique (inchangé, 5 × 1 min), Order flow, Fondamental, Analyse, Défi de la semaine.
- **Order flow** (3 × 2 min) : graphique crypto avec panneaux **Delta** et **CVD**, et **profil de volume** (acheteurs / vendeurs, POC, value area).
  - Le volume acheteur vient du champ « taker buy volume » des bougies Binance.
  - Les graphiques avec divergence prix / CVD sont choisis en priorité.
- **Fondamental** (3 annonces × 90 s) : vraies annonces macro, avec la réaction du BTC sur 4 h en bougies de 15 min.
  - Annonces couvertes : 36 CPI, 18 décisions de la Fed, 3 rapports emploi (NFP).
  - Le joueur voit le précédent, le consensus et le chiffre publié, mais pas la réaction.
  - Les chiffres sont dans `DX_CPI` / `DX_FOMC` / `DX_NFP` (index.html), saisis de mémoire : **à vérifier**.
- **Analyse** (2 × 5 min) : vues 1 jour / 4 h / 1 h.
  - Étape 1 : structure 4 h (haussière, baissière ou range, d'après les sommets et creux).
  - Étape 2 : trade (Long / Short / Pas de trade), stop et objectif à glisser sur le graphique.
  - Le trade est rejoué sur les 72 h suivantes. Si stop et objectif sont touchés dans la même bougie, le stop compte.
  - Note : +50 pour la structure, plus R × 100 (de −1 R à +5 R).
- **Défi de la semaine** : un moment historique par semaine ISO, sur le même moteur que l'analyse, 15 min. 12 cas en rotation : Covid 2020, Chine 2021, Terra/UST, The Merge, FTX, SVB, ETF bitcoin, carry trade yen, élection 2024, Fed déc. 2024, « Liberation Day », liquidations d'octobre 2025.
- **Thème du jour** (7 thèmes en rotation : Dow, Wyckoff, SMC, VWAP / profil, order flow, momentum, supports / résistances) :
  - une fiche théorie dépliable ;
  - après chaque graphique, **dans tous les modes, classique compris** : une lecture calculée sur les bougies visibles (structure HH/HL, spring / upthrust, BOS / CHoCH, liquidité, FVG, POC / VWAP ancré, divergences RSI, niveaux S/R), dessinée sur le graphique, avec « biais confirmé / contredit ».
- **Confiance x1 / x2 / x3** en Order flow et Fondamental : si juste, gain × confiance ; si faux, −50 × (confiance − 1).
- **Classements** : onglets Classique, Order flow, Fondamental, Analyse, Général et Semaine. Le Général est calculé côté client : somme des scores du jour de chaque mode, ramenés sur 100.
- **Firestore** : nouvelle collection `dailyx/{clé}/plays/{uid}`, avec clé `AAAA-MM-JJ_of|fd|an` ou `AAAA-Wss_wk`. Nouvelle règle dans `firestore.rules`, à déployer avec `firebase deploy --only firestore:rules`. Le défi classique, sa règle et les séries 🔥 ne changent pas.

### Protection contre la copie du site et du contenu EDB+

Le code d'une page web est toujours copiable. La protection porte donc sur ce qui vit sur le serveur, à quatre niveaux.

**1. Règles Firestore** (`firestore.rules`, à déployer)
- `edbTrades` et `edbAnalyses` ne sont lisibles **que par un membre EDB+ ou un admin**. La fonction `isPlus()` vérifie sur le document du trader :
  - `edbPlus == true` **et** `edbPlusUntilTs` absent ou encore dans le futur ;
  - **ou** essai gratuit en cours (`edbPlusTrialStartedAt` + 24 h) ;
  - **ou** `isAdmin`.
- Une copie du site qui retire la barrière dans la page ne lit donc rien : c'est Firestore qui refuse.
- `edbplusChats` : chaque conversation n'est lisible que par le trader concerné et les admins. Avant, tout compte connecté pouvait la lire.
- `edbPlusUntilTs` est protégé comme `edbPlus` : un trader ne peut pas le modifier.
- **Cloud Function Stripe** (`functions/index.js`) : elle écrit maintenant aussi `edbPlusUntilTs`, la date de fin au format Timestamp. Les règles Firestore ne savent pas comparer la date en texte (`edbPlusUntil`).
  - À redéployer : `firebase deploy --only functions`.
  - Les membres payés **avant** ce changement n'ont pas `edbPlusUntilTs` : ils gardent l'accès jusqu'à leur renouvellement, ou jusqu'à ce qu'un admin retire EDB+.
- L'activation manuelle par un admin efface aussi `edbPlusUntilTs`.

**2. Firebase App Check** (empêche une copie hébergée ailleurs d'utiliser la base)
1. Créer une clé **reCAPTCHA v3** sur https://www.google.com/recaptcha/admin.
   - Domaines autorisés : `<ton-pseudo>.github.io`, ton domaine perso s'il y en a un, et `localhost`.
   - Copier la **clé du site** (publique) et la **clé secrète**.
2. Dans la console Firebase, aller dans **App Check** → **Apps** → l'app Web, choisir le fournisseur reCAPTCHA v3 et coller la **clé secrète**.
3. Dans `index.html`, coller la **clé du site** dans `const APP_CHECK_SITE_KEY = "";`, puis pousser sur GitHub.
4. Dans la console Firebase, aller dans **App Check** → **APIs** → **Cloud Firestore**. Laisser 1 à 2 jours en mode « Surveillance » pour vérifier que presque toutes les requêtes sont « vérifiées », puis cliquer sur **Imposer** (Enforce). Faire de même pour **Storage**.
   - Ne pas l'imposer sur Cloud Functions : le webhook Stripe n'envoie pas de jeton App Check.
5. En local, la console du navigateur affiche un jeton de débogage. Il faut l'ajouter dans **App Check** → **Gérer les jetons de débogage**.

**À faire aussi dans les consoles**
- **Firebase Authentication** → **Paramètres** → **Domaines autorisés** : ne garder que ton domaine GitHub Pages, ton domaine perso et `localhost`. La connexion Google est alors refusée sur une copie.
- **Google Cloud Console** → **API et services** → **Identifiants** → la clé « Browser key » de Firebase → **Restrictions relatives aux applications** → **Sites Web (référents HTTP)** :
  - y mettre `https://<ton-pseudo>.github.io/*`, ton domaine perso `/*` et `http://localhost/*` ;
  - ne pas restreindre les API, sinon la connexion casse.

**3. Licence**
- Fichier `LICENSE` (« Tous droits réservés ») à la racine du dépôt.
- En-tête de copyright dans `index.html`, mention discrète en bas à gauche de l'appli.
- Nouvel article 11 « Propriété intellectuelle » dans les conditions d'utilisation. `TERMS_VERSION` n'a pas été changé, donc pas de nouvelle acceptation demandée. Le passer à la date du jour si tu veux la faire réaccepter à tout le monde.

**4. Dépôt GitHub privé (facultatif)**
- Demander le **GitHub Student Developer Pack** (education.github.com/pack) avec l'adresse de l'école. Il inclut GitHub Pro, qui permet GitHub Pages sur un dépôt privé.
- Ensuite : **Settings** → **General** → **Danger Zone** → **Change visibility** → **Private**. Vérifier dans **Settings** → **Pages** que le site est toujours publié.
- Le code reste visible dans le navigateur de chaque visiteur : c'est un frein, pas une protection. Les vraies protections sont les niveaux 1 et 2.
- Les cours, quiz et connaissances sont écrits dans `index.html` : un utilisateur technique peut les lire dans le code source. Pour les protéger aussi, il faudrait les déplacer dans Firestore, derrière `isPlus()`.

### Formation (cours + quiz) déplacée dans Firestore

- Le texte des **8 cours** et des **100 questions** n'est plus dans `index.html`. Il est dans Firestore : collection `edbContent`, un document par cours, contenant le quiz et la fiche en JSON.
- Cette collection n'est lisible que par un **membre EDB+ ou un admin** (`isPlus()`), et seuls les admins peuvent y écrire.
- Dans `index.html` ne restent que des squelettes : titres, intros, nombre de questions et de sections, temps de lecture. Ils servent au paywall, aux compteurs et aux classements des quiz.
- Le vrai contenu se charge à l'ouverture de l'onglet Quiz / Connaissances. Un non-membre ne reçoit rien.
- Fichier source : **`formation-edb.json`**, à garder dans `paper-tape-deploy/` et **pas dans `site-github/`**.
- **Mise en ligne** : Admin → Publier → **Formation** → « Importer formation-edb.json ». Une confirmation est demandée et la version en ligne est remplacée.
- **Modifier un cours** : « Exporter la version en ligne », éditer le JSON, puis le réimporter.
- **Ordre de déploiement**, sinon les membres voient « formation pas encore publiée » entre deux étapes :
  1. `firebase deploy --only firestore:rules` ;
  2. pousser `index.html` ;
  3. importer le fichier tout de suite.
- Les photos des cartes (`KNOWLEDGE_SHOTS`) restent dans `index.html` : ce sont des illustrations, pas du contenu.

### Défi du jour (Analyse / Semaine) : TP / SL sans butée + zoom vertical

- Avant, le stop et l'objectif se bloquaient au bord du graphique.
- Maintenant, si on glisse une ligne **au-delà du haut ou du bas** du graphique, l'échelle s'élargit toute seule et la ligne suit. Plus on s'éloigne du bord, plus ça défile vite. On peut donc placer un stop ou un objectif aussi loin que l'on veut.
- **Zoom vertical** : boutons **− / +** à côté des unités de temps, et bouton **Auto** pour revenir à l'échelle automatique. Sur le pavé tactile du Mac, le pincement marche aussi. Le zoom est remis à zéro à chaque graphique.
- L'échelle des prix ne descend plus sous 0.
- **Correctif : le graphique ne s'écrase plus.** L'échelle suit les **bougies**, pas le stop / l'objectif.
  - Une ligne hors de l'écran devient une **étiquette collée au bord** (« ↓ SL −1 R 97,22 »), sans ligne. On la saisit directement depuis le bord pour la ramener.
  - Si on agrandit l'échelle en glissant hors du graphique, elle reste agrandie après le relâcher. Le bouton **Auto** recadre sur les bougies.

### Défi du jour : nouvelle mise en page (exercices inchangés)

- **En-tête unique** regroupant le titre, une barre de stats compacte (série, record, prochain défi), le **rail des modes** et le **thème du jour**.
- **Cartes de mode** : icône, format et statut en direct — « À jouer », « En cours · n/N » ou « ✓ points ». Le mode actif est souligné.
- **Pendant une partie**, l'en-tête se réduit au rail des modes et au thème, pour que la partie remonte en haut de l'écran.
- **Intros des modes avancés** sur deux colonnes : texte et règles à gauche, illustration à droite (flux d'ordres, annonce macro, trade en R, cas historique de la semaine).
- **Colonne de droite** plus compacte. Les onglets du classement deviennent un sélecteur segmenté.
- **Mobile** : le rail des modes défile horizontalement et l'en-tête ne déborde plus.
- **Corrigé** : dans les règles des intros, le texte en gras prenait le style des pastilles. Dans le mode Order flow, le texte d'aide indiquait le profil de volume « à droite », il est maintenant « à gauche ».

### Graphique sur mobile : menu Indicateurs et bandeau « Graphique actif »

- **Menu ƒx Indicateurs** : il est maintenant placé dans l'écran (position fixe, recalé à gauche et à droite, avec défilement interne si la liste est longue). Avant, sur mobile, il sortait par la gauche et la liste était coupée.
- **Bandeau « Graphique actif »** :
  - il ne s'affiche plus que **2,6 s** à l'activation, sur une seule ligne et plus petit, puis disparaît ;
  - pendant ce temps, un **contour orange** autour du graphique indique qu'il est actif ;
  - toucher en dehors libère toujours le défilement de la page.

### Correctif : « Jouer sans limite » et Archives depuis les nouveaux modes

- Lancé depuis un onglet Order flow, Fondamental, Analyse ou Semaine, le mode illimité (EDB+) plantait et rien ne s'affichait (« Cannot set properties of null »). Même problème pour les Archives.
- Ces deux fonctions utilisent le moteur du défi classique : elles repassent maintenant d'abord sur l'onglet **Classique**, puis lancent la partie.
- Si une partie d'un autre mode est en cours, un message demande de la terminer d'abord.
- Le texte du panneau précise désormais « au format classique ».

### Défi du jour : « Jouer sans limite » dans tous les modes (EDB+)

- Le mode illimité existe maintenant aussi pour **Order flow, Fondamental, Analyse et Semaine**, en plus du Classique.
  - Order flow et Analyse : de nouveaux graphiques tirés au hasard à chaque série.
  - Fondamental : les annonces de la liste dans un ordre aléatoire.
  - Semaine : les 12 cas historiques, au hasard.
- Où le lancer :
  - le bouton « ♾ Jouer sans limite » sous la présentation de chaque mode ;
  - « ♾ Continuer sans limite » sur le résultat du jour ;
  - le panneau « Mode illimité » de la colonne de droite, qui suit l'onglet choisi.
- **Hors classement** : rien n'est écrit dans Firestore. Les statistiques (réponses justes, record de série, points) sont gardées sur l'appareil, par mode, dans `paperTapeDxInfinite`.
- Même partie que d'habitude (confiance, trade en R, lecture du thème après chaque graphique). Des boutons « Arrêter », « Relancer » et « ← Défi du jour » sont ajoutés.
- Réservé aux membres EDB+ ; un non-membre est renvoyé vers la page EDB+.

### Images sorties de index.html (dossier `img/`)

- Les 21 images qui étaient intégrées dans le code (13 aperçus de Ressources et 8 visuels des cours) sont maintenant des fichiers `.webp` dans **`site-github/img/`**.
- `index.html` passe de **2,7 Mo à 1,76 Mo**. Le premier chargement compressé passe d'environ 1,22 Mo à **477 Ko** (−61 %). Les images ne se téléchargent que sur les pages qui les affichent et restent en cache d'une visite à l'autre.
- Chaque lien d'image porte `?v=<empreinte>` : si une image change, le navigateur ne garde pas l'ancienne.
- **À pousser sur GitHub avec `index.html` : le dossier `img/` entier.** Sans lui, les aperçus et les visuels des cours n'apparaissent pas.

### Graphique interne : nouveaux indicateurs et nouvelles unités de temps

- **Paramètres du VWAP** (sous-menu visible dès qu'un VWAP est coché) : « Masquer la jonction entre deux séances » (le trait est coupé au changement de séance au lieu d'être relié par une verticale) et « Bandes d'écart-type (±1σ, ±2σ) ».
- **Nouveaux indicateurs** sur les bougies : Supertrend (10, 3), Profil de volume de la zone visible (avec POC), Plus haut / bas de la veille + ouverture du jour. Sous le graphique : Stochastique (14, 3, 3), ATR 14, OBV.
- **Unités de temps** : 1m, 5m, 15m, **30m**, 1h, **4h**, **1J**, **1S**. Axe du temps en dates sur 1J / 1S, compte à rebours en jours (« 1j 17h07 ») sur 1S. Le VWAP de séance et la veille/ouverture sont masqués en 1J et 1S (une bougie contient déjà la séance), le VWAP hebdo en 1S.
- Plusieurs panneaux sous le graphique : la zone grandit sur mobile au lieu d'écraser les bougies ; les panneaux ne dépassent jamais la moitié de la hauteur.
- Étiquettes de l'axe des prix (VWAP, PDH, POC…) écartées les unes des autres et de l'étiquette du dernier prix : plus de chevauchement.

### Correctif : stop « break-even » déclenché sans que le prix touche le niveau

- **Rattrapage hors ligne** : chaque TP/SL retient l'heure où il a été posé ou déplacé (`tpAt` / `slAt`). Au retour dans l'appli, les bougies antérieures à cette heure ne sont plus comparées au nouveau niveau. Avant, un stop remonté au point d'entrée après une baisse pouvait être « touché » par cette baisse rejouée avec le nouveau niveau, puis exécuté pile au prix du stop.
- **Fenêtre Breakeven** : la vérification utilise le prix de sortie réel (bid pour un long, ask pour un short), le même que celui qui déclenche le stop, au lieu du mark. Elle est refaite au moment du clic : si le prix est repassé sous le niveau pendant que la fenêtre était ouverte, rien n'est modifié et un message l'explique.

### Graphique interne : footprint, VWAP / profil ancrés, profil par séance

- **Footprint** (Indicateurs → Footprint) : pour chaque bougie, les volumes vendeurs (à gauche) et acheteurs (à droite) à chaque niveau de prix, avec le POC de la bougie encadré. La légende affiche le delta et le volume de la bougie survolée.
  - Données : chaque transaction. Marchés Binance : historique récupéré par `aggTrades` (48 pages de 1 000 en spot, 24 en perp, pour rester sous les limites de l'API), puis flux en direct `@aggTrade`. Marchés Hyperliquid : flux `trades` en direct seulement (pas d'historique public). Une bougie commencée avant le début des données est encadrée en pointillés (volumes incomplets).
  - **Déséquilibres** : achats d'un niveau ≥ 300 % des ventes du niveau juste en dessous (et inversement), cases cerclées. **3 déséquilibres empilés** = zone prolongée vers la droite jusqu'à ce qu'une bougie la traverse (support / résistance).
  - **Absorption (A)** : gros achats agressifs dans le haut de la bougie mais clôture dans le bas (ou l'inverse), sur un plus haut / plus bas des 5 bougies précédentes. **Épuisement (É)** : volume qui s'éteint sur les 3 derniers niveaux vers l'extrême.
  - Activer le footprint resserre la vue sur une dizaine de bougies. Le zoom peut alors descendre à 6 bougies. Les chiffres s'affichent quand ils tiennent dans les cases ; sinon, cases colorées seulement.
- **VWAP ancré** et **Profil de volume ancré** : deux nouveaux outils dans la barre de dessin. Le VWAP part d'un clic sur une bougie. Le profil se trace entre deux bougies, avec POC et value area 70 %. Les deux sont déplaçables, recolorables et supprimables comme les autres dessins.
- **Profil de volume par séance (jour)** : un histogramme au début de chaque journée (UTC), avec POC et value area sur la journée. Le profil « zone visible » existant reste disponible. Les profils utilisent le volume exact par prix quand le footprint couvre les bougies.

### VWAP ancré : aperçu en direct pendant le placement

- Dès qu'on choisit l'outil VWAP ancré, la courbe apparaît depuis la dernière bougie et suit le curseur bougie par bougie (jamais au-delà de la dernière bougie). Le clic fixe l'ancre ; Échap annule.
- Au doigt : l'ancre suit le doigt tant qu'il est posé et se fixe au relâchement.
- Sur mobile, choisir un outil de dessin active directement le graphique (plus besoin de le toucher une première fois).

### Graphique interne : CVD, footprint réservé EDB+, taille de ligne, panneau Indicateurs déplaçable

- **CVD** (sous le graphique) : delta cumulé acheteurs − vendeurs depuis la première bougie visible, ligne du zéro en pointillés. Delta exact quand le footprint couvre la bougie, sinon volume « taker buy » des bougies Binance (nouveau champ `bv`), sinon estimation selon la place de la clôture dans la bougie (marchés Hyperliquid) : l'étiquette affiche alors « CVD (estimé) ».
- **Footprint réservé aux membres EDB+** (et à l'essai de 24 h) : badge EDB+ dans le menu ; sans adhésion, la case ne s'active pas et propose « Découvrir EDB+ ». Si l'adhésion expire, le footprint se coupe tout seul. Restriction côté page uniquement : les données viennent des API publiques de Binance / Hyperliquid.
- **Taille de ligne du footprint** réglable par marché (Paramètres du footprint → Taille de ligne, en prix ; vide ou « Auto » = automatique, la valeur auto est affichée en gris). Arrondie au pas des données (0,5 $ sur BTC). Si elle est trop fine pour le zoom, le réglage auto reprend le temps de dézoomer.
- **Panneau Indicateurs** : en-tête avec poignée (glisser pour le déplacer, double-clic pour le remettre sous le bouton), bouton réduire (–) et fermer (×). Redimensionnable à la souris (coin bas-droit). Position, taille et état réduit retenus. Une fois déplacé, il ne se ferme plus en cliquant sur le graphique (bouton × ou Échap).

### Footprint : historique allongé (bougies d'une seconde)

- Marchés Binance spot (BTC, ETH, SOL, XRP…) : au-delà des transactions exactes (dernières dizaines de minutes), le footprint est complété avec les bougies d'une seconde de Binance (`klines?interval=1s`). Le volume acheteur / vendeur de chaque seconde est exact ; seule sa répartition entre les prix de la seconde est approximée (à parts égales entre le plus bas et le plus haut, pas de 2 $ sur BTC).
- Chargement au fur et à mesure : quand des bougies visibles ne sont pas encore couvertes (défilement vers la gauche, dézoom, unité de temps plus grande), 8 requêtes de 1 000 s (≈ 2 h 15) à la fois, jusqu'à 24 h en arrière. Poids API faible (2 par requête).
- Repérage : mention « Exact depuis HH:MM · avant : approx. (1 s) » en bas à droite du graphique, et « (approx.) » dans la légende de la bougie survolée. Pas de repères A / É sur les bougies approximées (trop imprécis) ; les déséquilibres restent affichés. Le CVD et les profils de volume en profitent (delta exact par seconde).
- Non disponible pour HYPE (perp Binance) ni les marchés Hyperliquid : pas de bougies d'une seconde sur ces API.

### Graphique interne : TPO (Market Profile), réservé EDB+

- Indicateurs → Market Profile → **TPO** : remplace les bougies par un profil en lettres par séance (journée UTC). Une lettre par bougie (A–Z puis a–z) : l'unité de temps choisit la période (5m, 15m, 30m conseillé, 1h). En activant le TPO, le graphique passe en 30m si besoin et montre environ une journée et demie.
- Les lettres de chaque ligne de prix sont tassées vers la gauche à partir du début de la séance : le profil tient dans la largeur de sa journée, donc le zoom, le défilement et l'axe du temps fonctionnent comme d'habitude. Trop dézoomé pour lire les lettres : barres colorées.
- Repères : POC (orange), value area 70 % des TPO (bleu, méthode des deux lignes), IB = plus haut / bas de la première heure (barre cyan), single prints (fond violet), ouverture (trait blanc) et clôture (trait orange) à gauche de la séance. Séance en cours : étiquettes POC / VAH / VAL sur l'axe. POC des séances précédentes jamais revisités (« naked POC ») prolongés en pointillés jusqu'à ce qu'une bougie les touche, avec étiquette nPOC (3 au plus).
- Taille de ligne réglable par marché (Paramètres du TPO), comme pour le footprint.
- Réservé EDB+ (badge, case bloquée sinon). TPO et footprint ne s'affichent pas ensemble : activer l'un désactive l'autre.

### Taille de ligne (footprint et TPO) + panneau Indicateurs réduit

- Taille de ligne : boutons − / + de part et d'autre du champ (valeur précédente / suivante dans la suite 1, 2, 2,5, 5 × 10ⁿ, en partant de la valeur choisie ou de l'auto), en plus de la saisie directe et du bouton Auto. Footprint : arrondie au pas des données (0,5 $ sur BTC). Plafonds relevés avant le retour à l'auto : 1 500 lignes à l'écran pour le footprint, 1 200 pour le TPO.
- Panneau Indicateurs : s'il est réduit puis fermé, il se rouvre en grand.

### TPO : bouton à côté du graphique, modes, couleurs, poor high / low

- Le TPO quitte le menu Indicateurs : il devient un 3e bouton à côté de **Graphique** (ex-« Interne ») et **TradingView**. Un clic l'active ; un nouveau clic (ou la roue crantée qui apparaît à côté) ouvre ses réglages. « Graphique » revient aux bougies.
- **Modes** : Déplié (chaque lettre à l'heure de sa bougie), Replié à gauche, Replié à droite. **Affichage** : Lettres ou Blocs (carrés, comme sur TradingView / ATAS).
- **Couleurs**, comme les couleurs des bougies : thèmes Paper Tape, Gris / rouge, Couleur par période (dégradé selon l'heure), Monochrome, et Perso — chaque couleur (POC, value area, hors value area, single prints, IB, poor high / low) se change avec un sélecteur.
- **Poor high / poor low** (PH / PL) : extrême de séance touché par au moins 2 périodes (pas de queue de single prints = enchère inachevée). Trait plein prolongé jusqu'à ce que le prix le dépasse, étiquette sur l'axe (2 au plus).
- Options : POC non revisités (nPOC), étiquettes POC / VAH / VAL au bout des lignes de chaque séance. Taille de ligne avec − / + / Auto.

### Actualités ouvertes à tous

- La page News n'est plus réservée à EDB+ : plus de paywall, plus de cadenas dans la navigation, chargement automatique pour tout le monde.
- Retirée des listes EDB+ (page EDB+, comparatif, essai 24 h, messages d'activation admin, liens membres). À la place, EDB+ met en avant **Footprint, TPO & order flow** (nouvelle entrée `orderflow` dans EDB_PLUS_FEATURES, tuile de la page EDB+).

### TPO : couper / fusionner les profils, TPO épuré

- **Menu d'un profil** (clic sur un profil, clic droit sur ordinateur ; sur téléphone, toucher d'abord le graphique pour l'activer) : Couper le profil à cette lettre · Fusionner avec le profil précédent · Fusionner avec le profil suivant · Annuler toutes les fusions et coupures · Déplier / Replier ce profil · Annuler la dernière coupure · Annuler la dernière fusion · Prix (POC / VAH / VAL sur l'axe, étiquettes au bout des lignes, POC non revisités, poor high / low).
- Fusionner fait grossir le profil (deux journées ou plus = un seul profil, lettres qui continuent). Les coupures et fusions sont retenues par marché (`chartInd.tpoEdits` : coupures en plus, débuts de journée supprimés, historique pour annuler, profils dépliés).
- Réglages : modes « Replié à gauche / à droite » retirés ; il reste Replié ou Déplié pour tous les profils, chaque profil pouvant être déplié seul depuis son menu.
- En TPO, le graphique s'affiche seul : plus d'indicateurs (moyennes, VWAP, profils, panneaux du bas), bouton Indicateurs masqué, plus de points d'entrée (▲ ▼ de « Mes trades »). Les lignes de positions et d'ordres restent (TP / SL déplaçables).
- Mobile : utiliser un menu ou un panneau du graphique (TPO, Indicateurs, menu d'ordre) ne libère plus le graphique.

### Panneau Indicateurs

- Ouvert mais réduit : un clic sur « ƒx Indicateurs » le rouvre en grand (au lieu de le fermer).

### Réglages du graphique retenus après un rechargement

- Correctif : au rechargement de la page, seuls les réglages « case à cocher » des indicateurs revenaient. Les choix (mode / affichage / thème du TPO) et les réglages par marché (tailles de ligne du footprint et du TPO, coupures et fusions des profils, couleurs perso) repartaient à zéro. Ils sont maintenant tous repris (`paperTapeChartInd`, chaque valeur gardée si elle a le même type que sa valeur par défaut).
- Nouveau : la source du graphique (Graphique / TradingView, le TPO revenant avec ses réglages) et l'unité de temps (1m…1S) sont retenues aussi (`paperTapeChartSrc`, `paperTapeChartTf`).
- Déjà retenus avant : zoom, couleurs des bougies, dessins, position / taille du panneau Indicateurs.
- Stockage dans le navigateur (localStorage) : propre à chaque appareil et navigateur.

### TPO : encadré au survol, profil de volume collé + VPOC

- Survol à la souris : le profil TPO sous le curseur est encadré en bleu (lettres / blocs + profil de volume collé). Le clic ouvre ensuite son menu (couper, fusionner, déplier…), et le cadre reste pendant que le menu est ouvert. Au doigt : le toucher encadre le profil et ouvre le menu.
- Option « Profil de volume collé au TPO (+ VPOC) » (réglages du TPO, désactivée par défaut) : histogramme du volume de chaque profil, sur les mêmes lignes de prix, collé à gauche du TPO (value area du volume plus claire). VPOC = prix le plus échangé en volume : ligne sur toute la séance, étiquette « VPOC » au bout et sur l'axe pour la séance en cours. Volume réparti uniformément sur chaque bougie (exact par prix si le footprint a les transactions).
- Nouvelle couleur réglable « VPOC (volume) » dans les thèmes TPO (rouge par défaut).

### TPO : menu du profil au clic droit uniquement

- Le menu d'un profil (couper, fusionner, déplier…) s'ouvre seulement au clic droit ; le clic gauche ne l'ouvre plus. Un clic droit maintenu + glisser (zoom libre du graphique) n'ouvre pas le menu.
- Au doigt (pas de clic droit) : appui long d'une demi-seconde sans bouger sur le profil.

### TPO : toujours en 30 minutes

- Correctif : en arrivant sur la page avec le TPO actif et une autre unité de temps enregistrée (ex. 1m), le graphique restait vide avec « TPO : choisis 5m, 15m, 30m ou 1h ». Le TPO passe maintenant le graphique en 30m d'office (au chargement comme au clic sur TPO).
- Profil de volume collé au TPO, plus discret : environ un tiers de la largeur du TPO (46 px max), collé à 2 px du profil, barres fines espacées, gris foncé, gris clair seulement pour les plus gros volumes (≥ 70 % du maximum) ; le VPOC n'est plus qu'une barre colorée (plus de ligne sur toute la séance ni d'étiquette au bout), il reste sur l'axe pour la séance en cours. IB et ouverture / clôture passent à gauche du profil de volume.
- Étiquettes VAH / VAL (gris) et POC posées juste à droite du profil, avec des pointillés VAH / VAL qui s'arrêtent à l'étiquette, au lieu du bout de la journée où elles tombaient sur le profil suivant.
- TPOC et VPOC bien distincts : TPOC (prix le plus visité dans le temps) = trait plein sur toute la séance, étiquette « TPOC » ; VPOC (prix le plus échangé en volume, avec le profil de volume collé) = tirets plus épais dans une autre couleur, du profil de volume jusqu'à son étiquette « VPOC ». Axe : TPOC / VPOC / nTPOC. Couleurs par défaut différentes dans chaque thème (Gris / rouge : TPOC rouge, VPOC ambre ; Paper Tape : TPOC orange, VPOC rouge…). Étiquettes à droite du profil sans chevauchement (priorité TPOC, VPOC, VAH, VAL).
- En TPO, les autres unités de temps sont grisées (une lettre = 30 minutes).

### 5 nouvelles couleurs de bougies, graphique actif après un changement de vue

- Couleurs des bougies : en plus de Classique, Contraste et Noir & Blanc, 5 thèmes — TradingView (#26a69a / #ef5350), Bleu / orange (lisible par les daltoniens), Pastel, Néon, Terre. Les pastilles passent à la ligne si la place manque (mobile).
- Passer de Graphique à TPO, de TPO à Graphique ou à TradingView garde le graphique actif : la molette zoome tout de suite (ordinateur) et, sur mobile, le graphique est déjà débloqué — plus besoin de recliquer dessus.
- Retiré : le gel de la page sur ordinateur ajouté juste avant (la molette sur l'en-tête / la barre d'outils du widget refait défiler la page ; sur le tracé, elle zoome comme avant une fois le graphique cliqué). Le blocage du défilement n'existe plus que sur mobile (toucher pour manipuler le graphique), et choisir un outil de dessin ne l'active plus sur ordinateur.

### Dessins séparés entre Graphique et TPO

- Les dessins (lignes, rectangles, Fibonacci, VWAP / profil ancrés…) ne sont plus partagés entre le graphique en bougies et le TPO : chacun a les siens, par marché (`paperTapeDrawings`, clés « BTC » et « BTC|tpo »). Annuler / rétablir et « effacer tout » ne touchent que la vue affichée. Les dessins déjà faits restent sur le graphique en bougies.

### TPO : cadre et menu seulement sur le profil

- L'encadré bleu n'apparaît que quand le curseur est sur le profil lui-même (lettres / blocs + profil de volume collé, entre son plus haut et son plus bas), plus sur toute la colonne de la journée. Ailleurs (au-dessus, en dessous, dans l'espace vide à droite du profil) : pas de cadre et le clic droit n'ouvre pas de menu.

### Graphique : page gelée sur ordinateur aussi

- Comme sur mobile : une fois le graphique cliqué, et tant que la souris reste sur le widget Graphique, la molette / le trackpad ne font plus défiler la page, où que soit le curseur dans le widget (en-tête, barre d'outils, axes, panneaux du bas) — avant, seul le tracé lui-même bloquait le défilement. Sur le tracé, la molette zoome toujours. Les panneaux qui défilent eux-mêmes (Indicateurs, réglages TPO) défilent encore. Sortir la souris du widget (ou cliquer ailleurs) rend le défilement de la page. En revenant sur « Graphique », l'unité de temps d'avant le TPO est reprise (`chartInd.tpoPrevTf`).

### Fibonacci : ligne fine à 0.65

- L'outil Fibonacci trace en plus une ligne fine (0,7 px) au niveau 0.65, dans la golden zone, de la couleur de la zone, avec la petite mention « 0.65 » à gauche.

### TPO : la molette ne fait plus défiler la page après un menu

- Correctif : en TPO, après avoir utilisé le menu d'un profil (clic droit) ou les réglages TPO, la molette sur le graphique faisait défiler la page au lieu de zoomer (le graphique s'était « désactivé » : le menu est hors du widget, et un clic sur un bouton du widget le désactivait).
- Maintenant, utiliser les commandes et menus du graphique (unités de temps, zoom, couleurs, outils de dessin, Indicateurs, Graphique / TradingView / TPO, réglages TPO, menu d'un profil, menu d'ordre) ne désactive plus le graphique, et une action du menu d'un profil (ou Échap) le réactive. Même comportement en TPO et en bougies.

### Footprint gardé, coupé à la fin de l'accès EDB+ ; gel de la page remis

- Correctif : passer en TPO désactivait le footprint (il ne revenait pas en repassant sur « Graphique », alors que l'unité de temps changeait). Le footprint reste activé : masqué en TPO, il réapparaît sur Graphique, avec l'unité de temps et le zoom d'avant le TPO (`chartInd.tpoPrevTf`, `tpoPrevZoom`). Changer d'unité de temps ne le coupe pas.
- Fin de l'essai EDB+ de 24 h (ou adhésion expirée) : footprint et TPO sont vraiment désactivés (`chartEnforcePlus()`), pas seulement masqués — flux de transactions coupé, retour sur « Graphique » si le TPO était affiché, case décochée. Ils ne reviennent pas tout seuls si l'accès revient. Vérifié aussi au chargement du compte.
- Gel de la page remis sur ordinateur : une fois le graphique activé (clic sur le tracé ou choix Graphique / TPO / TradingView), et tant que la souris reste sur le widget, la molette ne fait plus défiler la page, où que soit le curseur dans le widget. Sur le tracé, elle zoome ; les panneaux qui défilent (Indicateurs, réglages TPO) défilent encore.

### TPO plus fluide ; IB retirée ; lettres d'ouverture / de clôture

- Performances : le TPO ramait au zoom / défilement (jusqu'à ~3 000 éléments SVG redessinés à chaque image avec une petite taille de ligne). Maintenant : profils des séances terminées mémorisés (seule la séance en cours est recalculée), recherche « POC / poor high revisité ? » mémorisée, une ligne de lettres = un seul `<text>` (`textLength`), blocs et profil de volume regroupés en quelques `<path>` par couleur. Mesuré : ~140 éléments au lieu de ~3 000, calcul ~6 ms au lieu de ~29 ms par image.
- Retiré : la barre IB (première heure) et les petits traits d'ouverture / clôture à gauche des profils.
- À la place : la lettre (ou le bloc) d'ouverture — 1re période, au prix d'ouverture — et la lettre de clôture — dernière période, au prix de clôture — sont colorées (clôture en orange). Couleurs réglables dans les thèmes TPO (« Lettre d'ouverture », « Lettre de clôture ») ; la couleur IB n'est plus proposée.

### TPO : petits carrés en dégradé

- Mode Blocs : chaque TPO est un petit carré (≈ 9 px par défaut), séparé des autres d'1 px dans les deux sens, au lieu de rectangles aussi larges qu'une bougie qui formaient des lignes. Dégradé par position : plus clair à gauche (premières périodes), plus sombre vers la droite (6 nuances), value area plus claire que l'extérieur.
- Le profil replié a maintenant sa propre largeur (carrés pour les blocs, lettres serrées pour les lettres), indépendante de la largeur des bougies, plafonnée pour tenir dans sa journée. Un profil déplié garde une colonne par bougie.

### Ressources (liens trading) ouvertes à tous

- La page Ressources (liens trading + layout MMT) n'est plus réservée à EDB+ : plus de paywall ni de cadenas dans la navigation.
- Retirée des listes EDB+ (fonctionnalités, essai 24 h, prix, liens membres, tuile « Thèmes & outils pro ») ; dans les comparatifs, « Ressources + layout MMT » passe dans la colonne gratuite.

### Carnet d'ordres en échelle de prix (DOM), façon terminal pro
- Le widget « Carnet d'ordres » (EDB+) devient une échelle de prix : une ligne par niveau, regroupé par un **pas** réglable (− / + / Auto, mémorisé par marché ; Auto ≈ 0,01 % du prix).
- Colonnes : **Δ** (achats − ventes exécutés), **Vol** (volume exécuté depuis 00:00 UTC), repères **POC / VWAP / VAH / VAL** de la séance, **Bids**, **P/S** (ordres ajoutés + / retirés − sur ~5 s), **Prix**, **P/S**, **Asks**, **Ventes / Achats** (exécuté sur les 10 dernières secondes).
- Carnet complet tenu à jour en direct : Binance (photo de 1 000 niveaux + flux `@depth@100ms`, resynchronisation automatique si un message manque), Hyperliquid (`l2Book` regroupé + transactions). Volume de séance : historique des transactions chargé à l'ouverture (plafonné, la ligne « Vol depuis HH:MM » indique le début réel), puis en direct.
- Ligne du dernier prix encadrée en jaune ; zone de valeur (70 %) grisée sur la colonne prix.
- Molette sur l'échelle : fait défiler les prix une fois le widget activé par un clic (sinon la page défile, comme pour le graphique) ; le bouton **A** remet le centrage automatique.
- Clic sur un prix : menu « Long limite @ prix » / « Short limite @ prix » → ouvre la proposition d'ordre limite sur le graphique (TP / SL réglables, puis Placer).
- Sur mobile, les colonnes Δ et P/S sont masquées pour garder la lisibilité.

### Admin : « Reconstruire l'historique » d'un trader
- Nouveau bouton dans Admin › trader › Compte : **Reconstruire l'historique**. Pour rebâtir un compte remis à zéro.
- On colle une liste « ACTIF PnL » (une ligne par trade, dans l'ordre), on choisit la période (3 à 20 jours) et le capital de départ, puis **Générer l'aperçu** : les trades sont placés une position à la fois, aux prix réels des bougies 1 h de l'époque (mêmes sources que le graphique : Binance, Hyperliquid pour le pétrole).
- Pour chaque trade : sens d'après le vrai mouvement du marché, taille calculée pour que le PnL soit exactement celui demandé (entrée au limite = frais maker, sortie = frais taker), levier le plus bas qui garde la marge raisonnable et dont le prix de liquidation n'a jamais été approché pendant le trade.
- **Envoyer au trader** écrit les trades avec les mêmes champs qu'une vraie clôture : historique récent, courbe d'équité, calendrier PnL, statistiques et repères sur le graphique. Cash, équité, statistiques et PnL de la semaine sont recalculés. Le compte ne doit pas avoir de position ni d'ordre ouvert.
- Liste par défaut : 19 trades (BTC majoritaire, ZEC, pétrole), 12 gagnants (63,2 %), PnL cumulé +119 243 $.

### Admin : « Reconstruire l'historique » retiré
- Le bouton « Reconstruire l'historique » et tout son code ont été retirés de l'admin (retour à l'état précédent).

### Actualités : lues côté serveur (fin du « indisponible »)
- Cause : l'onglet News passait, depuis chaque navigateur, par le service gratuit rss2json, qui refuse désormais les requêtes (quota / blocage) → « Actualités indisponibles ».
- Nouvelle Cloud Function **`newsRefresh`** (`functions/index.js`) : toutes les 15 minutes, elle lit les 10 flux RSS (5 en anglais, 5 en français) directement côté serveur et écrit le résultat dans le document Firestore **`marketData/news`** (`intl`, `fr`, `updatedAt`). Une langue sans résultat garde ses articles précédents.
- `index.html` lit d'abord ce document (s'il a moins de 3 h) ; rss2json ne sert plus que de secours. L'heure « Mis à jour à » affichée est celle de la source réellement utilisée, par langue.
- Aucune règle Firestore à changer : `marketData/{docId}` est déjà lisible par les comptes connectés et non modifiable depuis le navigateur.
- **À déployer : la fonction** (`firebase deploy --only functions:newsRefresh`, depuis le dossier qui contient `functions/`) **et `index.html`**. Les actualités apparaissent au premier passage de la fonction (≤ 15 min après le déploiement).

### Horloge des sessions : changements d'heure vérifiés
- Contrôle effectué, rien à corriger : les ouvertures / fermetures (Sydney, Tokyo, Londres, New York) sont calculées dans le fuseau de chaque place (Intl), donc suivent chacune leurs propres changements d'heure, y compris les semaines de décalage Europe / États-Unis (ex. du 26 au 31 octobre 2026 : New York 14:30–21:00 heure de Paris, puis 15:30–22:00 à partir du 2 novembre).

### Ticket d'ordre : texte du bouton qui débordait
- Dans une colonne étroite, la ligne « x10 · Isolated · notionnel $… » sous « Ouvrir Long / Short » dépassait du bouton (texte forcé sur une seule ligne). Elle passe maintenant à la ligne, centrée, et reste dans le bouton à toutes les largeurs.

### Graphique : vitesse du zoom, source Binance spot / perps, réglages des profils de volume
- **Vitesse du zoom** (Indicateurs › Affichage) : Lente / Normale / Rapide / Très rapide. S'applique à la molette, au trackpad, aux boutons − / + et à l'étirement de l'axe des prix. Mémorisée.
- **Données du graphique** (Indicateurs › Affichage) : Auto / Binance spot / Binance perps. Change la source des bougies et du footprint (BTC, ETH, SOL… : paire USDT spot ou perpétuel USDⓈ-M). Si la paire n'existe pas (ex. pas de spot pour HYPE, pas de Binance pour le pétrole), la source habituelle est gardée et une note l'indique. Le prix d'exécution des ordres ne change pas.
- **Profils de volume** (zone visible et par séance), nouveau bloc de réglages : **ticks par ligne** par marché (− / + / Auto, avec l'équivalent en prix affiché ; 1 tick = plus petit écart de prix du marché, ex. 0,01 $ sur BTC ; plafonné à 400 lignes par profil), **histogramme plein** ou contour seul, **encadré (box)** autour de chaque profil, **disposition gauche / droite** (profil de la zone visible collé au bord gauche ou droit du graphique ; profil de séance accroché au début ou à la fin de la séance).

### Heatmap des liquidations (EDB+)
- Nouveau bouton **« Liquidations »** à côté de Graphique / TradingView / TPO, réservé EDB+ (comme le TPO ; sinon message puis page EDB+). Un nouveau clic quand il est actif change la sensibilité (basse / normale / haute).
- Bougies affichées par-dessus une heatmap des **liquidations estimées**, modèle d'après l'**open interest des perps Binance** (`fapi.binance.com/futures/data/openInterestHist`, période calée sur l'unité du graphique, 5 min mini, 30 derniers jours maxi) :
  - hausse de l'OI pendant une bougie = nouvelles positions au prix moyen de la bougie, réparties longs / shorts selon le volume acheteur, sur 4 leviers (x10 / x25 / x50 / x100) → prix de liquidation estimés (longs en dessous, shorts au-dessus) ;
  - baisse de l'OI = positions restantes réduites d'autant ;
  - un niveau disparaît quand le prix le touche ;
  - couleur = montant estimé en attente (violet → bleu → vert → jaune), prolongé jusqu'au bord droit avec l'état actuel.
- Étiquettes sur l'axe : plus gros amas au-dessus (« Liq ▲ ») et en dessous (« Liq ▼ ») du prix dans la zone affichée. Note en bas : c'est un modèle, pas des ordres réels.
- Marchés sans perp Binance (pétrole, indices…) : message « indisponible ». Accès retiré à la fin d'EDB+ / de l'essai (comme footprint et TPO). Textes EDB+ mis à jour.

### Investissement : semi-conducteurs + EssilorLuxottica (retours de la boîte à idées)
- Nouveau filtre **« Semi-conducteurs »** dans la liste des marchés.
- Ajouts Europe (éligibles PEA, cours Tradegate via la Cloud Function `euQuotesRefresh`) : **EssilorLuxottica** (EL.PA), **STMicroelectronics** (STMPA.PA), **Soitec** (SOI.PA), **Infineon** (IFX.DE), **ASM International** (ASM.AS), **BE Semiconductor** (BESI.AS). ASML, Nvidia et AMD sont aussi rangés dans le filtre semi-conducteurs.
- Ajouts US (CTO, cours via les marchés actions de Hyperliquid / trade.xyz comme les autres actions US) : **Micron**, **Intel**, **TSMC**, **Broadcom**, **Qualcomm**. Une action US absente de cette source n'apparaît pas dans la liste (au lieu d'un cours vide) ; elle s'affiche d'elle-même si le marché est ouvert plus tard. Une ligne déjà détenue reste toujours visible.
- **À déployer : `functions/index.js`** (`firebase deploy --only functions:euQuotesRefresh`) pour les cours des nouvelles actions européennes, et `index.html`.

### Classement « Cette semaine » corrigé
- Cause : le point de départ de la semaine (`weekStartEquity`) n'était posé que par la Cloud Function du lundi. Si elle ne passait pas (ou si un onglet resté ouvert réécrivait l'ancienne valeur), le point de départ restait le même pour toujours → « cette semaine » affichait des gains vieux d'un mois.
- Maintenant chaque compte vérifie lui-même la semaine en cours (lundi 00:00, heure de Paris, même clé que la fonction serveur) ; s'il n'a pas le point de départ de cette semaine, il le reconstitue (équité actuelle moins les gains / pertes depuis lundi : trades clôturés et positions ouvertes depuis lundi).
- Le classement de la semaine n'affiche plus que les comptes dont le point de départ est celui de la semaine en cours. Un trader qui ne s'est pas connecté depuis lundi y réapparaît à sa prochaine visite.
- Conseillé : vérifier dans la console Firebase (Functions › Journaux) que `weeklyLeaderboardReset` s'exécute bien chaque lundi.

### « Bug ou idée » : onglet Mises à jour + pastille rouge
- La fenêtre du bouton 💬 a maintenant deux onglets : **« Bug ou idée »** (comme avant) et **« Mises à jour »**.
- Les admins y écrivent les nouveautés (zone de texte + « Publier », une ligne par nouveauté) et peuvent supprimer une mise à jour. Tout le monde les lit, la plus récente en haut, avec un badge « Nouveau ».
- **Pastille rouge** sur le bouton 💬 (et sur l'onglet) tant qu'une mise à jour n'a pas été lue sur l'appareil ; la fenêtre s'ouvre alors directement sur « Mises à jour », et la pastille disparaît une fois lue. Vérifié toutes les 5 minutes et au retour sur l'onglet du navigateur.
- Données : collection Firestore `siteUpdates` ({text, createdAt, by}).
- **À déployer : `firestore.rules`** (nouvelle règle `siteUpdates` : lecture pour les comptes connectés, écriture réservée aux admins) — `firebase deploy --only firestore:rules` depuis `paper-tape-deploy` — **et `index.html`**. Sans les règles, l'onglet affiche « Mises à jour indisponibles ».

### Source des données affichée + carnet d'ordres et footprint qui suivent
- À côté du nom de l'actif, sur le **graphique** et le **carnet d'ordres**, une pastille indique la source utilisée : « Binance spot », « Binance perps » (en jaune), « Hyperliquid »…
- Le **carnet d'ordres en échelle** suit maintenant le réglage « Données du graphique » (spot / perps) et se relance tout seul quand on change.
- **Footprint en perps** : il se relançait bien, mais sans historique ancien (Binance n'a pas de bougies d'une seconde en futures) → il paraissait vide. Il reconstitue maintenant ~24 h d'historique approximé à partir des bougies d'une minute des perps (volume acheteur exact), comme le spot le fait avec les bougies d'une seconde.

### Zoom / défilement du graphique plus fluide
- Le rendu de chaque image passe d'environ 7 ms à 2 ms : formateurs de nombres mis en cache (les axes et étiquettes en recréaient des centaines par image), taille du graphique suivie par un ResizeObserver (au lieu d'un recalcul forcé de la mise en page de toute la page à chaque image), couleurs du thème gardées en cache, et `contain` CSS sur le graphique.
- Heatmap des liquidations : l'image n'est plus régénérée à chaque image de zoom, seulement quand le modèle change (toutes les ~3 s en direct) ; elle est simplement repositionnée / étirée.

### Mises à jour : rappel « recharger la page »
- En haut de l'onglet « Mises à jour », un encadré informatif rappelle comment recharger la page pour voir les nouveautés : Mac Cmd + R (forcé Cmd + Maj + R), Windows Ctrl + R / F5 (forcé Ctrl + Maj + R), téléphone : tirer vers le bas ou fermer / rouvrir l'onglet ; mise en ligne jusqu'à ~10 min.

### Mises à jour : texte d'aide retiré
- Sous la zone « Publier » (admins), la phrase « Visible par tous · pastille rouge… » est retirée. La pastille rouge et le reste fonctionnent comme avant.

### Admin : réinitialiser le Défi du jour d'un trader
- Nouveau bouton **« Défi du jour… »** (Admin › trader › Réinitialiser). La fenêtre montre l'état du jour : partie Classique, modes Order flow / Fondamental / Analyse, Défi de la semaine (terminé, en cours n/5, points) et la série.
- « Réinitialiser » sur une ligne efface cette partie : elle redevient jouable (ses points du jour disparaissent du classement). « Tout réinitialiser » efface les parties du jour et de la semaine (la série n'est pas touchée). La série peut être remise à zéro à part.
- Le trader doit recharger la page pour rejouer. Rejouer le même jour ne compte pas un jour de série en plus.
- **À déployer : `firestore.rules`** (les parties et la série ne pouvaient être effacées par personne ; maintenant par les admins seulement) — `firebase deploy --only firestore:rules` depuis `paper-tape-deploy` — **et `index.html`**.

### Mises à jour : pastille rouge chiffrée et fiable
- La pastille du bouton 💬 affiche maintenant le **nombre** de mises à jour non lues (1, 2… 9+).
- Correction : au chargement, la vérification partait avant la connexion au compte (lecture refusée) et ne réessayait qu'au bout de 5 min → pas de pastille. Elle est maintenant relancée dès la connexion, puis toutes les 3 s jusqu'à la première lecture réussie, puis toutes les 5 min.
- Rappel : sans le déploiement de `firestore.rules` (règle `siteUpdates`), les comptes non admin ne peuvent pas lire les mises à jour → ni pastille ni liste.

### Avis « Nouvelle version disponible » + numéro de version
- `index.html` porte maintenant un numéro de version : `<meta name="pt-build" content="…">` (affiché aussi en bas à gauche, « v2580 »).
- Toutes les 2 minutes (et au retour sur l'onglet), le site relit la page en ligne sans cache ; si le numéro en ligne est différent du sien, une bannière s'affiche en bas : **« 🔄 Nouvelle version de Paper Tape disponible — Recharger »**. « Recharger » enregistre le compte puis recharge la page ; « ✕ » masque l'avis jusqu'à la version suivante.
- **Règle pour chaque mise en ligne : augmenter `pt-build`** (fait automatiquement à chaque livraison préparée ici). Sans changement du numéro, personne n'est prévenu.
- Délai : GitHub Pages peut mettre quelques minutes à servir le nouveau fichier ; la bannière apparaît ensuite au plus tard 2 min après.

### Profils de volume : couleurs et style au choix (v2590)
- Nouveaux réglages (Indicateurs › Paramètres des profils de volume), valables pour le profil de la zone visible, par séance et le profil ancré :
  - **Couleur des barres** : « Achat / vente » (couleurs des bougies, comme avant) ou « Couleur unie » ;
  - **Color grading** : chaque ligne plus ou moins vive selon son volume (gros volume bien visible, faible volume estompé) ;
  - **Lignes VAH / VAL** activables (avec leurs étiquettes sur l'axe pour le profil de la zone visible) ;
  - **Couleurs** du profil, du **POC** et des **VAH / VAL** (sélecteurs de couleur) + bouton « Défaut ».
- Réglages mémorisés.

### v2600 — Bouton « Recharger » + page de connexion figée ; profils de volume : couleurs achats / ventes, trait du POC
- **Page de connexion figée après un rechargement** : si le compte est déjà connecté mais que son chargement échoue (réseau instable juste après le rechargement), la page de connexion restait affichée avec des boutons volontairement bloqués (on est déjà connecté) → « plus rien ne marche ». Maintenant elle affiche « Connexion à ton compte… », puis en cas d'échec un message, un **nouvel essai automatique toutes les 5 s** et deux boutons « Réessayer » / « Se déconnecter ».
- Bouton « Recharger » de l'avis de nouvelle version : rechargement simple (la sauvegarde finale part d'elle-même en quittant la page, comme Cmd + R), sans sauvegarde forcée juste avant.
- **Profils de volume** : en style « Achat / vente », les couleurs des **achats** et des **ventes** se choisissent (par défaut : couleurs des bougies) — avant, le sélecteur « Profil » ne changeait que le style « Couleur unie », d'où l'impression que la couleur ne marchait pas. Les sélecteurs affichés suivent le style choisi. Nouveau réglage **« Trait du POC »** : pointillés, points ou plein. « Défaut » remet aussi tout ça à zéro.

### v2610 — Zoom du graphique : le reste de la page attend
- Cause principale des saccades : toutes les 0,5 s (à chaque paquet de prix), toute la page se redessinait d'un coup (marchés, positions, historique, compte, statistiques… et le graphique, en direct, hors du rythme de l'écran), en plein milieu du zoom. Le carnet d'ordres en échelle se redessinait aussi plusieurs fois par seconde.
- Maintenant, pendant un zoom / défilement du graphique (et 0,5 s après), ces rafraîchissements attendent (au plus ~1,5 s ; les vérifications TP / SL / liquidations ne sont pas concernées, elles partent dès qu'on relâche) et le graphique n'est redessiné qu'une fois par image d'écran. Mesuré : environ −25 à −35 % de travail pendant un zoom, en plus des gains de la v2530.

### v2620 — Correctif de la v2610 : ordres jamais retardés
- Dans la v2610, pendant un zoom, les vérifications des ordres en attente / TP / SL / liquidations pouvaient attendre jusqu'à ~1,5 s avec le rafraîchissement de la page. Elles repartent maintenant toutes les 0,5 s comme avant, quoi qu'il arrive ; seul l'affichage du reste de la page attend la fin du zoom.

### v2630 — Vitesse du zoom partout, bouton plein écran visible, changement de vue en plein écran
- La **vitesse du zoom** (Indicateurs › Affichage) s'applique maintenant aussi au **pincement du trackpad** (y compris l'événement « gesture » de Safari), à **Cmd + défilement** (nouveau : zoom libre largeur + hauteur, comme Ctrl + défilement) et au **zoom au clic droit maintenu**.
- Bouton **plein écran** du widget Graphique plus visible (couleur d'accent, encadré).
- En **plein écran**, les boutons **Graphique / TradingView / TPO / Liquidations** sont placés en haut au centre, toujours visibles, pour changer de vue sans quitter le plein écran.

### v2640 — Footprint : récap delta / volume par bougie
- Nouvelle option du footprint (Indicateurs › Paramètres du footprint, activée par défaut) : **« Récap de chaque bougie »**. Au-dessus de la mèche si le delta est positif, en dessous s'il est négatif : **Δ** (achats − ventes agressifs, en couleur) et **Vol** (volume total). « ~ » si la bougie est approximée ou incomplète.
- Affiché dès que la bougie est assez large (les libellés « Δ » / « Vol » apparaissent quand il y a la place). Les repères A / É se décalent pour ne pas chevaucher le récap.

### v2650 — Footprint : historique rechargé plus vite en changeant d'unité de temps
- Bug : en passant en 5m / 15m / 1h avec le footprint activé, les bougies restaient vides un long moment. Cause : l'historique était rechargé seconde par seconde (bougies 1s Binance), ce qui demande beaucoup de requêtes pour couvrir plusieurs heures.
- Correction : au-delà d'environ 2 h avant le direct (ou si l'écart restant dépasse 3 h), l'historique spot est chargé en **bougies d'une minute** (comme déjà pour les perps), donc en quelques requêtes. Les ~2 dernières heures restent précises.
- Pendant le chargement, le graphique affiche « Footprint : chargement de l'historique de ces bougies… » au lieu de bougies vides sans explication.

### v2660 — Panneau Indicateurs refait (plus clair pour les débutants)
- Deux onglets : **Indicateurs** et **Réglages** (mes trades, trader depuis le graphique, vitesse du zoom, source des données, raccourcis pour se déplacer).
- Les indicateurs sont rangés en **familles repliables** avec un niveau affiché : Les bases (Débutant), Niveaux clés, Volume par prix, Sous le graphique (Intermédiaire), Order flow (Avancé). Chaque famille montre combien d'indicateurs sont actifs.
- Chaque indicateur a un **interrupteur** et **une phrase simple** qui explique à quoi il sert (ex. RSI : « > 70 suracheté, < 30 survendu »).
- En haut : les indicateurs affichés en **pastilles**, avec × pour les retirer d'un clic. Bouton **Tout retirer** en bas.
- **Pack débutant** : un bouton active Volume + MME 20 + MME 50.
- Les réglages détaillés (VWAP, profils de volume, footprint) sont **repliés** derrière « ⚙ Réglages du… » : le panneau ne fait plus 2 000 px de haut.
- Le bouton « ƒx Indicateurs » affiche le nombre d'indicateurs actifs. Panneau un peu plus large (340 px).
- Familles, réglages ouverts et onglet choisi sont retenus sur l'appareil. Aucun changement de calcul des indicateurs.

### v2670 — Footprint : les dernières bougies ne restent plus vides
- Bug (capture de NOBI, 5m) : footprint présent jusqu'à ~10 minutes avant, puis bougies récentes vides. Cause : le footprint ne vivait que du flux en direct Binance (WebSocket). Si ce flux se coupe sans prévenir (veille du Mac, changement de Wi-Fi, réseau qui bloque le port 9443…), plus rien n'arrivait après le chargement, alors que le prix, lui, continuait (il a déjà une solution de secours).
- Correction : dès que le flux est muet plus de 6 s, le site va chercher les transactions manquantes par l'API Binance (aggTrades à partir de la dernière reçue), toutes les 4 s, et rouvre le flux s'il reste muet alors que le marché bouge. Les trous dans le flux (reconnexion) sont aussi comblés. Rattrapage immédiat au retour sur l'onglet ; après une longue veille (> 20 min de retard), le footprint se recharge entièrement.
- Quand le flux fonctionne, aucune requête en plus.

### v2680 — Footprint : forme, couleurs et chiffres réglables
Nouveaux réglages dans Indicateurs › Order flow › Réglages du footprint, rubrique « Affichage » :
- **Forme** : *Cases* (une case par prix, comme avant) ou *Profil* (une barre par prix, plus longue là où il y a plus de quantité).
- **Couleurs selon** : *Achats / ventes* (rouge | vert, comme avant), *Delta* (une couleur par prix : vert si plus d'achats, rouge si plus de ventes) ou *Volume* (une seule couleur, bleue).
- **Chiffres** : *Auto* (suit les couleurs : ventes | achats, delta ou volume), *Delta*, *Volume*, *Ventes | achats*.
- **Masquer les chiffres**, **Arrondir les valeurs** (1,2k ; décoché = valeurs exactes, aussi dans le récap delta / volume de chaque bougie), **Dégradé** (intensité selon la quantité ; décoché = couleur unie).
- Les déséquilibres restent visibles dans toutes les formes : contour de la demi-case en *Achats / ventes*, sinon un trait vert à droite (achats) ou rouge à gauche (ventes).
- Réglages retenus sur l'appareil. Par défaut : rendu identique à avant.

### v2690 — Footprint plus fluide en direct + lectures Firestore réduites
- Bug (capture de NOBI) : la bougie en cours avançait (prix) mais son footprint était en retard, puis se redessinait d'un coup. Cause probable : le flux en direct Binance n'arrivait pas, donc seul le rattrapage par l'API (toutes les 4 s, après 6 s de silence) remplissait la bougie.
- Flux Binance spot (footprint, carnet, prix) passé du port **9443 au port 443** : le 9443 est souvent bloqué sur les réseaux d'école / d'entreprise, le 443 (celui du web) passe partout. Si le flux reste muet 15 s alors que le marché bouge, le footprint essaie l'autre adresse Binance (data-stream.binance.vision).
- Rattrapage plus rapide quand le flux est muet : après 3 s, toutes les 1,5 s en spot (toutes les 4 s en perps, l'API y coûte plus cher). Aucune requête en plus quand le flux marche.
- Le footprint n'utilise **pas Firebase** (seulement les API publiques de Binance, depuis le navigateur de chaque élève) : aucun coût.
- Onglet Mises à jour : la vérification lisait jusqu'à 20 documents toutes les 5 min par élève connecté. Elle ne lit plus que les mises à jour non lues (en général 1 seule lecture), toutes les 10 min, et au plus une fois par minute au retour sur l'onglet.

### v2700 — Graphique : la bougie en cours suit aussi la source choisie
- Avec « Binance perps » (ou « Binance spot ») choisi dans Indicateurs › Réglages › Données, les bougies passées, le volume, le footprint et le carnet venaient bien de cette source, mais la **bougie en cours** avançait avec le prix du site (celui des ordres, souvent Binance spot). L'écart spot / perps déformait la bougie en cours (corps qui dépassait les cases du footprint), puis tout se corrigeait au rechargement des bougies suivant : c'était le « bug puis redessin » de la dernière bougie.
- Maintenant, quand la source du graphique diffère du prix du site, la bougie en cours avance avec le dernier prix de cette source : transactions du footprint ou du carnet, sinon un relevé du prix Binance toutes les 2 s (poids 1–2, seulement pour le marché affiché, seulement si aucun flux ne le donne déjà).
- Le prix affiché en grand, la ligne de prix et l'exécution des ordres restent sur le prix du site (inchangé). En « Auto », rien ne change.

### v2710 — Admin : version du site de chaque trader + ligne de prix sur la source du graphique
- **Admin** : sous « Dernière activité », la version du site et l'appareil lors de la dernière connexion de chaque trader (ex. « v2700 · App iPhone », « v2710 · Navigateur Mac »). Vert = à jour, orange = ancienne version (il doit recharger la page / rouvrir l'app). Même info dans « Gérer › Compte › Version du site ».
- Nouveau filtre **« Pas à jour »** dans la liste des traders.
- Enregistré dans la sauvegarde habituelle du compte (champs `ptBuild` et `ptClient` du document `traders`) : aucune écriture Firestore en plus, aucune règle à redéployer.
- Ceux qui ne se sont pas reconnectés depuis la v2710 apparaissent « avant v2710 » (version inconnue).
- **Graphique** : la ligne pointillée du dernier prix et son étiquette sur l'axe suivent maintenant la source du graphique (ex. Binance perps), comme la bougie en cours. Le prix affiché en grand en haut et l'exécution des ordres restent sur le prix du site.

### v2720 — Heatmap de liquidité (EDB+)
- Nouvel indicateur dans Indicateurs › Order flow : **Heatmap de liquidité** (EDB+). Les ordres limites en attente dans le carnet, prix par prix et dans le temps, sous les bougies (bleu foncé = peu d'ordres, jaune / blanc = gros murs). Réglage de sensibilité (Faible / Normale / Forte).
- Données : le même carnet que le widget « Carnet d'ordres », sur la même source que le graphique (Binance spot / perps : photo de 1 000 niveaux + flux complet, le carnet s'étoffe au fil des premières minutes ; Hyperliquid : carnet regroupé). Relevé toutes les 2 s, moyenné par minute puis par bougie, ±1,5 % autour du prix.
- **Limite** : aucun service gratuit ne publie l'historique des carnets. La heatmap commence donc à l'ouverture du graphique (6 h gardées en mémoire) et repart à zéro au rechargement de la page.
- Le carnet tourne même si le widget Carnet d'ordres est masqué (sans charger les transactions, inutiles pour la heatmap). Aucun appel Firebase, aucun coût.

### v2730 — Heatmap de liquidité : taille de ligne, quantités, couleurs
Dans Indicateurs › Order flow › Réglages de la heatmap :
- **Taille de ligne (prix)** : − / + / valeur / Auto, retenue par marché (ex. 10 $, 20 $, 50 $ sur BTC). Le carnet est maintenant stocké finement (~0,002 % du prix, 2 $ sur BTC, sur ±1 % autour du prix) puis regroupé selon ce réglage. Plafond de 1 500 lignes (indiqué « plafonné »).
- **Afficher les quantités en attente (values)** : la taille des niveaux qui comptent (≥ 12 % du plus gros), écrite dans les cases quand elles sont assez grandes, et contre l'axe des prix pour le carnet actuel.
- **Couleurs** : Classique, Feu, Glace, Vert, Violet, Gris.
- Cases nettes (plus de flou entre deux lignes quand l'image est agrandie).

### v2740 — Heatmap de liquidité : rendu « Cases + valeurs », carnet à la clôture
Dans Indicateurs › Order flow › Réglages de la heatmap :
- **Rendu** : *Heatmap* (dégradé, comme avant) ou *Cases + valeurs* : une case par bougie et par ligne de prix, avec la quantité en attente écrite dedans, teintée selon la quantité (couleurs au choix, « Gris » pour un rendu sobre). Si les cases sont trop petites pour les chiffres (zoom arrière, lignes trop fines), le graphique repasse en heatmap et l'indique (« zoome pour voir les valeurs »).
- **Valeur de chaque bougie** : *À la clôture* (par défaut : le carnet tel qu'il était à la fermeture de la bougie, dernier relevé ; la bougie en cours montre le carnet actuel) ou *Moyenne* (moyenne des relevés pendant la bougie, l'ancien calcul).
- L'ancienne option « values » devient « Heatmap : écrire les plus grosses quantités » (rendu Heatmap seulement).

### v2750 — Heatmap de liquidité : réglages façon terminal pro + correctif taille de ligne
- **Bug corrigé** : taille de ligne 5 → affichait 6 $. Le carnet était stocké par pas de 2 $ (BTC) : 5 n'en est pas un multiple. Pas de stockage maintenant = 0,5 × 10ⁿ (0,50 $ sur BTC) : 1, 2, 2,5, 5, 7, 10… tombent juste. Stockage en tableaux fixes (±1,5 % autour du prix de départ, 4 h gardées, ~10 Mo sur BTC).
- **Bug corrigé** : depuis la v2720, l'interrupteur « Heatmap de liquidité » était rangé par erreur dans les réglages du footprint (visible seulement footprint activé). Il est maintenant directement dans Order flow.
- Nouveaux réglages (Réglages de la heatmap) :
  - **Résolution SD / HD** : taille de ligne automatique ~0,01 % / ~0,004 % du prix.
  - **Palette** (Classique, Feu, Glace, Vert, Violet, Gris), **plage d'intensité** (double curseur), **opacité**, **gamma**.
  - **Minimum** (en dessous : rien n'est dessiné) et **Maximum** (à partir de là : couleur la plus claire ; vide = auto, valeur auto affichée) avec − / +.
  - **Profil du carnet** : le carnet actuel en barres contre l'axe des prix, avec **contour**, **largeur** et **échelle** réglables.
  - Le réglage « Sensibilité » est remplacé par plage d'intensité + gamma + maximum.

### v2760 — Footprint prioritaire sur la heatmap de liquidité
- Footprint + heatmap de liquidité ensemble : les cases / chiffres enregistrés de la heatmap se chevauchaient avec les cases du footprint. Maintenant, sur chaque bougie dessinée en footprint, la heatmap est masquée (ni cases, ni chiffres, ni couleur) : le footprint l'emporte. Les bougies sans footprint (trop anciennes, pas encore couvertes) gardent la heatmap, et le profil du carnet reste contre l'axe des prix.

### v2770 — Heatmap de liquidité : infobulle 3 × 3 au curseur
- Nouvelle option (Réglages de la heatmap › Chiffres, activée par défaut) : **« Infobulle 3 × 3 au curseur »**. En survolant le graphique, un petit quadrillage suit la souris : 3 bougies (précédente, survolée, suivante) × 3 lignes de prix (au-dessus, sous le curseur, en dessous), avec la quantité en attente de chaque case (2 décimales) et le prix de chaque ligne à droite. La case centrale (bougie et prix survolés) est en gras.
- Mêmes valeurs que la heatmap (carnet à la clôture ou moyenne selon le réglage), mêmes tailles de ligne. Rien n'est affiché hors de la zone enregistrée.

### v2780 — Footprint : chiffres lisibles + option « Arrondir les valeurs »
- Les valeurs sous 1 s'affichent avec leur zéro (**0.02** au lieu de « .02 ») ; une quantité infime affiche « 0 » au lieu d'un point.
- Les chiffres ne disparaissent plus sur les cases très claires (gros delta / volume) : contour sombre autour des chiffres, couleur du texte unie (les déséquilibres restent repérés par le contour de la case ou le trait de côté, et en gras).
- Réglages du footprint › **Arrondir les valeurs** : *Auto* (0.02, 3.65, 12.9, 1.2k), *Entiers* (0, 4, 13, 1234 ; « k » au-delà de 10 000), *2 décimales* (0.02, 3.65, 12.90). Remplace l'ancienne case « Arrondir (1,2k) ». S'applique aussi au récap delta / volume de chaque bougie.

### v2790 — Heatmap de liquidité : historique de retour sous le footprint, zoom fort corrigé
- **Bug (v2760)** : pour que le footprint « l'emporte », la heatmap était entièrement masquée sur chaque bougie en footprint. Comme le footprint couvre toutes les bougies récentes, on ne voyait plus que le carnet en direct. Maintenant les couleurs de la heatmap restent sous le footprint ; seuls les chiffres de la heatmap sont retirés sur ces bougies (plus de chevauchement avec les chiffres du footprint).
- **Bug** : en zoomant fort, la heatmap et le profil disparaissaient. L'image entière était étirée sur des dizaines de milliers de pixels et le navigateur ne l'affichait plus : seule la partie visible est maintenant placée. Le profil du carnet s'affiche aussi quand la vue n'est pas collée au direct.

### v2800 — Heatmap « Cases + valeurs » : chiffres de retour à côté du footprint
- Avec le footprint activé, les chiffres de la heatmap étaient retirés sur toute la colonne de chaque bougie en footprint, donc presque partout. Maintenant ils ne sont retirés que dans la zone réellement occupée par le footprint (de son plus bas à son plus haut, plus le récap delta / volume au-dessus ou en dessous). Au-dessus et en dessous, les quantités du carnet s'affichent dans les cases. Même règle pour l'option « écrire les plus grosses quantités » du rendu Heatmap.

### v2810 — Site public papertape.fr (même fichier, projet Firebase séparé)
Un seul `index.html` pour deux sites :
- **Site EDB** (GitHub Pages, comme aujourd'hui) : rien ne change.
- **Site public** (papertape.fr, ou les adresses `*.web.app` / `*.firebaseapp.com` du projet Firebase public) : détecté automatiquement par l'adresse. Aperçu sur n'importe quelle adresse en ajoutant `?site=public` (et `?site=edb` pour revenir), retenu pour l'onglet.

Sur le site public :
- Projet Firebase **séparé** : `FIREBASE_CONFIG_PUBLIC` dans `index.html` (à remplir). Tant qu'elle est vide, le site public marche en local (pas de connexion, pas de classement).
- « École de la Bourse », « EDB », « EDB+ » sont réécrits à l'affichage (« Paper Tape », « Paper Tape+ »), y compris cartes de PnL et certificats. Concours EDB+ et Trades EDB+ sont masqués. Pas de paiement Wero / RIB de l'association.
- Paiement : `PT_PUBLIC_STRIPE_LINK` (ton propre lien Stripe). Vide = « Paper Tape+ arrive bientôt » (l'essai de 24 h reste possible).

**Mise en place (une fois)**
1. Console Firebase → Ajouter un projet (ex. `paper-tape-fr`), plan Blaze (fonctions). Activer Authentication (mêmes méthodes de connexion que l'EDB), Firestore, Storage.
2. Projet → Paramètres → Vos applications → Web : copier la config dans `FIREBASE_CONFIG_PUBLIC`.
3. Dans le Terminal : `cd ~/Documents/paper-tape-deploy` puis `firebase use --add` → choisir le nouveau projet → alias `public`.
4. Mettre dans `site-github` les fichiers qui sont sur GitHub mais pas dans ce dossier : `manifest.webmanifest`, `sw.js`, icônes (`favicon*`, `icon-*.png`, `apple-touch-icon.png`), `og-image.png`.
5. Mettre en ligne : `firebase deploy --only hosting,firestore:rules,functions --project public` (les fonctions demanderont leurs secrets, ex. Stripe : à saisir toi-même dans le Terminal, jamais dans le code).
6. Console → Hosting → Ajouter un domaine personnalisé → `papertape.fr` : copier les enregistrements DNS indiqués chez ton registrar. Puis Authentication → Paramètres → Domaines autorisés : ajouter `papertape.fr`.
- `firebase.json` contient maintenant une partie `hosting` (dossier `site-github`, sans SERVER_SETUP.md ni LICENSE). Pour le projet EDB, continuer à utiliser `--only functions` / `--only firestore:rules` comme avant.

**Encore à faire avant d'ouvrir au public** : nom et prix de l'offre payante (le texte affiche encore « 25 € / an »), CGU / CGV / mentions légales / confidentialité propres au site public (le texte des conditions reprend celui de l'association), aperçu de lien (balises og: encore celles de l'EDB), accord écrit avec l'association sur la propriété du code (le fichier indique aujourd'hui « © École de la Bourse »).

### v2820 — Vue Liquidations : plus de chevauchement + palettes de couleurs
- Avec la heatmap de liquidité activée, ouvrir « Liquidations » superposait les deux heatmaps. En vue Liquidations, la heatmap de liquidité (et son profil, son infobulle 3 × 3) est maintenant masquée ; elle revient en repassant sur « Graphique » (son enregistrement continue en fond).
- 2e clic sur « Liquidations » : un petit panneau de réglages remplace le changement de sensibilité « en boucle » : **Sensibilité** (Basse / Normale / Haute) et **Couleurs** (Classique, Magma, Feu, Glace, Vert, Gris), retenues sur l'appareil.

### v2830 — Heatmap « Cases + valeurs » : bougie en cours = carnet actuel étendu
- Les cases (une par bougie et par prix) ne sont plus dessinées que pour les **bougies clôturées**. La **bougie en cours** affiche le carnet actuel en **bandes horizontales** qui partent de la bougie jusqu'à l'axe des prix, avec la quantité écrite contre l'axe (par-dessus le profil du carnet, contour sombre pour rester lisible).
- Ces bandes restent affichées à tous les zooms : même quand les cases sont trop petites pour leurs chiffres (« zoome pour voir les valeurs »), la bougie en cours garde son carnet étendu, avec les chiffres dès que la ligne fait au moins 9 px.

### v2840 — Carnet étendu de la bougie en cours : aussi au zoom maximum
- Au zoom maximum, la vue n'est plus considérée « collée au direct » (bouton « Direct » affiché) : la bougie en cours retombait alors en simple case, sans bande étendue. La bande (et le prolongement de la heatmap) dépend maintenant seulement de « la dernière bougie est-elle en cours et à l'écran », quel que soit le zoom ou le décalage.

### v2850 — Mobile : défi du jour + historique du footprint
- **Défi du jour sur téléphone** : les modes sont sur 2 colonnes (le rail défilant débordait et coupait la 1re tuile à gauche) ; les indicateurs du graphique passent à la ligne (la rangée défilante ne défilait pas au doigt : VWAP, RSI… inaccessibles).
- **Footprint « en direct seulement » sur certains réseaux** : si `api.binance.com` ne répond pas (réseau mobile, Wi-Fi d'école…), le site bascule automatiquement sur `data-api.binance.vision` (mêmes données de marché publiques de Binance spot), retenu pour la session : historique du footprint, bougies, carnet. Binance perps n'a pas d'adresse de secours.
- Rappel : la heatmap de liquidité est enregistrée seulement depuis l'ouverture du graphique (aucun historique public des carnets).

### v2860 — Retrait de l'adresse de secours Binance
- Le footprint « en direct seulement » sur mobile venait d'un VPN, pas du site : la bascule automatique vers `data-api.binance.vision` (v2850) est retirée, tout repasse par `api.binance.com` comme avant. Les correctifs du défi du jour sur téléphone (modes sur 2 colonnes, indicateurs à la ligne) sont conservés.

### v2870 — Défi du jour (Classique) : setups nets + raisons du bias à la révélation
- Le principe ne change pas : « ça monte » ou « ça descend », 5 graphiques, mêmes graphiques pour tout le monde.
- **Graphiques choisis** (à partir du défi du **28 octobre 2026**, et dans le mode illimité) : en plus d'avoir vraiment bougé, chaque graphique doit montrer un **setup net**. Sept lectures sont faites sur la partie visible — tendance (EMA 50 / 200), structure (Dow), momentum (RSI / MACD), supports / résistances, VWAP et profil, cassures et liquidité, flux acheteurs / vendeurs — et il faut au moins 2 lectures de plus dans un sens que dans l'autre. Fini les graphiques « pile ou face ». Les défis d'avant le 28 octobre (et leurs archives) gardent leurs graphiques.
- **À la révélation** : bloc « Les raisons du bias » — chaque lecture avec ▲ / ▼ / – et sa raison en une phrase, le bilan (ex. « haussier, 4 ▲ · 2 ▼ »), puis « setup validé » ou « le setup a échoué : un bias se construit sur des probabilités, pas des certitudes ». Les repères des lectures qui vont dans le sens du setup sont dessinés sur le graphique. La lecture du thème du jour reste en dessous.

### v2880 — Défi du jour : price action à la révélation + outils de dessin
- **Quatre lectures de price action** ajoutées aux « raisons du bias » (et prises en compte dans le choix des graphiques à partir du 28 octobre), toujours **dessinées sur le graphique à la révélation** :
  - *Chandeliers* : avalement haussier / baissier, marteau, étoile filante (pin bars près des plus bas / hauts), doji, inside bar — sur les 3 dernières bougies, repère sur la bougie.
  - *Ligne de tendance* : par les deux derniers creux montants (ou sommets descendants), en tirets, prolongée jusqu'à la dernière bougie ; tenue ou cassée.
  - *Retracement de Fibonacci* : sur le dernier grand swing (80 bougies), niveaux 0 → 1 et golden zone 0,618–0,786 ; où se trouve le prix.
  - *Figure chartiste* : double sommet / double creux, ligne de cou, confirmé ou en formation.
- **Outils de dessin** pendant la partie (défi Classique, à côté des indicateurs) : ligne de tendance en tirets (glisser), ligne horizontale (clic), Fibonacci (glisser du début à la fin du swing, golden zone surlignée), pinceau (dessin libre), tout effacer. Les dessins restent en place à la révélation et sont effacés au graphique suivant. Au doigt, le graphique ne fait plus défiler la page tant qu'un outil est actif.

### v2890 — Défi du jour : profil de volume sur le graphique
- Les résultats parlaient de POC / VAH / VAL alors que le graphique n'avait pas de profil de volume. Nouveau bouton **« Profil de volume »** dans les indicateurs du défi Classique (activé par défaut) : profil des bougies visibles jusqu'à la coupure, à gauche du graphique (achats / ventes quand Binance les donne), value area plus marquée, lignes **POC**, **VAH**, **VAL** étiquetées. Même calcul que la lecture « VWAP et profil de volume » de la révélation : les niveaux cités sont ceux affichés. Marche aussi en « Vue d'ensemble ».

### v2900 — Défi du jour : annuler / supprimer les tracés, VWAP et profil ancrés, révélation plus lisible
- **Annuler / supprimer** (défi Classique) : Cmd / Ctrl + Z annule le dernier tracé (Cmd / Ctrl + Maj + Z ou Y le rétablit) ; un clic sur un tracé le sélectionne (surligné), Suppr / Retour arrière l'efface ; pendant un tracé (bouton encore appuyé, position pas encore posée), Suppr ou Échap l'annule. Bouton « Annuler » dans la barre (pour le téléphone). « Tout effacer » s'annule aussi.
- Terminal : Suppr annule aussi un tracé commencé mais pas encore posé (avant : seulement Échap). Cmd / Ctrl + Z y existait déjà.
- **Nouveaux outils** : *VWAP ancré* (clic sur la bougie de départ, VWAP jusqu'à la dernière bougie affichée — prolongé à la révélation) et *profil de volume ancré* (glisser de la première à la dernière bougie : profil, value area, POC / VAH / VAL, cadre ; jamais calculé sur les bougies cachées).
- **Révélation lisible** : une seule lecture dessinée à la fois. Par défaut la première qui va dans le sens du setup (ligne de tendance, figure, chandelier, Fibonacci, puis structure…). Un clic sur une raison (ou sur « Lecture du thème du jour ») dessine la sienne ; l'analyse complète reste écrite.

### v2910 — Défi du jour : outils de dessin sans garder le bouton appuyé
- Comme sur le graphique du terminal : 1er clic = début du tracé, la souris déplace l'aperçu, 2e clic = fin (au doigt : deux touchers). Vaut pour la ligne de tendance, le Fibonacci et le profil de volume ancré ; pinceau : clic pour commencer, on dessine en bougeant, clic pour finir. Glisser bouton appuyé marche toujours. Entre les deux clics, Suppr ou Échap annule le tracé.

### v2920 — Défi du jour : déplacer les tracés
- Sans outil sélectionné, survoler un tracé affiche la main ; le faire glisser le **déplace** (ligne de tendance, horizontale, Fibonacci, VWAP ancré, profil ancré, pinceau). Échap pendant le déplacement le remet à sa place. Le clic sélectionne toujours le tracé (Suppr pour l'effacer).
- Vérifié : Suppr / Retour arrière annulent bien un tracé commencé (1er clic posé, 2e pas encore) dans le défi comme sur le graphique du terminal — fonctionne à partir de la v2900 (à mettre en ligne puis recharger la page).

### v2930 — VWAP et profil ancrés comme sur le graphique du terminal, sans fond de cadre
- Défi du jour, **VWAP ancré** : même fonctionnement que le terminal. Une fois l'outil choisi, l'aperçu suit la souris bougie par bougie ; un clic fixe l'ancre et désélectionne l'outil. Même calcul (prix typique pondéré par le volume), même couleur cyan, triangle sous la bougie d'ancrage, étiquette « AVWAP » sur l'axe des prix.
- Défi du jour, **profil de volume ancré** : rendu identique au terminal (barres achat/vente, zone de valeur plus marquée, POC plein, VAH/VAL en pointillés avec étiquettes, étiquette « POC » sur l'axe). **Plus de fond ni de cadre** : seul le profil est visible ; contour pointillé uniquement quand le tracé est sélectionné.
- Terminal : le profil ancré n'a plus de fond de cadre non plus (contour seulement s'il est sélectionné).

### v2940 — Défi du jour : RSI en surachat = biais baissier
- Lecture « Momentum (RSI / MACD) » : RSI ≥ 70 = **surachat → biais baissier** (repli attendu) ; RSI ≤ 30 = **survente → biais haussier** (rebond attendu) ; entre les deux, zone neutre. Avant, un RSI à 79 était compté haussier (« momentum fort »).
- Priorité : divergence RSI d'abord, puis surachat / survente, sinon MACD (au-dessus du signal et de zéro = haussier, l'inverse = baissier). Quand le biais vient du MACD, c'est la phrase MACD qui s'affiche dans les raisons.
- Fiche de cours Momentum mise à jour en conséquence.

### v2950 — Défi du jour : lecture « Ligne de tendance » retirée
- La ligne de tendance automatique n'est plus une des raisons du bias : elle ne vote plus, n'apparaît plus dans « Les raisons du bias » et n'est plus tracée à la révélation. Les autres lectures sont inchangées.
- L'outil de dessin « Ligne de tendance » (tirets) reste disponible pour tracer soi-même.

### v2960 — Défi du jour : Classique débutant + nouvel onglet « Bias » ; menu TPO en plein écran
- **Classique = niveau débutant.** On tranche toujours « ça monte / ça descend ». À la révélation, il n'y a plus que 5 raisons du bias :
  - **Structure HTF** : celle de l'unité de temps supérieure (15 min → 1 h, 1 h → 4 h, 4 h → 1 jour). Elle **compte double** et se dessine sur la **vue d'ensemble** (HH / HL / LH / LL + niveau d'invalidation).
  - **Structure LTF** : celle du graphique.
  - **EMA 50 / 200.**
  - **RSI 14** : au-dessus de 70 = surachat → baissier ; sous 30 = survente → haussier.
  - **Liquidité** : une prise de liquidité récente (sweep) donne le sens inverse ; sinon, des sommets ou creux égaux encore intacts attirent le prix.
- Le Classique n'affiche plus la lecture du thème du jour. À partir du 28/10, il ne retient que des graphiques au bias net selon ces 5 lectures.
- **Nouvel onglet « Bias » (avancé)**, à côté de Classique / Order flow / Fondamental… C'est le défi complet construit jusqu'ici :
  - les lectures : structure HTF + LTF, tendance, chandeliers, Fibonacci, figures, momentum, S/R, VWAP / profil, SMC, CVD, plus le thème du jour ;
  - les outils de dessin.
- Le Bias a ses propres graphiques du jour (différents du Classique), son classement, son mode illimité et ses archives (à partir du 27/10). Il ne compte pas dans la série de jours. Le classement général passe à 5 modes.
- Parties enregistrées dans `daily/{jour}_bias/plays/{uid}`, sous les mêmes règles Firestore que le Classique : **pas de règles à redéployer**. L'admin peut réinitialiser la partie Bias d'un trader.
- Pendant la révélation, le bouton « Vue d'ensemble » est utilisable.
- Indicateur **CVD** (delta cumulé) ajouté aux outils du défi, dans les deux onglets.
- **Correctif :** en plein écran, le clic droit sur un TPO n'ouvrait plus le menu. Les menus du graphique (TPO, réglages des liquidations, carnet) s'ouvrent désormais dans le graphique plein écran.

### v2970 — Défi du jour : lecture de structure HTF / LTF revue (grands swings + cassures)
- Avant, la structure se lisait sur les deux derniers petits sommets et creux. Une simple correction dans une hausse (un sommet un peu plus bas) donnait « pas de structure nette », même sur une vue d'ensemble clairement haussière.
- Maintenant, on ne garde que les **grands swings** : un mouvement d'au moins 2,5 ATR en HTF, 3 ATR sur le graphique. La tendance se lit par les **cassures** :
  - **haussière** dès qu'une clôture casse le dernier sommet de swing, et elle le reste tant que le creux qui protège le mouvement (higher low) tient ;
  - **baissière** dans le cas inverse.
- **Range** quand aucune cassure nette n'a eu lieu, ou quand une première cassure contre la tendance (CHoCH) est aussitôt reprise (prix revenu de l'autre côté du niveau).
- Sur la vue d'ensemble : HH / HL / LH / LL des grands swings, plus le niveau d'invalidation. Sur le graphique : la même chose, avec le repère BOS.
- Valable pour les lectures « Structure HTF » et « Structure LTF » des onglets Classique et Bias. Les graphiques du Classique sont triés avec cette nouvelle lecture à partir du 28/10.

### v2980 — Heatmap de liquidité : portée du carnet réglable (±1 à ±10 %)
- Avant, la heatmap n'enregistrait que les ordres à **±1 %** du prix.
- Nouveau réglage **Réglages de la heatmap › Portée du carnet** : ±1 %, ±2 % (par défaut), ±5 %, ±10 %. Changer la portée redémarre la heatmap, car les carnets passés ne sont pas conservés.
- **Binance spot** : si la portée dépasse 1 %, la photo initiale du carnet passe de 1 000 à **5 000 niveaux** (une seule requête, poids 250 sur la limite Binance), puis le flux @depth complète le carnet au fil des minutes.
- **Binance perps** : 1 000 niveaux au plus (limite de l'API).
- **Hyperliquid** (20 niveaux par côté) : un 2e abonnement `l2Book`, regroupé plus grossièrement, couvre la portée choisie au-delà du carnet fin.
- **Pas de stockage** : il reste à 0,5 × 10ⁿ ; il passe à la puissance de 10 suivante si la portée demandait plus de 12 000 lignes (≈ 25 Mo de mémoire au plus pour 4 h).
- Aucun appel Firebase.

### v2990 — Carnet d'ordres : prix de la bonne source, profil de séance complet
- **Prix actuel** : la ligne surlignée et le centrage automatique du carnet suivaient le prix du site (Binance spot), même avec la source Binance perps ou Hyperliquid. Ils suivent maintenant la dernière transaction de la source du carnet (ou, à défaut, le milieu du carnet). Le menu Long / Short limite compare aussi le prix cliqué aux meilleurs bid / ask de ce carnet.
- **Profil de séance (Δ, Vol, POC, VAH, VAL, VWAP)** : il ne couvrait que les transactions chargées, soit 40 000 en spot et 12 000 en perps, donc souvent la dernière heure seulement. Les prix touchés plus tôt dans la journée restaient vides.
- Le début de la séance (depuis 00:00 UTC) est maintenant complété avec les **bougies 1 min** de la même source. Le volume est réparti sur le haut-bas de chaque minute ; achats et ventes sont séparés d'après le volume acheteur (taker buy). C'est au plus 2 requêtes légères. L'en-tête indique « Vol depuis 00:00 (estimé jusqu'à HH:MM) ».
- Hyperliquid : profil toujours limité aux transactions reçues depuis l'ouverture du carnet.

### v3000 — Page EDB+ : vitrine avec de vraies captures du graphique
- Nouvelle section « **Les outils pro, en vrai** » sur la page EDB+ (non-membres), juste après « Ce que tu débloques ». 4 onglets : Footprint + heatmap de liquidité, TPO / Market Profile, Heatmap des liquidations, Sur mobile. Un clic sur la capture l'ouvre en grand. Sur mobile, les onglets défilent et la description s'affiche sous l'image.
- La page verrouillée « Footprint, TPO & order flow » montre maintenant la vraie capture footprint + heatmap au lieu de la tuile sans image.
- Comparatif Gratuit / EDB+ : la ligne mentionne aussi la heatmap de liquidité.
- **Nouveaux fichiers à pousser avec index.html** : `img/ep-footprint-heatmap.webp`, `img/ep-tpo.webp`, `img/ep-liquidations.webp`, `img/ep-mobile.webp` (≈ 270 Ko au total, chargés seulement quand la section est affichée).

### v3001 — Images de la vitrine EDB+ à la racine du dépôt
- Les captures de la vitrine EDB+ sont maintenant lues à la racine du site (`ep-footprint-heatmap.webp`, `ep-tpo.webp`, `ep-liquidations.webp`, `ep-mobile.webp`), comme les autres images des pages (concours-hero.jpg, quiz-hero.jpg…). Avant, la page les cherchait dans `img/`.

### v3002 — Onglets TPO / Liquidations : aperçu avec la vraie capture pour les non-membres
- Avant, un non-membre qui cliquait sur « TPO » ne voyait qu'un panneau « réservé aux membres EDB+ ». Sur « Liquidations », il avait un simple message puis une redirection.
- Maintenant, une fenêtre d'aperçu s'ouvre :
  - la capture réelle (`ep-tpo.webp` ou `ep-liquidations.webp`, à la racine du dépôt) et une phrase d'explication ;
  - les boutons **Essayer 24 h gratuitement** (si l'essai n'a pas déjà été utilisé) et **Découvrir EDB+ · 25 € / an** ;
  - un clic sur l'image mène aussi à la page EDB+.

### v3003 — Admin : voir et gérer l'essai gratuit EDB+ de 24 h
- **Liste des traders** :
  - étiquette « **Essai · 20 h 59** » (essai en cours, avec le temps restant) ou « **Essai utilisé** » (terminé, pour les non-membres). La date de début s'affiche au survol ;
  - nouveaux filtres « **Essai en cours** » et « **Essai utilisé** ».
- **Gérer › Accès › Essai 24 h…** :
  - **Offrir** : l'essai démarre tout de suite pour 24 h, même s'il a déjà été utilisé ;
  - **Réactiver** : le champ est effacé, le trader pourra relancer lui-même ses 24 h depuis la page EDB+ ;
  - **Arrêter** : l'essai en cours se termine maintenant et compte comme utilisé ;
  - case « Prévenir le trader » (cochée par défaut) : message automatique dans sa conversation EDB+.
- Le champ modifié est `edbPlusTrialStartedAt` du document trader. Les règles Firestore actuelles laissent déjà l'admin l'écrire : **rien à redéployer**. Le trader voit le changement au prochain chargement de la page.

### v3010 — Replay : le vrai graphique du terminal (indicateurs, TPO, liquidations)
- Pendant une séance Replay, la carte « Graphique » du terminal est déplacée dans la séance, à la place de l'ancien graphique simplifié. Elle affiche un marché virtuel (« BTC · Replay ») nourri par les bougies 1 min déjà révélées. On retrouve tout le graphique du terminal :
  - unités de temps 1m → 1S (regroupées à partir des bougies révélées, avec le contexte d'avant la séance), zoom, défilement, thèmes de bougies ;
  - tous les indicateurs : EMA, VWAP, profils de volume, CVD, RSI, MACD… Le volume et le volume acheteur des bougies sont maintenant chargés ;
  - outils de dessin, gardés pendant toute la séance ;
  - **TPO** (passage en 30m comme dans le terminal) ;
  - **heatmap des liquidations** pour les séances des 30 derniers jours (open interest Binance de la période de la séance, sans rien montrer après l'instant joué). Pour les séances plus anciennes ou mystère, un message l'explique ;
  - « Mes trades » montre les entrées / sorties de la séance ;
  - la position de la séance s'affiche comme dans le terminal (entrée, PnL, liquidation) ; « + TP » / « + SL » se glissent sur le graphique et modifient la position de la séance.
- **Lecture** : « +1 » et la vitesse suivent l'unité de temps choisie sur le graphique. Le compte à rebours de bougie suit l'heure de la séance.
- **Séance mystère** : les dates de l'axe sont décalées vers l'an 2000, d'un nombre entier de semaines (heures et jours de la semaine justes, époque cachée).
- **Non disponibles en Replay** (il faut les transactions et le carnet en direct) : footprint et heatmap de liquidité. Un message le signale une fois.
- **Retour au terminal** : la carte y retourne dès qu'on termine, quitte la séance ou change de page (symbole, unité de temps et source d'origine rétablis). Revenir sur Replay pendant une séance la remet dans la séance.
- **Sécurités** :
  - impossible de passer un ordre du terminal sur le marché virtuel : ticket, ordre limite et brouillon sur le graphique sont refusés ; les boutons Short / Long du graphique ouvrent la position de la séance ;
  - les dessins du Replay ne sont pas enregistrés dans ceux du terminal ;
  - la bougie « en direct » de l'horloge n'est pas ajoutée au marché virtuel.
- Si la carte Graphique n'existe pas, l'ancien graphique simplifié du Replay reste utilisé.

### v3011 — Replay : plus d'historique sur le graphique, message des liquidations corrigé
- Le graphique du Replay charge **1 000 bougies** d'avant la séance (500 avant), comme le terminal. Dézoomer ou remonter le temps en charge 1 000 de plus à chaque fois, jusqu'à 6 000.
- Séance mystère : le message des liquidations donne la vraie raison. La date est tirée il y a plus de 40 jours, et Binance ne garde l'open interest que 30 jours.

### v3101 — Nouvelle page « Jeux » : Chartle, Puzzles Elo, Plus ou moins + XP, série et ligues
- **Accès** : nouvel onglet **Jeux** dans le menu, après Défi du jour. Lien direct : `?jeux`. Accessible à tous pour l'instant ; la partie EDB+ est à définir plus tard.
- **Chartle** (Wordle du graphique) :
  - un actif par jour, le même pour tout le monde (cycle mélangé sur 24 actifs Binance : cryptos et or via PAX Gold) ;
  - environ 6 mois de bougies journalières, sans nom, sans prix et sans date ;
  - 6 essais ; chaque essai affiche la catégorie (✓ / ✗) et l'année de lancement (✓, ↑ plus récent, ↓ plus ancien) ;
  - indices dès la 2ᵉ erreur : période, variation, ordre de grandeur du prix, première lettre ;
  - à la fin : prix et dates révélés, résultat à partager en carrés de couleur ;
  - 80 XP en 1 essai → 30 XP en 6 ; 10 XP si raté.
- **Puzzles (Elo)** :
  - une vraie situation (bougies 15 min, 1 h ou 4 h, mêmes données que le Défi du jour) ; on choisit long ou short, objectif 2 ATR, stop 1 ATR ;
  - seules sont gardées les situations où un côté touche son objectif pendant que l'autre se fait stopper ;
  - classement Elo (1 200 au départ, K = 32 puis 20) ;
  - difficulté selon les lectures du bias : facile quand elles vont dans le sens du résultat, difficile sinon ; on reçoit le puzzle le plus proche de son Elo ;
  - après la réponse : bougies révélées, variation d'Elo, raisons du bias cliquables (dessinées sur le graphique) ;
  - 15 XP par bonne réponse, 5 sinon, 150 XP max par jour.
- **Plus ou moins** :
  - performance d'un actif sur une année civile (bougies mensuelles Binance, gardées une semaine sur l'appareil) ;
  - l'actif suivant a-t-il fait plus ou moins ? On enchaîne jusqu'à l'erreur, record personnel ;
  - 5 XP par bonne réponse, 100 XP max par jour.
- **Couche commune** :
  - XP et niveau ; série de jours (au moins un jeu par jour) ;
  - ligue de la semaine : Bronze, Argent, Or, Platine, Diamant. À la première visite de la semaine suivante, les 20 % premiers (dès 100 XP) montent et les 20 % derniers redescendent (ligues de 6 joueurs ou plus). Une semaine sans jouer fait redescendre d'un cran.
- **Données** :
  - tout est sur le document du trader : `games` (état), `gTier`, et un champ par semaine et par ligue, `gxl_AAAA_Wss_ligue` (XP de la semaine). Le classement est trié par Firestore sur ce champ (index automatique, rien à créer) ;
  - les champs de plus de 2 semaines sont effacés ;
  - **aucune règle Firestore à redéployer** ;
  - coût : 1 écriture différée après chaque partie, 30 lectures au plus pour la ligue (gardées 2 min), 100 lectures une fois par semaine pour le bilan.

### v3102 — Jeux réservés aux admins (phase de test)
- Le bouton « Jeux » du menu n'apparaît que pour les admins. Un non-admin qui ouvre la page (lien `?jeux`) est renvoyé au terminal, ou voit « Bientôt disponible ».
- Pour ouvrir à tous plus tard : retirer le `hidden` / la condition `state.isAdmin` dans `updateAdminNavVisibility()` et `renderGames()`.

### v3103 — Page « Jeux » retirée
- Chartle, Puzzles et Plus ou moins sont retirés, ainsi que la couche XP / ligue, l'onglet Jeux et le lien `?jeux`. Le code revient exactement à la v3011, avec le numéro de version augmenté.
- Les champs déjà écrits par les admins pendant le test (`games`, `gTier`, `gxl_…`) restent sur leur document trader, sans effet. On peut les laisser.

### v3110 — Jeux (admins, en test) : Quiz graphique
- Onglet **Jeux** de nouveau dans le menu, **réservé aux admins** (non-admins : bouton caché, page « Bientôt disponible »).
- **Quiz graphique** : une question, quatre vrais graphiques A / B / C / D, on choisit celui qui correspond. 10 questions par partie, record gardé sur l'appareil.
- Graphiques : mêmes sources que le Défi du jour (Binance, bougies 15 min / 1 h / 4 h, 2021 → aujourd'hui). 120 bougies affichées, sans prix ni date ; 70 pour les prises de liquidité, 40 pour les chandeliers.
- La bonne réponse est **calculée sur le graphique lui-même**, jamais sur la suite. Les leurres sont nettement à l'opposé, pour éviter les questions ambiguës.
- 13 types de questions :
  - structure haussière / baissière / range (grands swings + cassures, comme la lecture HTF / LTF) ;
  - tendance de fond EMA 50 / 200 haussière / baissière (EMA affichées) ;
  - RSI en surachat / survente (RSI affiché) ;
  - double sommet / double creux (leurres sans deux sommets ou creux proches) ;
  - prise de liquidité sous un creux / au-dessus d'un sommet ;
  - avalement haussier / baissier sur la dernière bougie.
- Après la réponse : le bon graphique est entouré et annoté (HH / HL…, BOS, invalidation, figure, sweep), avec l'explication, l'actif et l'unité de temps.
- Coût : environ 24 requêtes Binance par lot de graphiques, rechargé en fond. Aucun appel Firebase.

### v3120 — Quiz graphique v2 (admins, en test)
- **Questions retirées** : avalements haussier / baissier.
- **Critères resserrés pour lever l'ambiguïté** :
  - **Range** : pente quasi nulle, faible déplacement net, au moins deux touches en haut et en bas ; les leurres sont des tendances franches, plus de « range » parmi les mauvaises réponses.
  - **EMA** : tendance des moyennes valable seulement si elle tient depuis au moins 30 bougies, avec un écart net et une pente (plus de croisement sur la dernière bougie).
  - **Prise de liquidité** : la mèche doit dater des 8 dernières bougies et le prix doit déjà s'en être éloigné d'au moins 0,8 ATR, sans nouvel extrême. Le texte décrit ce qui est visible.
- **25 types de questions en 5 thèmes** :
  - structure (haussière, baissière, range) ;
  - tendance (EMA 50/200, golden / death cross, VWAP) ;
  - momentum (RSI surachat / survente, divergences, MACD) ;
  - volume & volatilité (pic de volume, squeeze de Bollinger, clôture au-dessus / sous la value area) ;
  - liquidité & figures (sweeps, sommets / creux égaux, double sommet / creux).
- **Nouvelle page** : hero avec partie mixte, record, parties jouées et taux de réussite ; cartes par thème avec leur taux de réussite ; en jeu, barre de progression, puce de thème, graphiques plus grands (RSI, MACD, volume, profil en sous-panneau selon la question) et explication à côté du bouton suivant ; récapitulatif en liste en fin de partie.
- Coût inchangé : requêtes Binance seulement, aucun appel Firebase.

### v3140 — « Coup d'œil » : ouvert à tous, nouvelle présentation, AMD / volatilité / cluster, suivi admin
- **Nouveau nom** : l'onglet « Jeux » devient **Coup d'œil** (icône œil), et il est maintenant **ouvert à tous les comptes**.
- **Nouvelle présentation**, sans tuiles :
  - en-tête éditorial (titre en Instrument Serif, ajouté à l'import Google Fonts) posé sur un vrai graphique de la sélection ;
  - bande de chiffres : record, parties, justesse, meilleure série ;
  - **Sommaire** en liste numérotée 01 → 05 : chaque chapitre liste ses questions et affiche ton taux de réussite.
- **En jeu** : la question est dans une colonne à gauche (progression, chapitre, score, série) et les 4 graphiques à droite, à la hauteur de l'écran. L'explication s'affiche sous la question. Raccourcis clavier : **A B C D** (ou 1 2 3 4) pour répondre, **Entrée** pour continuer. Sur mobile : question, graphiques, puis explication.
- **Fin de partie** : grand score, détail par chapitre, liste des 10 questions.
- **Nouvelles questions** :
  - **AMD** (Structure) :
    - range d'au moins 20 bougies (A) ;
    - fausse sortie d'un côté, revenue dans le range en 6 bougies au plus (M) ;
    - départ de l'autre côté, mesuré sur les clôtures : au moins la hauteur du range et 2 ATR, et le prix doit encore être sorti à la fin du graphique (D).
    
    Leurres : cassures franches sans fausse sortie, ou tendances nettes. Tout graphique qui ressemble de près ou de loin à un AMD est écarté des leurres.
  - **Le plus volatil / très peu volatil** (Volume) : on compare la taille médiane des bougies en % du prix. Il faut un écart d'au moins 1,8 × avec les trois autres graphiques, et l'amplitude totale doit aller dans le même sens. Les 4 graphiques sont dessinés **à la même échelle en %** (lignes tous les x %).
  - **Cluster liquidé puis fade** (Liquidité) : au moins 3 sommets (ou creux) intacts empilés à 0,8 ATR près. Une mèche les perce avec un volume au moins 2 fois la normale. Le prix repart ensuite d'au moins 2 ATR (en clôture) et reste de l'autre côté. Leurres : aucun sweep suivi d'un retournement et aucune grosse mèche ; de préférence un cluster percé suivi d'une continuation.
- **Stats en ligne** : document `glance/{uid}`, une seule écriture par partie (à la fin, ou quand on quitte en cours de route). Il contient : parties, record, justesse, meilleure série, détail par chapitre et par type de question, 20 dernières parties. Il sert de référence sur tous les appareils.
- **Admin › nouvel onglet « 👁 Coup d'œil »** :
  - qui a joué : parties, record, justesse, série, % par chapitre, dernière partie (score, interrompue ou non, quand) ;
  - les types de questions les plus ratés ;
  - **Réinitialiser** un joueur, ou **Tout réinitialiser**.
- **À déployer** : règles Firestore. Nouveau bloc `match /glance/{uid}` : lecture par le trader ou un admin ; écriture par le trader, avec contrôles de type ; suppression par un admin. Le fichier `firestore.rules` est déjà à jour dans `paper-tape-deploy` : `firebase deploy --only firestore:rules`. Sans ce déploiement, le jeu marche mais les scores restent sur l'appareil, et l'onglet admin affiche une erreur.
- Coût : Binance (gratuit) pour les graphiques. Côté Firebase, 1 lecture à l'ouverture et 1 lecture + 1 écriture par partie.

### v3141 — Coup d'œil : la question reste visible
- Lancer une partie depuis le bas du sommaire gardait la position de défilement : on arrivait sur le bas des graphiques, sans voir la question. La page remonte maintenant en haut au lancement, à chaque nouvelle question et sur l'écran de fin.

### v3150 — « Coup d'œil » devient « Chart Check »
- Nouveau nom partout : menu (libellé court « Check »), titre de la page, onglet et messages de l'admin.
- Nouvelle icône : chandeliers + coche.
- Rien d'autre ne change : collection `glance/{uid}` et règles Firestore identiques.

### v3160 — Fermer une position depuis le graphique ; mention « Live » retirée
- **✕ sur la ligne de position** : sur le graphique du terminal, une croix suit l'étiquette « LONG / SHORT · PnL ». Un clic ouvre la fenêtre **Fermer la position** :
  - réglée sur **100 %** par défaut ;
  - boutons 25 / 50 / 75 / 100 %, saisie libre en % ou en quantité ;
  - le bouton affiche « Fermer toute la position » ou « Fermer cette part » selon la part choisie.

  À 100 %, c'est la clôture normale (même historique que le bouton Fermer). Sinon, c'est une clôture partielle. Pas de croix en Replay, qui a ses propres contrôles.
- La fenêtre « Clôture partielle » de la liste des positions reste à 50 % par défaut ; une saisie à 100 % y fait aussi une clôture normale.
- En-tête : la mention « Live · Binance + Hyperliquid » en haut à gauche est supprimée.

### v3170 — Admin : temps passé par page
- **Suivi** : le compteur de temps existant (toutes les 30 s, onglet ouvert et visible) note aussi la page affichée : Terminal, Défi du jour, Chart Check, Replay, Classement… Deux nouveaux champs dans le document du trader :
  - `timeByView` : cumul par page ;
  - `viewDays` : détail jour par jour, 14 jours gardés.

  Ils sont envoyés avec les sauvegardes habituelles : **aucune écriture en plus**, **pas de règles à redéployer**.
- **Admin › nouvel onglet « ⏱ Pages »** :
  - temps total par page, du plus au moins utilisé, avec une barre, la part du total, le nombre de traders et la moyenne par trader ;
  - période : Aujourd'hui, 7 jours ou Depuis le début ;
  - un clic sur une page affiche les 10 traders qui y passent le plus de temps ;
  - utilise la liste des traders déjà chargée par l'admin, donc aucune lecture Firestore en plus.
- **Fiche d'un trader** (Gérer) : nouvelle section « Temps par page » (7 derniers jours et depuis le début).
- Les données commencent à la v3170 : chaque trader doit recharger la page pour être suivi.

### v3180 — Image du Replay
- Nouvelle image **`ep-replay.webp`** (1400 × 906, 54 Ko), à pousser **à la racine du dépôt** avec index.html.
- Elle montre la vraie page Replay : séance « Le krach du yen », bougies 15 min, short x5 en gain pendant la chute, barre de lecture.
- Les bougies de la capture sont **reconstruites** pour suivre l'allure du 4-5 août 2024 (≈ 58 400 → 49 300 $), car l'historique Binance n'était pas joignable depuis l'environnement de capture. Dans l'appli, le Replay utilise les vraies bougies Binance.
- Utilisée à deux endroits :
  - sur la tuile « Le Replay » de la page EDB+ et de son aperçu verrouillé (avant : pas d'image) ;
  - dans la vitrine « Les outils pro, en vrai », nouvel onglet « Replay des grandes séances » (5 onglets).

### v3190 — Cartes PnL refaites (positions en cours + historique récent)
- **Une seule carte pour les deux** : « Partager » d'une position ouverte (PnL latent, prix mark) et 🪪 « Carte PnL » de l'historique (PnL réalisé, prix de sortie, motif : TP, SL, liquidation, clôture partielle). Avant, l'historique n'avait qu'un petit encadré HTML à prendre en capture d'écran.
- Image **1080 × 1350** (format Instagram 4:5). Elle contient :
  - le ROE (sur marge) en très grand et le PnL en $ ;
  - l'actif avec son icône, le sens et le levier ;
  - un **mini graphique avec les vraies bougies** du marché sur la durée du trade : zone du trade surlignée, ligne et point d'entrée, point de sortie / mark (une requête publique Binance / Hyperliquid, mise en cache). Sans historique, ou avec des bougies d'une autre échelle, une jauge entrée → sortie le remplace ;
  - entrée, sortie / mark, durée, statut, date et pseudo.
- **4 styles** :
  - **Signature** : sombre, couleurs du thème, halo vert ou rouge selon le résultat, chiffres en Instrument Serif ;
  - **Ticket** : ticket de caisse « paper tape », papier crème déchiré, lignes à points, code-barres ;
  - **Néon** : synthwave, chiffres lumineux ;
  - **Clair** : éditorial sur fond clair.
- **Actions** : Télécharger, **Copier l'image** (nouveau, à coller dans Discord / WhatsApp), Partager (téléphone). Sur un trade de l'historique : **Envoyer dans le Chat**, comme avant.
- Aucun appel Firebase.

### v3200 — Admin : ajouter un trade passé, rejoué sur les vrais cours
- **Admin › Gérer › Compte › « Ajouter un trade… »** : actif, Long / Short, date et heure d'entrée, levier, marge, TP et SL en % de mouvement depuis l'entrée.
- **« Simuler sur les vrais cours »** :
  - charge les bougies réelles (Binance / Hyperliquid) à partir de la date choisie ;
  - entrée à l'ouverture de la bougie 1 min ;
  - sortie au premier niveau touché : SL, TP ou liquidation. La liquidation l'emporte si elle arrive avant le SL. Si le SL et le TP tombent dans la même bougie, le SL est retenu, comme pour le rattrapage hors ligne ;
  - recherche en bougies 1 min sur ≈ 2 jours, puis 15 min sur ≈ 1 mois, puis 1 h sur ≈ 4 mois.

  L'aperçu affiche l'entrée, la sortie avec date et heure, TP / SL / liquidation, le PnL, le % sur marge et les frais. Si ni le TP ni le SL ne sont touchés jusqu'à aujourd'hui, la fenêtre le signale et rien n'est ajouté.
- **« Ajouter au compte »** :
  - le trade clôturé s'insère dans l'historique du **compte normal**, à sa date : Historique récent, calendrier PnL, carte PnL ;
  - les frais suivent les mêmes règles que closePosition (taker 0,04 % à l'entrée et à la sortie ; frais de liquidation à la place en cas de liquidation) ;
  - mise à jour du cash, de l'équité (donc du classement), du PnL de la semaine (ou du point de départ de la semaine si le trade est plus ancien), des stats (gains / pertes, séries, meilleur / pire trade) et du nombre de trades ;
  - on peut en ajouter plusieurs à la suite.
- Le **compte prop firm** n'est jamais touché.
- Chaque trade ajouté porte `adminAdded: true` et `addedBy`. Il n'apparaît que dans le détail admin du trader (« ajouté par l'admin »), pas côté trader.
- Écriture via `adminOverridePatch` (rev + 2, adminEpoch + 1) : le trader récupère le changement comme pour les autres actions admin. **Pas de règles à redéployer.**

### v3201 — Admin : mention « ajouté par l'admin » retirée
- Dans le détail d'un trader, un trade ajouté depuis « Ajouter un trade… » s'affiche maintenant comme n'importe quel trade. Le champ `adminAdded` reste dans les données, sans être affiché.

### v3210 — Admin : « Ajouter un trade » retiré
- La fonction admin qui ajoutait un trade passé rejoué sur les vrais cours (v3200) est supprimée : bouton, fenêtre, simulation et styles.
- Les trades déjà ajoutés restent dans l'historique des comptes concernés.

### v3220 — Multi-graphiques en plein écran
- En plein écran, nouveau bouton **« + Graphique »** dans l'en-tête : ajoute un graphique à côté du graphique principal. Chaque graphique est un panneau avec un onglet.
- **Disposition à la main** :
  - **glisser un onglet** sur un autre panneau fait apparaître une croix de dépôt : centre = onglets empilés dans le même panneau ; gauche / droite / haut / bas = côte à côte, avec un aperçu de la zone ;
  - contre un bord de l'écran, le graphique se cale sur toute la hauteur ou la largeur ;
  - les **séparateurs** se glissent pour redimensionner.
- **Boutons de chaque panneau** :
  - **—** réduit le graphique dans la barre du bas, un clic l'y rouvre ;
  - **⤢** l'agrandit seul, un nouveau clic revient à la disposition ;
  - **×** le ferme ;
  - un clic sur un onglet l'affiche.
- **Graphique principal** (★) : c'est le graphique habituel, avec indicateurs, ordres, dessins, TPO, liquidations et TradingView. Il ne se ferme pas et ne se réduit pas, mais se déplace comme les autres. Hors plein écran, rien ne change.
- **Graphiques ajoutés** : graphiques légers avec leur propre actif (liste par catégorie) et leur unité de temps (1m, 5m, 15m, 1h, 4h, 1J). Ils affichent les vraies bougies et le volume, le dernier prix, le réticule avec OHLC, se zooment à la molette et se font glisser pour remonter le temps.
  - Données : 400 bougies via `fetchCandlesRange` (qui renvoie maintenant aussi le volume), rechargées toutes les 20 s ; entre deux rechargements, le dernier prix connu met à jour la bougie en cours.
  - **« ⇄ Principal »** échange un graphique léger avec le graphique principal (actif et unité de temps).
- La disposition est gardée sur l'appareil (localStorage `paperTapeMultiChart`) et revient au prochain plein écran.
- Désactivé sur les écrans de moins de 720 px.
- Aucun appel Firebase.

### v3230 — Multi-graphiques : tous les graphiques complets et tradables
- **Plus de graphique « principal »** : chaque graphique ajouté avec « + Graphique » est un graphique complet, identique au premier :
  - actif, unité de temps, indicateurs, couleurs de bougies, dessins, zoom, TPO / liquidations / TradingView ;
  - trading direct (Short / Long, lignes de position avec TP / SL et ✕) ;
  - chaque graphique garde **ses propres réglages**.
- **Comment c'est fait** :
  - chaque graphique ajouté est une instance du site en mode « graphique seul » (`?ptEmbed=chart&pane=…`) dans une iframe ;
  - un petit script en tête de page range ses réglages de graphique sous des clés propres au panneau (`clé@panneau` : bougies, indicateurs, source, unité de temps, zoom, dessins, levier), en partant des réglages actuels au premier chargement ;
  - en mode graphique seul : pas de suivi du temps, ni de chat, ni d'actus, ni de visite guidée, ni de sauvegarde toutes les 10 s (seulement sur ses propres actions).
- **Même compte partout** : après chaque sauvegarde, la page prévient les autres graphiques et onglets (BroadcastChannel), qui relisent aussitôt le compte. Les conflits restent gérés par le numéro de version (rev) et la résolution de conflit habituelle.
- **Changer d'actif** : clic sur le nom de l'actif en haut du graphique, puis liste avec recherche (marche aussi hors plein écran). L'onglet du panneau suit l'actif et l'unité de temps.
- **Disposition** :
  - survoler un des **5 carrés de la croix** choisit directement l'emplacement ; sinon, la zone du panneau survolée ;
  - pendant un glisser ou un redimensionnement, les graphiques ne captent plus la souris ;
  - les panneaux sont posés en absolu sur leur emplacement et ne bougent jamais dans la page : déplacer un graphique ne le recharge pas ;
  - tous les panneaux ont réduire / agrandir / fermer. Le graphique de la page part dans la barre du bas au lieu d'être fermé.
- **Correctifs** :
  - en plein écran, le sélecteur Graphique / TradingView / TPO / Liquidations ne chevauche plus le bloc de trade ;
  - les fenêtres (TP / SL, fermeture de position…) s'affichent maintenant aussi par-dessus le graphique en plein écran.
- **Coût** : chaque graphique ajouté charge le site et ouvre ses propres flux de prix (gratuits). Côté Firebase : une lecture du compte au chargement, puis une relecture quand un autre graphique sauvegarde.

### v3231 — Multi-graphiques : graphique ajouté en pleine hauteur, cadre orange qui restait affiché
- **Graphique ajouté coupé en hauteur** : dans l'iframe, le graphique restait dans sa colonne et, en « position:fixed », ne prenait que la hauteur de la colonne. Il passe maintenant dans `<body>` et remplit tout son panneau. Une vérification chaque seconde l'y remet si la mise en page des widgets le replace dans sa colonne.
- **Cadre orange qui ne partait plus** : en glissant un onglet au-dessus d'un autre graphique, l'iframe avalait le mouvement ou le relâchement de la souris, et l'aperçu de dépôt restait affiché. Corrections :
  - capture du pointeur sur l'onglet dès l'appui ;
  - les graphiques ne captent plus la souris pendant tout le glisser ;
  - Échap, une interruption du navigateur ou la perte du focus annulent proprement le glisser ;
  - tout reste d'aperçu est supprimé à la fin.

  Même capture pour les séparateurs.

### v3240 — Plein écran : double-clic pour masquer / réafficher la barre du graphique
- En plein écran et dans le multi-graphiques, un **double-clic sur le graphique** masque sa barre : actif, trade rapide, unités de temps, bougies, outils de dessin, indicateurs, Graphique / TradingView / TPO / Liquidations. Le tracé prend alors toute la hauteur, et un nouveau double-clic réaffiche la barre.
- Chaque graphique est **indépendant** : choix gardé par graphique (clé `paperTapeChartCompact`, propre à chaque panneau).
- Un message rappelle comment la réafficher.
- Le double-clic garde ses rôles habituels en priorité : revenir au direct après un défilement, remettre l'échelle des prix en automatique. Il est ignoré sur une ligne d'ordre, un dessin ou pendant un tracé.
- Hors plein écran, rien ne change.
- Petit correctif : plus d'infobulle « Graphique ETH » au survol d'un graphique ajouté.

### v3250 — Investissement repensé : Vue d'ensemble · PEA · Compte-titres
- **Trois pages** (onglets) : une vue d'ensemble, puis une page par enveloppe.
  - **Vue d'ensemble** : patrimoine, gain total et du jour, courbe face au S&P 500 (1M / 3M / 1A / Tout), répartition (par catégorie ou par actif), investissements programmés, dividendes, opérations.
  - **PEA** et **Compte-titres** : chacun a ses lignes, sa courbe, sa répartition, son marché, ses investissements programmés et sa fiscalité. Le marché du PEA ne montre que les titres éligibles ; recherche par nom ou secteur ; colonne dividende ; liste repliée à 12 actifs.
- **Nouveaux comptes** : 50 000 $ déjà versés sur le PEA et 50 000 $ sur le CTO, prêts à investir.
- **Comptes existants inchangés** : lignes, espèces, versements et historique sont conservés. S'il reste des liquidités à placer, un bouton « Liquidités à placer · Verser » les propose toujours.
- **« Retirer » disparaît** de l'interface.
- **Fiche actif** au clic sur une ligne ou un titre :
  - graphique du cours (1J / 1S / 1M / 1A ; 1M / 1A pour les titres européens, en €) avec perf, plus bas et plus haut ;
  - catégorie, secteur, dividende, éligibilité PEA, description ;
  - ta position par enveloppe ;
  - boutons Acheter / Vendre / Programmer.
- **Investissement programmé (DCA)** : montant fixe chaque semaine ou chaque mois, sur un actif et une enveloppe.
  - L'achat passe dès que la Bourse est ouverte. Les échéances manquées sont rattrapées à la visite suivante.
  - Il est noté « non passé » si les espèces manquent.
  - Pause / reprise / suppression.
- **Dividendes simulés** : versés chaque trimestre (15 mars, juin, septembre, décembre) selon un rendement estimé par titre.
  - PEA : brut. CTO : net de la flat tax de 31,4 %.
  - Les ETF capitalisants ne versent rien.
  - Pas de rattrapage pour les comptes ouverts avant cette version : le premier versement tombe au prochain trimestre.
- Données ajoutées dans `invest` : `plans`, `curve` (un point par jour, 400 max, objets — Firestore refuse les tableaux imbriqués), `divAt`, `pea.divs` / `cto.divs`. Les règles Firestore sont inchangées.
- **Cloud Function** `euQuotesRefresh` : écrit aussi `marketData/euHistory`.
  - Un cours par jour de Bourse et par titre européen, au plus toutes les 30 min, 400 jours max.
  - Les titres avec moins de 20 points sont complétés une fois par jour avec l'historique 1 an de Yahoo, si la source répond.
  - **À déployer** : `firebase deploy --only functions:euQuotesRefresh`. Sans ce déploiement, la fiche d'un titre européen affiche « historique en construction ».

### v3260 — ETF obligataires dans le compte-titres
- Nouvelle catégorie **Obligations** dans le marché du compte-titres. Elle compte 4 ETF iShares cotés sur Xetra :
  - Obligations d'État zone euro (EUNH, IE00B4WXJJ64) ;
  - Obligations d'État euro 1-3 ans (IBGS, IE00B14X4Q57) ;
  - Obligations d'entreprises euro (EUN5, IE00B3F81R35) ;
  - Bons du Trésor US 7-10 ans (SXRM, IE00B3VWN518, capitalisant).
- Non éligibles au PEA, comme dans la réalité : le PEA est réservé aux actions européennes, même pour un ETF. Le ticket d'ordre l'explique si on choisit le PEA.
- Dividendes (coupons) simulés comme pour les actions, avec un rendement estimé par ETF. Le SXRM, capitalisant, ne verse rien.
- Cours en € via la Cloud Function `euQuotesRefresh` (ISIN ajoutés dans `EU_QUOTE_ISINS`), historique dans `marketData/euHistory`.
- **À déployer** : `firebase deploy --only functions:euQuotesRefresh`. Sans ce déploiement, ces 4 ETF restent sans cours et ne peuvent pas être achetés.

### v3270 — Obligations en direct (OAT, McDonald's, TotalEnergies, Trésor US, Apple)
- 8 obligations ajoutées à la catégorie **Obligations** du compte-titres (non éligibles au PEA) :
  - OAT 2,70 % 02/2031 ;
  - OAT 3,50 % 11/2035 (FR0014012II5, « OAT 10 ans ») ;
  - OAT 3,00 % 05/2054 (« 30 ans ») ;
  - McDonald's 4,25 % 03/2035 (XS2595417945) ;
  - TotalEnergies 3,647 % 07/2035 (XS3106109849) ;
  - Trésor US 4,25 % 08/2035 (US91282CNT44) ;
  - Trésor US 4,75 % 05/2055 (US912810UK24) ;
  - Apple 4,75 % 05/2035 (US037833FB15).
- **Prix calculé, pas coté.** Une obligation seule n'a pas de cours gratuit fiable, car elle s'échange surtout de gré à gré. Son prix est donc recalculé à partir de la courbe des taux du jour, plus un écart de crédit estimé pour les entreprises (McDonald's +0,85 pt, TotalEnergies +0,70, Apple +0,45).
  - Courbe € : rendements au pair de l'ensemble des États de la zone euro, publiés par la BCE. C'est une approximation pour les OAT.
  - Courbe $ : courbe officielle du Trésor américain, avec Yahoo en secours.
- **Mécanique réelle :**
  - 1 part = 1 000 € ou 1 000 $ de nominal ;
  - prix affiché en % du nominal (« pied de coupon ») ;
  - achat et vente au prix + coupon couru ;
  - coupon versé à sa vraie date : annuel pour les obligations en euros, semestriel pour les US ; net de la flat tax sur le CTO.
- **Fiche obligation :**
  - graphique du prix sur 1 mois ou 1 an, recalculé depuis l'historique des taux ;
  - coupon, échéance, rendement actuariel, prochain coupon, coupon couru, ISIN.
- Ordre bloqué si les taux ont plus de 6 jours.
- **Cloud Function** `euQuotesRefresh` : écrit aussi `marketData/rates`.
  - Courbes € et $ du jour, plus 300 jours d'historique.
  - Mise à jour au plus toutes les 3 h.
  - Historique rempli dès le premier passage.
- Règles Firestore inchangées : `marketData` est déjà lisible.
- **À déployer** : `firebase deploy --only functions:euQuotesRefresh`. Sans ce déploiement, les obligations restent sans prix.

### v3280 — Investir : onglet « Graphiques »
- **Quatrième onglet** dans Investir, avec à gauche la liste de tous les actifs :
  - recherche ;
  - filtres : Tout, Mes lignes, ETF, Actions Europe, Actions US, Semi-conducteurs, Obligations, Matières premières, Crypto ;
  - cours et variation en direct ;
  - point vert sur les actifs détenus.
- **À droite, le graphique complet** de l'actif choisi, avec le widget gratuit « Advanced Chart » de TradingView : même intégration que le Terminal, sans clé API.
  - Unités de temps, outils de dessin et indicateurs ; 1 an en journalier par défaut.
  - Thème clair ou sombre selon le thème du site.
  - Boutons Fiche, Acheter et Ouvrir sur TradingView.
- **Symboles :** Euronext (`EURONEXT:MC`, `CW8`…), Xetra (`XETR:SAP`, `EUNH`…), Nasdaq ou NYSE pour les actions US, TVC pour l'or, l'argent et le pétrole, Binance pour les cryptos. Les ETF « PEA » utilisent les vrais ETF Euronext (PE500, PUST).
- **Obligations en direct :** pas de graphique de prix public. Le graphique affiche leur taux de référence (TVC:FR05Y, FR10Y, FR30Y, US10Y, US30Y), avec une note : quand le taux monte, le prix baisse.
- Le graphique n'est pas rechargé quand la page se met à jour ; dernier actif choisi retenu (`paperTapeInvChart`).
- Certaines Bourses sont en différé de 15 min dans le widget. Les prix des ordres ne changent pas : ce sont toujours ceux de la liste.
- **Boursorama écarté** : pas d'API ni de widget, et récupérer ses graphiques serait du scraping contraire à ses conditions d'utilisation.

### v3281 — Investissement programmé : tous les actifs proposés
- Avant, quand le PEA était sélectionné (le cas par défaut depuis la vue d'ensemble), la liste ne montrait que les titres éligibles au PEA. Elle propose désormais **tous les actifs**, groupés par catégorie (ETF, Actions Europe, Actions US, Obligations, Matières premières, Crypto).
- Les actifs non éligibles portent la mention « · CTO ». En choisir un bascule automatiquement le plan sur le compte-titres, avec un message qui l'explique.

### v3290 — Investir : couleurs du thème + ordres « à l'ouverture »
- **Habillage couleur** : tout dérive du thème choisi (Ember, Sage, Ink, Noir, Gold, Azure) via des variables `--iv-*` sur `:root`.
  - Bandeau patrimoine en carte, avec un halo à la couleur du thème, une grille discrète et le total en dégradé.
  - Gains en pastilles vertes ou rouges.
  - Cartes PEA, compte-titres et dividendes avec un liseré coloré.
  - Onglet actif, filtres et boutons à la couleur du thème ; titres de section avec une barre d'accent.
  - Répartition et icônes d'actifs aux couleurs de leur catégorie.
  - Icônes d'opérations colorées : achat vert, vente rouge, dividende or, mouvement accent.
  - Courbe vide animée ; état vide des investissements programmés mis en valeur.
- **Ordre à l'ouverture** : marché fermé, le ticket propose « Acheter à l'ouverture » (ou « Vendre à l'ouverture ») au lieu d'un bouton grisé.
  - L'ordre est stocké dans `invest.pending` et passe au premier cours disponible après l'ouverture. Pour un titre européen, il attend un cours publié après le passage de l'ordre.
  - Son montant estimé est réservé : espèces pour un achat, titres pour une vente.
  - S'il ne peut plus passer (espèces insuffisantes…), une ligne « non exécuté » apparaît dans les opérations.
  - Carte « Ordres à l'ouverture » sur la vue d'ensemble et sur la page de l'enveloppe, avec un bouton Annuler.
  - Limite : l'exécution se fait quand l'élève a le site ouvert, donc à l'ouverture ou à sa prochaine visite, au cours du moment.

### v3300 — Plein écran : barre d'outils commune à gauche + correctif de hauteur
- **Barre d'outils verticale à gauche** du plein écran, commune à tous les graphiques :
  - tous les outils de dessin (ligne de tendance, trait continu, pinceau, lignes, rectangle, Fibonacci, VWAP ancré, profil de volume ancré, texte) ;
  - Effacer ;
  - masquer / afficher la barre.
- Chaque bouton agit sur le **graphique actif**, celui au cadre orange, qui est le dernier cliqué. Pour un graphique ajouté, la commande passe à son iframe par `postMessage` (`pt:"cmd"`), et l'outil en cours remonte pour rester surligné.
- La barre se replie en une fine bande, et se rouvre d'un clic. Le choix est retenu (`paperTapeMcRail`).
- Les outils de dessin ne sont plus répétés dans la barre de chaque graphique en plein écran ; hors plein écran et sur mobile, rien ne change.
- **Rappel affiché** en haut du plein écran : « Double-clic sur un graphique : masquer / afficher sa barre (marché, trading, unités de temps, outils, indicateurs) ».
- **Correctif** : un graphique pouvait rester dessiné à son ancienne hauteur après avoir masqué sa barre ou redimensionné un panneau. C'était le cas surtout dans Safari et l'app Mac, où le redimensionnement d'un `<svg>` n'est pas toujours signalé. La taille est maintenant suivie aussi sur la zone du graphique et relue après chaque bascule de barre ou redimensionnement de fenêtre.

### v3301 — Graphique ajouté qui ne remplissait pas son panneau (Safari / app Mac)
- **Cause** : en plein écran, le `<svg>` du graphique était en `height:auto`. Safari le dimensionne alors d'après les proportions de son `viewBox`. Ces proportions venaient du tout premier dessin, fait quand l'iframe du graphique ajouté était encore minuscule, et le graphique restait bloqué à cette hauteur.
- **Correctif** : en plein écran, le `<svg>` est posé en absolu sur toute la zone du graphique (`.chart-stage` en `position:relative`, `svg` en `inset 0`, 100 % × 100 %). Sa taille ne dépend plus de son contenu. Hors plein écran, rien ne change.

### v3302 — Barre d'outils du plein écran : graphique actif corrigé + pleine hauteur
- **Bug** : la barre d'outils envoyait l'outil au mauvais graphique, car le graphique actif ne changeait pas quand on cliquait dedans.
  - Graphique de la page : il n'était pas reconnu comme panneau. Il porte maintenant `data-pane="main"`, et un clic dessus le rend actif.
  - Graphique ajouté : un clic dans une iframe ne remonte pas à la page. L'iframe prévient maintenant le parent (`postMessage` `focus`) et devient le graphique actif, avec le cadre orange.
- **Pleine hauteur** : la barre d'outils est une colonne fixe à gauche du plein écran, du haut au bas de l'écran, à côté du titre « Graphique ». Repliée, elle devient une fine bande.

### v3303 — Safari / app Mac : graphique ajouté écrasé et barre d'outils sans effet
- **Diagnostic** (capture de l'app Mac) : le graphique ajouté mesurait environ 150 px de haut, soit les proportions du `viewBox` de départ (640×220) appliquées à la largeur du panneau. L'iframe tournait en fait sur une **ancienne version** du code : Safari ressert depuis son cache la page appelée avec `?ptEmbed=…`, une URL différente de la page principale. D'où aussi la barre d'outils inopérante sur ce graphique, puisque l'ancien code ne recevait pas ses commandes.
- **Correctifs :**
  - l'adresse de l'iframe contient la version du site (`&v=<pt-build>`), donc chaque mise en ligne recharge aussi les graphiques ajoutés ;
  - en plein écran, le `<svg>` reçoit `width="100%"` / `height="100%"` et une hauteur en pixels égale à sa zone (mesurée par ResizeObserver, retirée en sortant du plein écran). Safari ne peut plus retomber sur la taille du `viewBox`.

### v3304 — Mise à jour forcée dans l'app Mac
- L'app Mac (Safari « Ajouter au Dock ») a son propre cache, séparé de Safari : elle pouvait garder une ancienne version alors que Safari affichait la nouvelle.
- Le bouton « Recharger » de l'avis « Nouvelle version disponible » recharge maintenant sur une adresse neuve (`?v=<version>`), qu'aucun cache ne peut servir. Le `?v=` est retiré de l'adresse au chargement, sauf pour les graphiques intégrés.

### v3310 — Réglages de la heatmap des liquidations : bouton ⚙ séparé
- Un bouton ⚙ apparaît à droite de « Liquidations » dès que la heatmap est affichée, comme pour le TPO. Il ouvre et ferme le panneau de réglages (sensibilité Basse / Normale / Haute, palettes de couleurs).
- Recliquer sur « Liquidations » quand la heatmap est déjà affichée ne fait plus rien : avant, ça ouvrait les réglages.
- Le panneau se ferme tout seul quand on quitte la heatmap (Graphique, TradingView ou TPO).

### v3330 — Unités de temps perso, valeurs masquables, déséquilibres réglables, double-clic = grand écran, carré « barre »
- **Unités de temps personnalisées** : un bouton « + » au bout de la barre des unités crée une unité (nombre + min / heures / jours / semaines, de 1 minute à 52 semaines), par exemple 3m, 2h, 3J, 2S.
  - Elle s'ajoute comme bouton, avec un « × » pour la retirer ; 8 unités au maximum, liste mémorisée (`paperTapeCustomTfs`).
  - Les 8 unités standard sont toujours demandées telles quelles aux API. Les autres sont reconstruites à partir de l'unité standard la plus grande qui les divise : 3m ← 1m, 45m ← 15m, 3J ← 1J, 2S ← 1S (semaines alignées sur le lundi).
  - Une bougie incomplète en début d'historique est écartée.
  - `HL_INTERVAL_MS[x]` est remplacé par `tfMsOf(x)` partout, Replay compris.
- **Valeurs en haut à gauche masquables** (O H L C, variation, indicateurs, delta / volume du footprint) : Indicateurs › Réglages › « Valeurs en haut à gauche » (`chartInd.legend`).
- **Footprint, déséquilibres réglables** :
  - ratio ×2 / ×3 / ×5 / ×10 (`fpImbR`, ×3 par défaut) ;
  - nombre de déséquilibres empilés pour tracer une zone : 2 à 5 (`fpStack`, 3 par défaut).
- **Double-clic sur le graphique = grand écran** :
  - widget du Terminal → plein écran ;
  - en plein écran avec plusieurs graphiques → ce graphique seul à l'écran, et un nouveau double-clic rétablit la disposition (y compris dans un graphique ajouté, via `postMessage` `dbl`) ;
  - un seul graphique → sortie du plein écran.
  - Le retour au direct se fait par le bouton « Direct », l'échelle automatique par un double-clic sur l'axe des prix.
- **Petit carré en haut à droite de chaque graphique** : masque la barre du graphique (marché, trading, unités de temps, outils, sources), puis la réaffiche. L'icône change selon l'état. Ça marche aussi hors plein écran, et l'état est gardé à la sortie du plein écran.

### v3331 — Barre du graphique : « ⤢ » la retire, « — » la remet (carré supprimé)
- **En-tête de chaque graphique en plein écran** :
  - « ⤢ » retire la barre (marché, trading, unités de temps, indicateurs) : le graphique prend tout son cadre ;
  - « — » la remet ;
  - le bouton correspondant à l'état actuel est en couleur d'accent ;
  - pour un graphique ajouté, la commande passe par `postMessage` (`cmd:"bar"`).
- Avant, ces boutons réduisaient le panneau dans la barre du bas ou l'agrandissaient. Agrandir un graphique à tout l'écran se fait maintenant par double-clic.
- **Un seul graphique en plein écran** : l'en-tête reste visible, pour avoir accès aux deux boutons.
- **Le carré en haut à droite du graphique (v3330) est retiré.** La barre ne se masque qu'en plein écran : le widget du Terminal l'affiche toujours.

### v3332 — Un seul bouton « ⤢ » pour la barre + réglages des liquidations en plein écran
- **Barre du graphique** : le « — » est retiré de l'en-tête. Le bouton « ⤢ » fait les deux : il retire la barre, puis la remet. Son icône change, et il passe en couleur d'accent quand la barre est retirée.
- **Correctif** : dans un graphique ajouté (iframe), le panneau ⚙ de la heatmap des liquidations (ainsi que les menus TPO et le choix de l'actif) s'ouvrait sous le graphique, donc invisible. `ptPopHost()` les place maintenant dans le widget du graphique, en mode intégré comme en plein écran.

### v3340 — Quantité du trade depuis le graphique : mémorisée et commune par marché
- La quantité saisie dans le champ « Qté » de l'en-tête du graphique est mémorisée par marché sur l'appareil (`paperTapeQtQty`, ex. `{"BTC":"0.25","ETH":"2"}`). Elle est retrouvée au rechargement.
- Elle est **la même pour tous les graphiques du même marché**, multi-graphiques compris. Changer la quantité de BTC sur un graphique met à jour, en direct, tous les autres graphiques BTC ouverts (événement `storage`), sauf le champ en cours de saisie. Chaque marché garde sa propre quantité.
- Vider le champ (ou Échap) revient à la taille du ticket d'ordre, comme avant.

### v3350 — Ordre limite sur le graphique : quantité modifiable avant et après création
- **Avant** (brouillon « LONG / SHORT LIMITE » avec Placer / ✕) :
  - l'étiquette affiche la quantité avec ✎ ;
  - un clic dessus ouvre un petit champ « Quantité » (Entrée ou ✓ pour valider, Échap pour annuler) ;
  - la quantité choisie (`chartLimitDraft.qty`) prime sur le champ Qté de l'en-tête et sur le ticket ;
  - le levier est ajusté si besoin, comme pour Qté.
- **Après** (ordre limite en attente) :
  - l'étiquette affiche « Limite long · 0.5 BTC ✎ · $41,929.83 » ;
  - un clic sur l'étiquette ouvre le même champ et modifie la taille via `modifyPendingOrder()` : la marge réservée est recalculée, et la modification est refusée si la marge disponible ne suffit pas ;
  - glisser la ligne déplace toujours l'ordre.

### v3360 — Option « Lignes de mes positions »
- Indicateurs › Réglages › « Sur le graphique » : nouvelle case **Lignes de mes positions** (`chartInd.posLines`, cochée par défaut).
- Décochée, le graphique n'affiche plus la position en cours : ni l'entrée, ni le TP / SL, ni la liquidation, ni leurs boutons (✕, + TP / + SL). Ces niveaux ne comptent plus non plus dans l'échelle automatique des prix.
- Les ordres limites en attente restent affichés. La position elle-même ne change pas : elle reste visible et gérable dans « Positions ouvertes ».
- Réglage propre à chaque graphique en multi-graphiques.

### v3370 — Option « Relier mes dessins » (multi-graphiques)
- Indicateurs › Réglages › « Sur le graphique » : nouvelle case **Relier mes dessins** (`chartInd.drawLink`, réglage propre à chaque graphique, décochée par défaut).
  - **Décochée** : le graphique garde ses propres dessins. Un graphique ajouté ne recopie plus les dessins du graphique principal à son ouverture : le script de `<head>` ne retombe plus sur la clé commune pour `paperTapeDrawings`.
  - **Cochée** : le graphique utilise les dessins communs (`paperTapeDrawingsLinked`), partagés en direct avec tous les autres graphiques reliés du même actif (événement `storage`). Un dessin fait sur l'un apparaît sur les autres.
- En reliant un graphique alors que les dessins communs sont vides, ses dessins y sont versés : rien n'est perdu. En le déliant, il retrouve ses dessins à lui.

### v3380 — Cryptos exécutées au prix des perps Binance (tout le site)
- **Changement** : BTC, ETH, SOL, XRP, ZEC, ASTER, SUI, DOGE, LINK et AVAX ont maintenant `binanceFutures` (perps USDⓈ-M), comme HYPE. C'est donc le prix des perps qui sert, pour tout le monde, au ticket d'ordre, aux achats et ventes depuis le graphique, au PnL, aux TP / SL / ordres limites et aux liquidations.
- **Secours** : spot Binance, puis Crypto.com / Hyperliquid.
- **Flux en direct** : WebSocket Binance futures (`@ticker` + `@bookTicker` pour le bid / ask).
- **Graphique** : la source « Auto » est désormais en perps, ce qui donne le même prix que l'exécution. La source « Binance spot » reste possible pour le graphique seulement ; le message des réglages précise que l'exécution reste au prix du site. Les symboles TradingView passent en `BINANCE:…USDT.P`.
- **Cloud Function** `paperTapeMark` (TP / SL / liquidations des comptes hors ligne) : mêmes sources (`binanceFutures` ajouté dans `ASSETS` de `functions/index.js`). **À déployer** : `firebase deploy --only functions:paperTapeMark`.
- **Effet sur l'existant** : les positions déjà ouvertes sont valorisées au prix perps (écart spot / perps de quelques dollars sur BTC). Rien d'autre ne change.
- Non concernés : EURUSD (paire spot), indices, matières premières et forex (Hyperliquid), Replay, page Investir.

### v3381 — Ligne du prix en direct toujours visible
- La ligne horizontale du dernier prix n'était tracée qu'en mode « direct » : après un zoom ou un déplacement dans l'historique, elle disparaissait. Elle reste maintenant affichée dès que le prix est dans la zone visible.

### v3390 — Plein écran : raccourcis clavier sur tous les graphiques, onglets renommables, plus de « cliquer pour utiliser »
- **Raccourcis clavier** : Ctrl / ⌘ + Z (annuler), Ctrl / ⌘ + Y ou ⇧ + Ctrl / ⌘ + Z (rétablir), Suppr / Retour arrière (supprimer le dessin sélectionné), Échap et Entrée marchent maintenant sur **chaque** graphique du plein écran.
  - Le graphique actif (cadre orange) reçoit le raccourci, même si le clavier est sur la page principale : transmission par `postMessage` (`cmd:"key"`).
  - Dans un graphique ajouté, le raccourci n'était plus filtré par la page affichée (`view !== "terminal"`).
- **Renommer un graphique** : clic droit sur son onglet (ex. « BTC · 30m »), puis saisie du nom ; Entrée pour valider, Échap pour annuler. Un nom vide remet le nom automatique. Le nom est enregistré avec la disposition (`paperTapeMultiChart`, champ `name`).
- **Couches « Clique / Touche pour utiliser le graphique » retirées** en plein écran et dans les graphiques ajoutés (TradingView compris). Hors plein écran, elles restent pour ne pas bloquer le défilement de la page.

### v3400 — Layouts enregistrés, privés ou publics
- **Bouton « Layouts »** en haut du plein écran, à côté de « + Graphique ».
  - Il enregistre la disposition complète : graphiques, onglets et leurs noms, et pour chaque graphique son actif, son unité de temps, ses indicateurs, ses couleurs de bougies, sa source, sa barre retirée, son zoom et ses dessins (y compris les dessins reliés).
  - Le levier n'est pas emporté.
  - Le layout est stocké sur le compte : Firestore `layouts/{id}` = {owner, ownerName, name, public, keys, mainSym, n, createdAt, updatedAt}, où `keys` contient une liste blanche de clés localStorage, avec leurs variantes `@panneau`.
- **Privé / Public** au moment d'enregistrer. Dans « Mes layouts », chaque layout a Charger, Rendre public / privé et ✕ (supprimer).
- **« Enregistrer » met à jour le layout en cours**, donc aussi sa version publique. « Nouveau » en crée un autre.
- **« Layouts publics »** liste ceux des autres élèves (auteur, nombre de graphiques). Charger demande confirmation, remplace la disposition actuelle (indicateurs et dessins compris), recharge la page et rouvre le plein écran sur l'actif du layout.
- **Règles Firestore** : nouveau bloc `match /layouts/{id}`.
  - Lecture : layouts publics, ou layouts de l'auteur, ou admin.
  - Création / modification : par l'auteur seulement (owner = uid, name ≤ 60 caractères, public booléen, keys en map).
  - Suppression : auteur ou admin.
  - **À déployer** : `firebase deploy --only firestore:rules`.

### v3410 — Journaux des élèves (Trades EDB+ › 📓 Journaux)
- **Nouvel onglet « 📓 Journaux »** dans Trades EDB+ : chaque élève tient son propre journal, sur le modèle du journal du bureau.
  - Une entrée contient l'actif, le sens, l'entrée, le stop, l'objectif, la sortie (optionnelle : avec une sortie, l'entrée est clôturée), un commentaire et jusqu'à 3 captures.
  - Chaque entrée affiche le résultat en % ou en R, l'auteur, la date, et les boutons Clôturer / Supprimer.
- **Privé / Public** pour tout le journal. Le choix s'applique à toutes les entrées : mise à jour groupée en batch, et les nouvelles entrées prennent le réglage en cours.
- **« Journaux publics »** affiche les entrées publiques de tous les élèves, avec un filtre par auteur.
- **Données** : Firestore `journalEntries/{id}` = {owner, postedBy, public, symbol, side, entryPrice, stopLoss, takeProfit, exitPrice, status, comment, imageUrls, createdAt, closedAt}. Les captures vont dans Storage `feed/{uid}/jn_{id}_{i}` : la règle `feed/{uid}/{postId}` existe déjà, aucun changement Storage.
- **Règles Firestore** : bloc `match /journalEntries/{id}`.
  - Lecture : entrées publiques, ou celles de l'auteur, ou admin.
  - Création / modification : par l'auteur (public booléen, side long / short, commentaire ≤ 800 caractères).
  - Suppression : auteur ou admin.
  - **À déployer** (avec les layouts de la v3400) : `firebase deploy --only firestore:rules`.

### v3411 — Layouts publics : les siens apparaissent aussi
- « Layouts publics » excluait les layouts de l'utilisateur lui-même : un layout public n'y apparaissait que pour les autres. Il y figure maintenant pour tout le monde, marqué « par toi » pour son auteur.

### v3412 — Footprint en perps : historique qui réessaie
- **Contexte** : depuis la v3380, le footprint des cryptos lit l'historique des transactions sur Binance **perps** (`/fapi/v1/aggTrades`). Chaque page y pèse 20 (contre 2 en spot), avec un plafond de 2 400 par minute pour toute l'adresse IP. Avec plusieurs graphiques ouverts, la limite pouvait être atteinte (erreurs 429 / 418), d'où « Historique des transactions indisponible : footprint en direct seulement ».
- **Correctifs** :
  - perps : 10 pages d'historique au maximum par graphique (au lieu de 24) ;
  - si rien n'a pu être chargé, nouvel essai automatique (jusqu'à 4 fois, après 20 à 50 s, puis de plus en plus espacé) au lieu de rester sans historique ;
  - message pendant l'attente : « Binance limite les requêtes, nouvel essai… ».

### v3420 — Layouts : « Nouveau layout vide », suppression sans plantage · Footprint perps protégé
- Layouts : « ＋ Nouveau layout vide » repart d'un écran propre (un graphique, indicateurs par défaut, sans dessins ; thème, source, unité de temps et levier gardés). L'ancien « Nouveau » devient « Enregistrer une copie ».
- Suppression / chargement : confirmation dans le bouton (re-cliquer) au lieu de la boîte `confirm()`, qui faisait quitter le plein écran et démontait le multi-graphique (plantage).
- Footprint / volume du jour en perps : budget commun de requêtes Binance Futures entre tous les graphiques et onglets (1 000 de poids / min sur 2 400) et pause automatique sur 429 / 418 (Retry-After), pour éviter le blocage temporaire de l'IP par Binance. Le message affiche maintenant le code d'erreur.

### v3421 — Liste des layouts instantanée
- Le contenu d'un layout (dessins, indicateurs…) est rangé à part dans `layoutData/{id}` ; `layouts/{id}` ne garde que la fiche (nom, auteur, public/privé). La liste ne télécharge plus tous les dessins de 40 layouts publics.
- Les deux requêtes (mes layouts / publics) partent en parallèle, et la liste précédente s'affiche tout de suite pendant la mise à jour.
- Anciens layouts : déplacés automatiquement vers `layoutData` à l'ouverture de la liste par leur auteur. Tant que les règles ne sont pas déployées, l'ancien format est utilisé (rien ne casse).
- Nouvelles règles `layoutData` dans `firestore.rules` → `firebase deploy --only firestore:rules`.

### v3430 — Footprint agrégé multi-exchanges (cryptos)
- Nouvelle case dans Indicateurs › Order flow › Footprint : « Agréger OKX, Coinbase, Bitget, Hyperliquid (direct) » (désactivée par défaut, réglage par graphique).
- En direct, le footprint ajoute aux transactions de la source du graphique (Binance perps par défaut) celles d'OKX (perp USDT, taille en contrats convertie ; spot si contrat inconnu), Coinbase (spot USD), Bitget (perp USDT) et Hyperliquid (perp, sauf s'il est déjà la source). Flux WebSocket publics : aucune limite de requêtes, aucun blocage d'IP.
- Les prix de chaque exchange sont recalés sur ceux de la source (écart USD/USDT et perp/spot lissé) pour tomber sur les mêmes niveaux.
- L'historique reste celui de la source seule ; l'agrégation commence à l'ouverture du graphique (historique agrégé = futur enregistreur serveur).

### v3440 — Agrégation multi-exchanges : historique du footprint, carnet (heatmap + DOM), profils de volume, choix des exchanges
- Choix des exchanges agrégés (OKX, Coinbase, Bitget, Hyperliquid), commun au footprint, au carnet et aux profils : rangée « Exchanges » dans les réglages de chacun (réglage par graphique).
- Footprint agrégé : historique chargé aussi. Transactions exactes récentes (~2 h max ; Bitget et Coinbase par pages de 1 000, OKX par pages de 100), puis bougies d'une minute de chaque exchange au-delà (et pour Hyperliquid, sans historique public de transactions), avec la part acheteuse de Binance à la même minute (delta estimé). Transactions en direct mises de côté pendant le chargement puis fusionnées sans doublon.
- Carnet agrégé : case « Agréger le carnet (heatmap + DOM) » dans Réglages de la heatmap, et bouton Σ dans la barre du DOM. Carnets publics OKX (400 niveaux), Bitget (complet), Coinbase (level2, Advanced Trade), Hyperliquid (20 niveaux), prix recalés sur la source, ordres croisés ignorés. La heatmap redémarre quand l'agrégation change.
- Profils de volume : case « Agréger le volume d'autres exchanges » dans Réglages des profils ; volume des bougies des exchanges choisis ajouté bougie par bougie (plus grande unité de temps qui divise celle du graphique, regroupée). Exchange qui refuse : ignoré.
- Non testé en conditions réelles depuis l'environnement de dev (exchanges inaccessibles) : vérifier sur BTC.

### v3441 — Choix des exchanges : sélection visible
- Les boutons OKX / Coinbase / Bitget / Hyperliquid restent surlignés (couleur du thème) quand ils sont choisis : ils n'étaient plus réinitialisés par le code des sélecteurs à choix unique.

### v3450 — Déséquilibres empilés : nouveau rendu
- Zone en dégradé qui s'estompe vers la droite, bord support (achats) / résistance (ventes) plus épais, bord opposé fin ; zones de 2 niveaux de plus que le seuil plus marquées.
- Barre d'origine pleine sur le côté de la bougie qui a créé la zone.
- Étiquette « ▲ n » / « ▼ n » (nombre de niveaux empilés) + « k↺ » (nombre de retests : le prix revient dans la zone sans la casser).
- Zone cassée : pâlie, bord pointillé, arrêtée par un trait vertical pointillé à la bougie qui la casse.

### v3460 — Binance perps / spot dans l'agrégation
- Deux nouveaux choix dans la rangée « Exchanges » : « Binance perps » et « Binance spot ». Celui qui est déjà la source du graphique est ignoré (pas de double comptage) ; l'autre est ajouté au footprint (direct + historique exact par aggTrades, puis bougies 1m avec le vrai volume acheteur de Binance), au carnet (20 meilleurs niveaux, @depth20@100ms) et aux profils de volume (bougies Binance à l'unité la plus proche).
- Requêtes Binance perps passées par le budget commun (pas de blocage d'IP).

### v3461 — Chart Check : bandeau du sommaire immédiat
- Le graphique d'illustration du sommaire est gardé sur l'appareil (220 bougies) et s'affiche tout de suite à la visite suivante ; le plus net de la nouvelle sélection le remplace la fois d'après.
- Première visite : les 30 graphiques sont traités dès qu'ils arrivent (avant : attente des 30), le bandeau s'affiche avec le premier.

### v3462 — Replay : séances illisibles écartées
- Séance mystère : chaque séance tirée est contrôlée avant d'être proposée. Rejetée si le pas de cotation est trop gros face au prix (> 0,025 % : bougies « en escalier ») ou si plus de 12 % des bougies sont plates / sans transaction. Nouvel essai à une autre date, puis sur un autre actif (l'actif est alors évité pour la session). Actif imposé par l'utilisateur : seulement d'autres dates. Si rien de lisible après 8 essais, la première séance trouvée est gardée.

### v3463 — Replay : pas de plein écran au double-clic
- Le double-clic sur le graphique n'ouvre plus le plein écran pendant une séance Replay.

### v3470 — Outil flèche + outils de dessin persistants
- Nouvel outil « flèche » en tête de la barre de dessin (et de la barre d'outils à gauche en plein écran) : aucun outil actif, on sélectionne / déplace les dessins. Il est surligné quand aucun outil n'est choisi.
- Les outils de dessin (pinceau, lignes, rectangle, fibo, texte, VWAP ancré…) restent actifs après chaque dessin : on peut en tracer plusieurs à la suite, jusqu'au clic sur la flèche (ou Échap, ou re-clic sur l'outil).
- Vaut pour tous les graphiques : graphique de la page, graphiques ajoutés en plein écran (barre commune), Replay.

### v3471 — Seul le pinceau reste actif
- Après un tracé, seul le pinceau reste actif (jusqu'à la flèche / Échap) ; les autres outils redeviennent la flèche après un dessin, comme avant, et le dessin créé reste sélectionné. L'outil flèche est conservé.

### v3480 — Admins : journaux privés des membres
- Onglet Journaux (Trades EDB+) : section « 🔒 Journaux privés des membres » visible seulement des admins (state.isAdmin), avec filtre par auteur (et nombre d'entrées) ; bouton Supprimer pour l'admin, aussi sur les journaux publics.
- Requête `journalEntries where public == false` (300 max), autorisée par la règle existante (lecture : public, auteur ou admin) — règles à déployer si ce n'est pas fait : `firebase deploy --only firestore:rules`.
- Transparence : le texte du mode privé indique désormais « il n'apparaît pas aux autres membres (seuls les admins de l'association peuvent le consulter) ».

### v3481 — Mobile : défilement qui se bloquait / tremblait
- Cause : les poignées de redimensionnement des widgets (invisibles, 14 px à cheval sur les bords et l'espace entre deux widgets, `touch-action:none`) attrapaient le doigt au début d'un défilement — surtout au bord de « Historique récent ». Le défilement natif était bloqué, le widget se redimensionnait et l'auto-défilement (window.scrollBy) faisait revenir / trembler la page.
- Correctif : sur écran tactile, poignées masquées et redimensionnement ignoré pour un doigt. Souris / trackpad : inchangé.

### v3482 — Mobile : déplacement des widgets par la poignée ⠿ seulement
- Sur écran tactile, un widget ne se déplace plus en glissant son en-tête : seule la poignée ⠿ (zone de toucher agrandie) le déplace. L'en-tête laisse défiler la page normalement (avant : `touch-action:none` sur tout l'en-tête bloquait aussi le défilement quand le doigt partait du titre). Souris : inchangé (en-tête entier).

### v3483 — Mobile : bouton 📌 retiré
- Le bouton 📌 (détacher un widget en position libre) est masqué sur écran tactile.

### v3484 — Footprint approximé : volume réparti sur toute la bougie
- Partie « approx. » du footprint (avant l'heure « Exact depuis ») : chaque bougie d'une minute répartissait son volume sur 60 niveaux au plus, à partir du plus bas. Sur une minute agitée (> ~120 $ sur BTC), le haut de la bougie restait vide et tout le volume s'entassait en bas : profils décalés / tronqués. Désormais réparti sur toute la hauteur (jusqu'à 240 niveaux, puis niveaux régulièrement espacés). Vaut aussi pour l'historique agrégé des autres exchanges.

### v3490 — Profils de volume : bougies plus fines
- Sans transactions du footprint, un profil répartissait le volume de chaque bougie à parts égales entre son plus haut et son plus bas : des « carrés » là où peu de bougies se superposent (mouvements rapides). Désormais, comme TradingView, on charge des bougies Binance plus fines (≈ 1/15 de l'unité du graphique, 1 min au moins ; plus grosses si la période en demanderait plus de 6 000) et chacune répartit son volume sur sa propre hauteur, avec sa couleur. Repli sur l'ancienne méthode si Binance ne répond pas ou pour les marchés hors Binance. Requêtes perps passées par le budget commun ; seule la fin manquante est rechargée ensuite.

### v3491 — Footprint perps approximé : forme à la seconde
- Partie « approx. » du footprint en perps (avant « Exact depuis ») : Binance n'a pas de bougies d'une seconde en futures, chaque minute était donc un bloc uniforme (profils en « carrés »). Désormais, sur les ~2 dernières heures, la forme vient des bougies d'une seconde du spot (même actif, prix recalés sur les perps), et les volumes acheteurs / vendeurs sont recalés minute par minute sur ceux des perps (totaux perps exacts par minute). Au-delà de 2 h, ou si le spot ne répond pas : méthode d'une minute comme avant.

### v3500 — Footprint EXACT : enregistreur serveur pour toutes les cryptos
- Nouvelles fonctions (fichier `functions/fpRecorder.js`, chargé par `index.js`), région **europe-west1** (l'API Binance refuse les IP des États-Unis) :
  - `fpRecorder` (chaque minute) : toutes les transactions des perps Binance (aggTrades, reprise par identifiant : aucun trou même après une panne) des 11 cryptos, rangées par minute et par niveau de prix dans Firestore `fpHist/{SYM}_{AAAAMMJJHH}` (UTC). Au premier passage, repart de 00:00 UTC. ~80 requêtes / minute au plus (IP de Google, pas celle des membres).
  - `fpBackfill` (toutes les 10 min) : les 7 derniers jours complets depuis les archives quotidiennes de Binance (data.binance.vision), puis chaque nouveau jour (corrige aussi les trous éventuels). Ménage : documents de plus de 14 jours supprimés.
- Site : `fpLoadServer()` charge ces heures (48 h max) avant toute approximation ; « Exact depuis » remonte d'autant. Au-delà, l'approximation reste comme avant.
- Règles Firestore : `fpHist` en lecture pour les comptes connectés, écriture serveur uniquement.
- **À déployer** : `firebase deploy --only functions:fpRecorder,functions:fpBackfill,firestore:rules`.
- Coût : environ 16 000 écritures et autant de lectures Firestore par jour en plus (11 actifs × 1 440 minutes) et des exécutions courtes ; à surveiller sur la facture Firebase.

### v3510 — Chart Check : beaucoup plus de graphiques
- Chart Check a sa propre sélection (le Défi du jour garde la sienne, identique pour tous) : 26 marchés au lieu de 10 (ajout de LTC, BCH, TRX, DOT, ATOM, UNI, AAVE, NEAR, FIL, ETC, INJ, ARB, SUI, APT, OP, TON, chacun après sa date de cotation), 6 unités de temps au lieu de 3 (5 min, 15 min, 30 min, 1 h, 4 h, 1 jour), depuis 2020 au lieu de 2021, 3 graphiques max par marché et par lot.
- 40 graphiques candidats par lot au lieu de 30 (plus de questions « nettes » trouvées par chapitre).

### v3520 — Chart Check : 12 nouveaux types de questions, petites cryptos retirées
- Nouveau chapitre « Bougies & cassures » : avalement haussier / baissier, mèche de rejet basse / haute, bougie d'impulsion, doji, cassure de range par le haut / par le bas, repli dans une hausse, rebond dans une baisse (avec EMA). Chapitre Volume : prix au-dessus de la bande de Bollinger haute / sous la bande basse. 41 types de questions au lieu de 29, avec explication et annotation sur le graphique.
- Les 16 cryptos ajoutées en v3510 (LTC, BCH, TRX, DOT…) sont retirées : Chart Check reprend les mêmes marchés que le Défi du jour (grosses cryptos et or). Les 6 unités de temps et la période depuis 2020 restent ; 4 graphiques max par marché et par lot.

### v3530 — Chart Check : FVG, IFVG, mèches de liquidation
- Chapitre « Liquidité & figures », 8 nouveaux types de questions : FVG haussier / baissier jamais revisité, rejet sur FVG haussier / baissier (le prix revient dans le trou sans clôturer de l'autre côté, puis repart), IFVG haussier / baissier (FVG cassé puis retesté de l'autre côté et défendu), mèche de liquidation basse / haute (mèche > 2,5 bougies moyennes, volume > 2× la normale, sur un nouveau plus bas / haut, aussitôt effacée). Zone du FVG encadrée sur le graphique avec le point de retest. 49 types de questions au total.

### v3531 — Plein écran : nom de l'onglet du graphique principal à jour
- En plein écran, changer l'unité de temps ou l'actif du graphique principal ne mettait pas à jour le nom de son onglet (il restait par ex. « SPY · 1m » alors que le graphique était en 1h). Corrigé.

### v3540 — Admin : historique des trades de chaque joueur
- Panneau « Gérer » d'un trader › Compte › « Historique des trades » : fenêtre avec trois onglets (Trading, Prop firm, Investissement), tous les trades conservés (clôture, actif, sens, levier, taille, entrée, sortie, P&L, raison ; date d'ouverture et frais au survol), résumé (P&L total, % de gagnants, frais) et export CSV. Lu dans le document trader déjà chargé : aucune lecture Firestore en plus.
- Limite : chaque compte ne garde que ses 200 derniers trades clôturés (TRADE_HISTORY_RETAIN) ; les plus anciens ne sont pas stockés.

### v3541 — iPhone : la page remontait toute seule en bas du Terminal
- Le « verrou de bas de page » (empêche la page de raccourcir quand on est tout en bas, utile sur ordinateur) se déclenchait pendant le rebond élastique d'iOS avec une hauteur trop grande (vide sous « Historique récent »), puis sa libération faisait remonter la page. Désactivé sur écran tactile.
- Tactile : toucher un widget ne l'« active » plus (contour orange, réservé à la molette sur ordinateur).

### v3550 — Chart Check : questions zoomées, avalements retirés
- Questions « avalement haussier / baissier » retirées (47 types de questions).
- Questions de détail affichées en zoom sur les dernières bougies au lieu de 120 : FVG et rejets de FVG (40 bougies), IFVG et mèches de liquidation (45), mèches de rejet et bougie d'impulsion (40), doji (30). Les FVG ne sont plus cherchés que dans les 35 dernières bougies, donc toujours dans la partie visible.

### v3560 — Liquidation : toute la marge est perdue
- Avant : une liquidation ne retirait que la perte jusqu'au prix de liquidation (marge initiale − marge de maintenance) + 0,1 % du notionnel. À ×200 (marge initiale 0,5 %, maintenance 0,4 % du notionnel), ~60 % de la marge revenait sur le compte (ex. 97 000 $ de marge → ~37 000 $ perdus).
- Maintenant, comme sur un exchange : position isolée liquidée = toute sa marge perdue (le reste de la maintenance part en frais de liquidation). Cross : perte au prix du marché + la marge de maintenance de chaque position.
- Serveur (`paperTapeMark`, `closePositionFull`) aligné : il retirait au contraire marge + 0,5 % du notionnel (plus que la marge). **À déployer** : `firebase deploy --only functions:paperTapeMark`.

### v3561 — Marge cross par défaut
- Le ticket d'ordre (et les ordres passés depuis le graphique) s'ouvre désormais en **Cross** au lieu d'Isolated. Le bouton Isolated reste disponible ; le choix vaut pour la session (non mémorisé, comme avant).

## v3570 · EDB+ pour les modes du Défi, Chart Check limité, mode débutant

- **Défi du jour** : seul le mode Classique reste gratuit. Bias, Order flow, Annonces, Analyse et Défi de la semaine sont réservés aux membres EDB+ (badge 🔒 EDB+ sur les cartes, aperçu EDB+ au clic).
- **Chart Check** : sans EDB+, 3 parties par jour (compteur local sur l'appareil, remis à zéro chaque jour UTC). Le nombre de parties restantes s'affiche sous « Lancer une partie ». Illimité avec EDB+ ou l'essai 24 h.
- **Mode débutant (terminal)** : bouton 🎓 Débutant dans la barre du haut. Masque Sessions, Calendrier éco, Carnet (DOM), Calculateur de position, Performance, les outils de dessin, les indicateurs, les sources TradingView / TPO / Liquidations, le mode de marge et la gestion des widgets, puis affiche un guide en 3 étapes. Préférence gardée sur l'appareil (`paperTapeBeginner`).
- Rien à déployer côté Firebase.

## v3580 · Admin : thèmes offerts, envoyer un trade, pastilles de thème corrigées

- **Débloquer les thèmes** (Admin → Gérer → Accès) : bouton « Débloquer / Reverrouiller les thèmes » par joueur, sans lui donner EDB+ (champ `themesUnlocked` du trader).
- **Envoyer un trade** (Admin → Gérer → Compte) : ouvre une position sur le compte de trading normal du joueur (actif, sens, cross / isolated, taille, levier, prix d'entrée marché ou manuel, TP / SL, frais optionnels). Vérifie sa marge libre. Le joueur reçoit un message et voit la position dans « Positions ouvertes » ; le serveur la suit comme les autres (TP / SL, liquidation). Si le joueur est sur son compte prop, le trade va quand même sur le compte normal.
- **Pastilles de thème** : la pastille « Ink » (thème clair, papier) était noire et celle de « Noir » mi-noire mi-blanche. Désormais : Blanc (papier) = pastille claire, Noir = pastille noire.
- **Règles Firestore** : un joueur ne peut pas modifier lui-même `themesUnlocked`. À déployer : `firebase deploy --only firestore:rules`.

## v3590 · Mode débutant refait : terminal « trading pour les nuls »

- Le bouton 🎓 Débutant remplace tout le terminal par une version simplifiée (plus de guide en 3 étapes) :
  - **Marchés** : liste simple (nom, prix, variation du jour) avec recherche.
  - **Graphique** : le même graphique, sans outils de dessin, indicateurs, sources, achat rapide ni zoom ; 4 unités de temps (5m, 15m, 1h, 1J). Pas de ligne de liquidation ni de pastilles « + TP / + SL ».
  - **Ticket** : « Combien tu investis ? » (montant en $, raccourcis 100 / 500 / 1 000 / 5 000 $), deux gros boutons « 📈 Ça va monter » / « 📉 Ça va baisser ». Toujours au marché, levier ×1, cross. Option « Couper automatiquement si je perds 10 % » (stop loss à -10 %), cochée par défaut.
  - **Mes trades en cours** : montant investi, gain / perte en $ et en %, bouton Fermer ; puis les 5 derniers résultats.
- Le widget graphique est prêté au terminal facile et remis à sa place (layout, widget libre) en quittant le mode. Le layout enregistré n'est jamais modifié pendant le mode débutant.

## v3591 · Retrait de « Envoyer un trade »

- La fonction admin « Envoyer un trade » (v3580) est retirée. Le déblocage des thèmes par joueur reste en place.

## v3600 · Journaux refaits

- **Trois onglets** : Mon journal, Journaux publics, Privés (admin). Avant, tout était empilé sur une seule page.
- **« À journaliser »** : tes trades Paper Tape clôturés depuis 30 jours (compte actif) qui ne sont pas encore dans le journal. « Journaliser » pré-remplit l'actif, le sens, le levier, les prix d'entrée et de sortie et le résultat en $ ; « Ignorer » les masque (mémorisé sur l'appareil).
- **Nouvelle fiche** (fenêtre) : setup (Cassure, Pullback, Range, Retournement, Suivi de tendance, News / macro, Order flow, Autre), émotions, « As-tu suivi ton plan ? », note sur 5, « Pourquoi ce trade ? », « Ce que je retiens », captures (3 max, ajout possible en modification).
- **Modifier** une entrée (avant : impossible). **Clôturer** ouvre la fiche sur le prix de sortie (avant : une fenêtre `prompt`).
- **Statistiques** : entrées, taux de réussite, résultat cumulé en $, R moyen (si un stop est indiqué), % de plan respecté. Dès 3 trades clôturés : tableaux par setup et par émotion (trades, réussite, résultat).
- **Filtres** : toutes / en cours / gagnants / perdants, et par setup. Dans les journaux publics et privés, choisir un auteur affiche ses statistiques.
- **Cartes** : résultat en $ (ou en %) et en R, niveaux, tags, plan, note, leçon mise en avant, badge « Paper Tape » pour une entrée liée à un vrai trade.
- Firestore `journalEntries` : nouveaux champs `tradeId`, `pnl`, `leverage`, `openedAt`, `setup`, `emotions`, `plan`, `rating`, `lesson`. Les règles actuelles les acceptent : rien à déployer.

## v3610 · Admin : ajouter / supprimer un trade dans l'historique d'un joueur

- Admin → Gérer → Historique des trades, onglets **Trading** et **Prop firm** :
  - **+ Ajouter un trade** : actif, sens, taille ($ de notionnel), levier, prix d'entrée et de sortie, dates d'ouverture et de clôture, frais optionnels (0,04 % à l'entrée et à la sortie). Le P&L net est calculé et affiché avant validation. Le trade est rangé à sa date dans l'historique (marqué `byAdmin`).
  - **✕ sur chaque ligne** : supprime le trade, après confirmation.
  - Case **« Répercuter sur le solde du compte »** (cochée par défaut) : le P&L est ajouté (ajout) ou retiré (suppression) du cash ; l'équité (`equity` / `propEquity`) suit si le compte n'a pas de position ouverte, ainsi que les statistiques (trades clôturés, gagnants / perdants, gains / pertes bruts). Décochée : seul l'historique change.
- L'onglet Investissement reste en lecture seule.
- Le joueur connecté voit la modification tout de suite (même mécanisme que « Ajuster le solde »). Rien à déployer côté Firebase.

## v3611 · Ajout de trade admin : marge × levier

- Le champ « Taille ($ de notionnel) » devient **« Marge engagée ($) »** : la taille de la position = marge × levier, et le P&L est calculé sur cette taille (avant, le levier ne changeait rien au P&L, ce qui prêtait à confusion). La taille calculée s'affiche à côté du P&L.

## v3620 · Retrait de l'ajout / suppression de trades (admin)

- Les boutons « + Ajouter un trade » et « ✕ » de l'historique des trades admin (v3610 / v3611) sont retirés. L'historique redevient en lecture seule (avec l'export CSV).

## v3630 · Admin : corriger les statistiques de performance

- Admin → Gérer → Compte → **Statistiques…** : modifier les valeurs du widget Performance d'un joueur (trades clôturés, gagnants, perdants, gain total, perte totale, meilleur et pire trade, séries), sur le compte normal ou le compte prop firm.
- **Recalculer depuis l'historique** : reconstruit toutes les valeurs à partir de l'historique conservé (200 derniers trades), à vérifier puis enregistrer.
- Perte totale et pire trade se saisissent en positif ; ils sont stockés en négatif comme le reste du site.
- Cause du bug : l'ajout / suppression de trade admin (v3610, retiré en v3620) mettait à jour la perte totale avec le mauvais signe. Pour réparer : ouvrir Statistiques…, cliquer sur Recalculer depuis l'historique, puis Enregistrer.

## v3640 · Admin : ajout / suppression de trades (retour, corrigé) et libellés en français

- Admin → Historique des trades (Trading et Prop firm) : **+ Ajouter un trade** (marge × levier, prix, dates, type de clôture, frais optionnels), **✕** sur chaque ligne, et **Supprimer tout l'historique**.
- Case « Répercuter sur le solde et les statistiques » : cash, équité (sans position ouverte) et statistiques suivent. La perte totale et le pire trade restent en négatif (bug de signe de la v3610 corrigé). Supprimer tout l'historique avec la case cochée retire la somme des P&L du solde et remet les statistiques à zéro.
- Raisons de clôture en français dans l'historique admin : Clôture manuelle, Take profit, Stop loss, Liquidation, « (admin) » pour un trade ajouté à la main.

## v3650 · Admin : « Reconstruire mon historique »

- Admin → Historique des trades → onglet Trading de **ton propre compte** uniquement : bouton **Reconstruire mon historique…**
- Réglages : période (du / au), nombre de trades (200 max, limite de l'historique conservé), win rate, solde final visé, actifs (cryptos avec données Binance).
- **Générer un aperçu** : charge les vraies bougies 1 h Binance de la période, tire l'ordre des gains et pertes (meilleur de 300 essais : courbe haussière irrégulière, plusieurs creux de tailles différentes, fin proche du plus haut), place chaque trade sur une vraie fenêtre de prix (entrée et sortie dans les bougies réelles, sens cohérent avec le mouvement, taille calculée pour le P&L voulu, levier choisi pour ne jamais toucher la liquidation pendant le trade). Affiche la courbe, la réussite, le creux max, le meilleur / pire trade et le levier moyen. Un nouveau clic refait un tirage.
- **Remplacer mon historique** : remplace tout l'historique Trading, met le solde (et l'équité sans position ouverte) au solde visé, recalcule les statistiques et le point de départ de la semaine (`weekStartEquity`). Les positions ouvertes ne sont pas touchées. Les trades portent `generated:true` (affiché « (généré) » dans l'historique admin uniquement).

## v3660 · Classement : masquer les admins + remboursement EDB+ des 3 premiers

- **Masquer les admins du classement** : case visible uniquement par les admins en haut du Classement. Réglage global (pour tous les visiteurs), stocké dans Firestore `config/leaderboard` `{hideAdmins}`. S'applique aux 4 classements (compte normal, semaine, prop firm, investissement).
- **Bandeau** en haut du Classement : « Les 3 premiers du classement général (compte normal) membres EDB+ se font rembourser leur adhésion de 25 € » en fin d'année.
- **Règles Firestore** : nouvelle collection `config` (lecture : connectés, écriture : admins). À déployer : `firebase deploy --only firestore:rules`.

## v3670 · Retrait de « Reconstruire mon historique »

- L'outil admin « Reconstruire mon historique » (v3650) est retiré. Les trades déjà générés restent dans l'historique (marqués « (généré) » dans l'admin) ; ils peuvent être supprimés avec ✕ ou « Supprimer tout l'historique ».

## v3671 · Classement : bandeau récompense refait

- Bandeau de fin d'année redessiné (icône trophée, titre « Adhésion EDB+ remboursée aux 3 premiers », montant 25 € à droite) avec la précision « hors admins ».
- « Masquer les admins du classement » devient un interrupteur, sans la parenthèse.

## v3680 · « Masquer les admins » au choix de chaque joueur

- L'interrupteur « Masquer les admins du classement » est maintenant visible par tout le monde et ne concerne que la personne qui l'active (mémorisé sur son appareil, activé par défaut : les admins sont masqués tant que le joueur ne décoche pas). Plus de réglage global : la collection Firestore `config` n'est plus utilisée (la règle peut rester, elle ne gêne pas).

## v3690 · Retour de « Reconstruire mon historique »

- L'outil admin « Reconstruire mon historique » (v3650) est remis à l'identique : Admin → Historique des trades → onglet Trading, sur ton propre compte uniquement.

## v3691 · Serveur : l'historique n'est plus coupé à 15 trades

- Bug trouvé dans `functions/index.js` (`paperTapeMark`, qui clôture les positions côté serveur : TP / SL / liquidation quand le joueur n'est pas connecté) : à chaque clôture serveur, l'historique du joueur était coupé à **15 trades** (`slice(0, 15)`), au lieu des 200 conservés par le site. Corrigé à 200.
- Les trades déjà perdus par ce bug ne peuvent pas être récupérés.
- À déployer : `firebase deploy --only functions:paperTapeMark`.

## v3700 · Retrait de « Reconstruire mon historique »

- L'outil admin « Reconstruire mon historique » est retiré à nouveau. Les trades déjà générés restent dans l'historique (« (généré) » dans l'admin) et peuvent être supprimés avec ✕ ou « Supprimer tout l'historique ».

## v3710 · Archive des trades (au-delà de 200), « Reconstruire mon historique » amélioré, export CSV détaillé

- **Archive** : les trades au-delà des 200 derniers du compte Trading ne sont plus perdus. Ils vont dans `traders/{uid}/tradeArchive/{AAAA-MM}` (`{trades:[...]}`), côté site (clôture d'un trade) et côté serveur (`paperTapeMark`). La fiche du joueur garde les 200 derniers : classements et chargement du site inchangés.
- **Historique admin** : bouton « Afficher les trades archivés » ; « Supprimer tout l'historique » vide aussi l'archive (et, avec la case cochée, retire aussi leurs P&L du solde) ; « Statistiques… → Recalculer » compte l'archive.
- **Stop loss / take profit** enregistrés dans chaque trade clôturé (site et serveur), pour pouvoir calculer le risque et les R.
- **Reconstruire mon historique** (ton compte uniquement) : jusqu'à 1 000 trades, période par défaut 6 mois ; chaque trade a un stop loss et un take profit cohérents avec les vrais prix (jamais touchés avant la sortie, sauf clôture au niveau exact), taille de perte adaptée au nombre de trades (creux réalistes), R des gains cohérent avec le win rate. Les 200 plus récents vont dans la fiche, le reste dans l'archive ; l'ancienne archive est remplacée.
- **Export CSV** (Trading et Prop firm) : ouverture, clôture, actif, sens, levier, quantité, notionnel, prix d'entrée et de sortie, stop loss, take profit, risque en $ et en % du capital, R:R prévu, R réalisé, frais, P&L net, capital avant et après, durée en minutes, raison (en français) et source (plateforme / admin / généré). Archive incluse pour le compte Trading. Séparateur « ; », décimales avec un point.
- **À déployer** : `firebase deploy --only firestore:rules,functions:paperTapeMark` (nouvelle règle `tradeArchive` + serveur).

## v3720 · Break-even

- **Reconstruire mon historique** : nouveau réglage « Break-even (%) » (5 % par défaut). Ces trades sortent au prix d'entrée + frais, sur une vraie bougie qui a traversé ce niveau, avec un P&L net de 0 (stop et objectif jamais touchés). Win rate = gagnants / total des trades ; win rate + break-even ≤ 100 %. L'aperçu affiche le nombre de break-even.
- **Statistiques** (site, recalcul admin et serveur) : un trade à P&L exactement 0 n'est plus compté comme gagnant ; il compte dans les trades clôturés, ni gagnant ni perdant.
- À déployer avec le reste : `firebase deploy --only firestore:rules,functions:paperTapeMark`.

## v3721 · Reconstruire mon historique : capital de départ

- Nouveau champ **Capital de départ ($)** (100 000 $ par défaut). La courbe part de ce capital et finit au solde visé (ex. 4 000 $ → 6 000 $ donne un historique gagnant de +2 000 $). Avant, le départ était toujours 100 000 $, donc un objectif de 6 000 $ produisait un historique en perte. Le capital de départ sert aussi au calcul du point de départ de la semaine et se retrouve dans la colonne capital_avant de l'export CSV.

## v3730 · Admin : importer un historique depuis un CSV

- Admin → Historique des trades → onglet Trading de **ton propre compte** : bouton **Importer un CSV…**. Le fichier doit avoir le format de l'export CSV de Paper Tape (séparateur « ; », colonnes `cloture`, `actif`, `sens`, `prix_entree`, `prix_sortie`, `pnl_net` au minimum).
- Remplace tout l'historique Trading (archive comprise) : les 200 plus récents dans la fiche, le reste dans l'archive. Solde = dernier `capital_apres` du fichier (sinon capital de départ + somme des P&L), statistiques recalculées, point de départ de la semaine recalculé. Les raisons en français et la colonne `source` (généré / admin / plateforme) sont conservées.
- Confirmation avant remplacement (nombre de trades, capital de départ, solde final, lignes illisibles ignorées).

## v3740 · Backtest de stratégies (EDB+)

- Nouvel onglet **Backtest** (menu, après Replay), réservé aux membres EDB+ (essai 24 h proposé aux autres).
- **Données** : bougies Binance (cryptos du site), 5 min à 1 jour, période libre (jusqu'à 400 000 bougies, ex. 3 ans en 5 min). Chargées depuis le navigateur, gardées en mémoire pendant la session.
- **Deux façons d'écrire la stratégie** :
  - **Constructeur** : conditions d'entrée long / short (toutes vraies) entre prix, EMA, SMA, RSI, ATR, plus haut / plus bas des N bougies, Bollinger, MACD, volume ou une valeur : « croise au-dessus / en dessous », « au-dessus / en dessous ». Stop (% , × ATR, dernier plus bas / haut), objectif (× R, %, × ATR), retournement sur signal inverse, sortie après N bougies. 4 modèles prêts (croisement EMA 9/21, RSI 30/70, cassure 20, rebond Bollinger).
  - **Script JavaScript** : fonction `onBar(c)` (séries, indicateurs, `c.crossUp`, `c.long({stop, target})`, `c.short`, `c.exit`, `c.position`, `c.log`). Exécuté dans un Web Worker isolé (aucun accès au compte), arrêt automatique après 60 s.
- **Moteur** : une position à la fois ; signal à la clôture, exécution à l'ouverture suivante ; stop / objectif testés dans chaque bougie (stop compté en premier si les deux sont touchés) ; frais par côté et glissement réglables ; taille au risque (% du capital au stop) ou en % du capital, plafonnée par le levier max.
- **Résultats** : capital final, rendement, buy & hold, courbe du capital + drawdown, tableaux Performance / Risque & statistiques (mêmes lignes qu'un journal de trading : win rate, payoff, profit factor, espérance en $ et en R, séries, frais, durée moyenne, jours tradés…), liste des trades, **export CSV** au format de l'export admin (source « backtest »).
- Stratégies enregistrables sur l'appareil (nom, mode, règles ou script, marché, unité de temps).
- Rien à déployer côté Firebase.

## v3750 · Retrait : reconstruire l'historique, ajouter / supprimer un trade

- Retirés de l'historique des trades admin : « Reconstruire mon historique », « + Ajouter un trade », « ✕ » par ligne et « Supprimer tout l'historique » (avec sa case « Répercuter »). L'historique admin redevient en lecture seule.
- Restent : « Afficher les trades archivés », « Importer un CSV… » (ton compte), l'export CSV détaillé et « Statistiques… ».

## v3760 · Backtest : nouveau design (EDB+ et non-membres)

- **Non-membres** : page de présentation (titre, 3 points forts, boutons essai 24 h / EDB+, aperçu d'un résultat marqué « Exemple illustratif » avec 4 indicateurs et une courbe), puis 3 étapes (marché, règles, résultats).
- **Membres EDB+** : panneau de réglages en 3 étapes numérotées (Marché et période, Capital et risque, Stratégie), panneau collant sur ordinateur avec le bouton « Lancer le backtest » toujours visible en bas ; écran d'attente illustré avec les 3 règles du moteur ; résultats avec un en-tête (P&L, rendement, écart vs buy & hold), 6 indicateurs clés, la courbe dans un cadre, tableaux arrondis.

## v3770 · Défi du jour : la théorie gagne · outils de dessin plus simples

- **La théorie gagne à chaque fois** (dès le 17/11/2026 pour le défi du jour, immédiatement en illimité) :
  - Classique / Bias : seuls les graphiques dont le setup affiché à la révélation est confirmé par la suite sont retenus (onglet Bias : la lecture du thème du jour ne le contredit pas non plus). Jusqu'à 120 candidats testés.
  - Order flow / Analyse : graphiques choisis pour que la lecture du thème du jour (et le flux en Order flow) soit confirmée, jamais contredite.
  - Fondamental : annonces choisies pour que la lecture macro (hawkish / dovish) corresponde à la réaction du BTC.
  - Défi de la semaine : inchangé (cas historiques fixes).
  - Aujourd'hui (16/11) reste identique pour ne pas changer les graphiques de ceux qui ont déjà joué.
- **Outils de dessin du défi** : nouveau bouton Curseur (sélectionner, déplacer) et bouton ✕ Supprimer (actif quand un tracé est sélectionné). Un tracé posé est sélectionné automatiquement et on revient au curseur : Suppr / Retour arrière l'efface tout de suite. Le pinceau reste actif.
- Rien à déployer côté Firebase.

## v3771 · « La théorie gagne » dès aujourd'hui

- Le défi du jour applique la règle dès le 16/11/2026 (au lieu du 17/11). Ceux qui avaient déjà joué aujourd'hui gardent leur score ; s'ils rouvrent le défi, les graphiques affichés peuvent être différents de ceux qu'ils ont joués.

## v3780 · Chart Check en direct (mode « Kahoot »)

- Nouveau bloc **En direct** dans le sommaire de Chart Check : champ « code » + bouton Rejoindre ; pour les admins, « Animer une partie en direct ».
- **Hôte (admins)** : salle d'attente à projeter avec le code à 6 chiffres, un QR code (généré dans la page, sans service externe) et la liste des joueurs qui arrivent ; choix du chapitre et du temps par question (15 / 20 / 30 / 45 s). Puis 10 questions : 4 graphiques en grand, minuteur, compteur de réponses, révélation automatique quand tout le monde a répondu ou à la fin du temps (ou bouton « Révéler maintenant »). À la révélation : bon graphique annoté, nombre de réponses par graphique, explication, top 5. Podium final.
- **Joueurs** (compte connecté obligatoire) : rejoignent par le code ou en scannant le QR code (lien `?live=CODE`), voient les 4 graphiques sur leur téléphone et répondent A B C D (une seule réponse par question). Points façon Kahoot : 1 000 max, jusqu'à 500 si on répond au dernier moment, 0 si faux. Après chaque question : bon / raté, points gagnés, total et rang.
- Les parties en direct ne comptent pas dans la limite de 3 parties par jour sans EDB+.
- Si l'hôte recharge la page pendant une question, les graphiques de la question en cours sont perdus : révéler puis passer à la suivante.
- **Firestore** : nouvelle collection `live/{code}` (écrite par les admins) et `live/{code}/players/{uid}` (le joueur crée sa fiche et répond une fois par question, uniquement pendant la question ; les scores sont écrits par l'admin). Règles ajoutées dans `firestore.rules`.
- **À déployer** : `firebase deploy --only firestore:rules`

## v3781 · Chart Check : plus de mini-FVG

- Questions FVG / IFVG (ouvert, rebond, inversion) : le bon graphique doit montrer un FVG bien visible. L'écart doit faire au moins 0,5 ATR **et** 4 % de la hauteur des 45 dernières bougies affichées, et la bougie centrale doit être une vraie bougie d'impulsion (corps ≥ 1 ATR). Les petits trous à peine visibles ne comptent plus.

## v3782 · Chart Check en direct : bloc « Rejoindre » corrigé sur mobile

- Sur téléphone, le bloc « En direct » débordait à droite (texte coupé, bouton « Rejoindre » hors de l'écran) : le champ du code ne force plus la largeur, le bloc tient dans l'écran.

## v3783 · Chart Check en direct : le QR code fait rejoindre directement

- En scannant le QR code (lien `?live=CODE`), le joueur rejoint la partie tout seul dès que son compte est chargé, sans appuyer sur « Rejoindre ». S'il doit d'abord se connecter, il rejoint automatiquement juste après la connexion (pendant 15 minutes).
- Code inexistant ou partie terminée : message affiché, on arrête de réessayer. « Quitter » retire le code de l'adresse (un rechargement ne fait pas rejoindre à nouveau).

## v3784 · Chart Check en direct : écran de révélation corrigé sur ordinateur

- Sur l'écran de l'hôte, à la révélation, les 4 graphiques partaient en bas de la page et l'explication / le top 5 étaient écrasés dans une colonne étroite. Les graphiques sont maintenant à gauche (avec le nombre de réponses par graphique), l'explication, le top 5 et « Question suivante » à droite.
- Le nom du marché ne chevauche plus la lettre A / B / C / D.

## v3790 · Backtest : nouveau design, plus simple

- En-tête clair (« Teste une stratégie sur des années de marché ») et « Mes stratégies » en haut à droite.
- **1 · Choisis une stratégie** : 6 cartes illustrées (Croisement EMA, RSI extrêmes, Cassure, Bollinger, Sur mesure, Script JS) au lieu des onglets et des petits boutons « Modèles ». Sous la carte choisie, la stratégie est écrite **en clair** (« Achat quand EMA 9 croise au-dessus de EMA 21 », stop, objectif…). Les conditions détaillées sont repliées dans « Modifier les règles » (ouvert d'office pour « Sur mesure »), chaque condition se lit comme une phrase sur 3 lignes.
- **2 · Marché et période** : unité de temps et période en boutons (5 min → 1 j ; 3 mois → 3 ans), dates précises repliées, nombre de bougies estimé affiché.
- **3 · Capital et risque** : seulement capital et risque par trade, avec la phrase « si le stop est touché, tu perds X $ ». Taille, levier, frais et glissement dans « Réglages avancés ».
- Nom + Enregistrer en bas, gros bouton « Lancer le backtest ». Sur téléphone : cartes en 2 colonnes compactes.
- Moteur de calcul, résultats et page non-membres inchangés.

## v3791 · Backtest : panneau de droite avant lancement refait

- L'ancien encart « Prêt à tester ta stratégie » (petite illustration + 3 cartes) est remplacé par un **aperçu** qui occupe toute la hauteur de la page : nom de la stratégie choisie, étiquettes (marché, unité de temps, période, nombre de bougies, capital, risque), bouton « Lancer » en haut à droite, les 6 indicateurs de résultat vides (« — »), une grande zone « Courbe du capital » avec une courbe fantôme et le rappel des règles du moteur (clôture / ouverture suivante, stop avant objectif, frais et glissement réels).
- L'aperçu suit les réglages de gauche en direct. Le panneau reste visible en défilant (sur ordinateur).

## v3792 · Backtest hors EDB+ : même page d'adhésion que les autres pages EDB+

- Sans EDB+, la page Backtest affiche maintenant la page d'adhésion commune (comme Replay, Challenge, Trades EDB+…) : bandeau « Teste ta stratégie sur des années de marché », boutons essai 24 h / adhésion, aperçu flouté, chiffres clés, « Tout est inclus », comparatif gratuit / EDB+.
- Backtest ajouté à la liste des fonctionnalités EDB+ (icône 🧪) et au comparatif gratuit / EDB+ : il apparaît donc aussi sur les autres pages d'adhésion et le compteur passe à 8 fonctionnalités.
- Nouvelle image `ep-backtest.webp` (capture de la page Backtest) à mettre **à côté de index.html** sur GitHub.

## v3800 · Investir : nouvelle page d'accueil

- La page affichée avant d'ouvrir son espace Investissement est entièrement refaite et occupe toute la largeur (jusqu'à 1 320 px) :
  - Bandeau plein écran : pastille « Sans levier · long terme · argent fictif », grand titre, phrase PEA 50 000 $ + compte-titres 50 000 $, bouton vert « Ouvrir mon espace · 100 000 $ », chiffres clés (PEA + CTO, frais 0,5 %, 60+ placements, dividendes réels).
  - À droite, une maquette du futur espace (patrimoine, courbe, barres PEA / compte-titres, positions), marquée « Exemple ».
  - 3 cartes : PEA, Compte-titres, Comme en vrai. Puis « Comment ça marche » en 3 étapes et un second bouton d'ouverture.
- Adapté au téléphone. L'espace Investissement une fois ouvert est inchangé.

## v3810 · Levier : x50 maximum, au-delà sur demande aux admins

- Progression par l'expérience plafonnée à **x50** : x10 au départ, x25 à 10 trades clôturés, x50 à 30 trades. Les paliers x100 (75 trades) et x200 (150 trades) automatiques sont supprimés. Un levier enregistré au-dessus du plafond est ramené au plafond ; les positions déjà ouvertes ne sont pas touchées. Admins : toujours x200. Challenge : toujours x20.
- **Demande** : cliquer sur x100 / x200 (ou pousser le curseur au maximum) affiche « Au-delà de x50, le levier se débloque sur demande » avec les boutons « Demander x100 » / « Demander x200 ». La demande est enregistrée dans `levRequests/{uid}` (pseudo, levier demandé, trades clôturés, levier actuel, statut `pending`). Le joueur voit « Demande envoyée, en attente d'un admin » ou « refusée ».
- **Admin** : les demandes apparaissent dans le filtre « Demandes » avec l'étiquette « Demande levier x100 / x200 ». Dans « Gérer » d'un joueur, nouveau groupe **Levier** : « Max x50 », « Autoriser x100 », « Autoriser x200 », « Refuser la demande ». Autoriser écrit `traders/{uid}.levUnlocked` (100 ou 200) et passe la demande en `ok` ; refuser la passe en `no`. Étiquette « Levier x100/x200 » sur les joueurs débloqués.
- **Règles Firestore à ajouter** (dans `firestore.rules`, puis `firebase deploy --only firestore:rules`) :
  1. Nouveau bloc, à côté de `match /live/{code}` :
     ```
     match /levRequests/{uid} {
       allow read: if request.auth != null && (request.auth.uid == uid || isAdmin());
       allow create, update: if isAdmin() || (request.auth != null && request.auth.uid == uid &&
         request.resource.data.status == "pending" &&
         request.resource.data.wanted in [100, 200]);
       allow delete: if isAdmin();
     }
     ```
  2. Dans la règle de mise à jour de `traders/{traderId}` par le joueur lui-même (là où `themesUnlocked` doit rester identique), ajouter :
     ```
     && request.resource.data.get('levUnlocked', 0) == resource.data.get('levUnlocked', 0)
     ```
     pour qu'un joueur ne puisse pas se débloquer le levier lui-même.

## v3811 · Multi-graphiques : graphiques ajoutés écrasés en haut de leur panneau (app Mac / Safari)

- **Bug** (capture) : dans le plein écran à plusieurs graphiques, les graphiques ajoutés (Liquidations, Footprint, TPO…) n'étaient dessinés que sur environ 150 px en haut de leur panneau, le reste restant vide. 150 px, c'est la hauteur par défaut d'une iframe ou d'un `<svg>` quand Safari ignore la hauteur demandée.
- **Correctifs :**
  - l'iframe d'un graphique ajouté est posée en absolu sur tout son panneau (`inset:0`, 100 % × 100 %), au lieu de dépendre d'un `height:100%` dans une colonne flex ;
  - dans le graphique ajouté, une vérification toutes les 0,7 s (et à chaque redimensionnement, retour sur l'onglet ou affichage) compare la hauteur du graphique à la place disponible (du haut de la zone du graphique au bas du panneau). Si elles diffèrent, la hauteur est corrigée et le graphique redessiné. On ne dépend plus seulement du ResizeObserver, pas toujours appelé dans une iframe Safari.
- Testé en forçant le graphique à 150 px : il reprend sa pleine hauteur en moins d'une seconde.
- Règles de la v3810 (bloc `levRequests` + `levUnlocked` protégé) **ajoutées dans `firestore.rules`**. Il reste à lancer `firebase deploy --only firestore:rules`.

## v3820 · Investir : aller au graphique depuis la fiche d'un actif

- En cliquant sur un actif dans Investissement, la fiche propose maintenant, sous Acheter / Vendre / Programmer, un lien vers son graphique :
  - **« Voir le graphique dans le terminal »** quand le marché existe dans le terminal : ETF S&P 500 (PEA ou non) → SPY, ETF Nasdaq-100 → QQQ, or, argent, pétrole, Bitcoin, Ethereum, Solana. La fiche se ferme, la page Terminal s'ouvre directement sur ce marché. Pour un ETF, la mention « même évolution que cet ETF » rappelle que c'est l'indice suivi qui est affiché.
  - **« Voir le graphique sur TradingView »** (nouvel onglet) pour les actions et ETF européens (Euronext Paris / Amsterdam, Xetra) et les actions américaines.
  - Pas de lien pour les obligations (pas de graphique de cours).

## v3830 · Investir : déplacer des fonds entre PEA et compte-titres

- Nouveau bouton **« Déplacer des fonds »** en haut de l'espace Investissement (sur toutes les pages : vue d'ensemble, PEA, compte-titres, graphiques).
- Fenêtre « Déplacer des fonds » : on choisit **Depuis** (compte-titres, PEA, et « Liquidités à placer » s'il en reste) et **Vers**, avec les espèces disponibles de chaque compte, puis le montant (bouton « Tout »). Seules les espèces se déplacent : pour transférer la valeur de ses titres, il faut d'abord les vendre.
- **Compte-titres → PEA** : autorisé dans la limite du plafond de versements du PEA (affiché).
- **PEA → compte-titres** : comme en vrai, un retrait avant 5 ans clôture le PEA. La fenêtre l'explique et indique la date à partir de laquelle le transfert sera possible ; après 5 ans, le transfert est autorisé sans clôture.
- Chaque transfert apparaît dans l'historique (« Transfert du compte-titres vers le PEA »). Versements comptabilisés sur chaque enveloppe mis à jour.

## v3831 · Déplacer des fonds : plus de blocage des 5 ans

- Le transfert **PEA → compte-titres** est maintenant possible à tout moment : l'encadré « Ton PEA a moins de 5 ans » est retiré. Seule limite restante : le plafond de versements du PEA pour les transferts vers le PEA.

## v3840 · Anthropic (ANT) en trading et en investissement · « Voir le graphique » vers la page Graphiques

- **Anthropic ajouté :**
  - **Terminal** : marché « ANT · Anthropic (pré-IPO) », nouvelle catégorie **Actions** dans la liste des marchés. Prix : contrat perpétuel pré-IPO du dex HIP-3 « xyz » de Hyperliquid (coin `ANT`), le même qui suivra l'action après l'introduction prévue le 19/11/2026. Graphique TradingView : `HIP3XYZ:ANTUSDC.P`.
  - **Investissement** : « Anthropic » dans les actions US (compte-titres, non éligible PEA), secteur Intelligence artificielle, avec une description qui explique qu'avant la cotation le prix est celui du contrat pré-IPO (pari sur le futur cours, fourchette annoncée 70–78 $).
  - **Serveur** : ANT ajouté à la liste des marchés de `functions/index.js` (TP/SL et liquidations marqués côté serveur même quand le joueur est hors ligne). **À déployer** : `firebase deploy --only functions:paperTapeMark`.
- **« Voir le graphique »** dans la fiche d'un actif ouvre maintenant la page **Graphiques** de l'espace Investissement directement sur cet actif (plus de redirection vers le terminal ni vers TradingView).

## v3850 · Chart Check : sweeps sans ambiguïté, graphiques peu liquides écartés

- **Questions « sweep d'un sommet / d'un creux »** : le bon graphique devait seulement montrer une mèche au-dessus d'un petit sommet récent puis une baisse de 0,8 ATR, ce qui donnait des réponses ambiguës (capture : sweep minuscule en bas d'une forte baisse). Désormais :
  - le sommet (creux) pris est un vrai repère : le plus haut (bas) des 20 bougies qui le précèdent, dans la partie affichée, au moins 8 bougies avant le sweep, suivi d'un repli d'au moins 1,5 ATR et 15 % de la hauteur du graphique ;
  - la mèche le dépasse franchement (au moins 0,15 ATR) sans le casser de plus de 1,5 ATR, et la bougie clôture de l'autre côté ;
  - ensuite le prix repart d'au moins 1,5 ATR et 12 % de la hauteur du graphique.
- **Graphiques trop peu liquides** (capture : Or 5 min, bougies plates) : écartés de Chart Check quand plus de 20 % des bougies sont plates (moins d'un cinquième de la taille médiane), plus de 12 % des clôtures se répètent, ou plus de 5 % des bougies sont sans volume.

## v3860 · Multi-graphiques : graphiques ajoutés réduits (Opera GX, app Chrome)

- **Bug** (captures Opera GX et site installé comme app Chrome) : certains graphiques ajoutés (TPO, Liquidations, Footprint) restaient dessinés sur environ 200 px en haut de leur panneau.
- **Cause probable** : dans l'iframe, la zone du graphique pouvait garder une petite hauteur ; la correction de la v3811 agrandissait le `<svg>`, mais le ResizeObserver le recalait aussitôt sur la hauteur de la zone, donc la correction s'annulait.
- **Correctif** : dans un graphique ajouté, la hauteur est maintenant calculée depuis la fenêtre du panneau (bas du panneau moins le haut de la zone du graphique et ce qui est dessous), et appliquée en pixels à la zone **et** au `<svg>`, puis le graphique est redessiné immédiatement (sans attendre `requestAnimationFrame`, qui peut être ralenti dans une iframe). Vérifié toutes les 0,7 s, à chaque redimensionnement, retour sur l'onglet et changement de barre.
- Testé en cassant volontairement la mise en page (zone ramenée à 200 px) : le graphique reprend toute la hauteur en moins d'une seconde, et suit ensuite les redimensionnements du panneau.

## v3870 · Investissement : prix d'entrée et prix de revient · Trading : actions US

- **Investissement · Mes lignes** : nouvelles colonnes **Prix d'entrée** (prix moyen payé par part, hors frais, avec le **PRU** frais inclus juste dessous), **Cours** (avec l'écart en % par rapport au prix d'entrée) et **Investi** (prix de revient total de la ligne). Une ligne **Total des lignes** en bas donne l'investi, la valeur et la +/- value globales. Sur mobile, prix d'entrée, PRU et investi s'affichent sous le nom de l'actif.
- **Fiche d'un actif · Ta position** : prix d'entrée moyen, PRU, prix de revient et cours actuel (en % vs l'entrée), pour chaque enveloppe.
- Le montant acheté hors frais est désormais suivi par ligne (`gross`). Pour les lignes déjà ouvertes, il est déduit du coût (frais de 0,5 %), donc le prix d'entrée affiché est exact.
- **Trading** : 19 actions US ajoutées à côté d'Anthropic (filtre « Actions ») : Apple, Microsoft, Nvidia, Alphabet, Amazon, Meta, Tesla, Netflix, AMD, Broadcom, TSMC, Micron, Intel, Oracle, Palantir, Coinbase, Robinhood, Strategy, Eli Lilly. Prix = perps du dex HIP-3 xyz de Hyperliquid (24 h/24, même source qu'ANT), graphique TradingView `HIP3XYZ:<ticker>USDC.P`. Une action absente du dex est masquée automatiquement. Le nom « Anthropic (pré-IPO) » devient « Anthropic ».
- **Serveur** : les mêmes actions sont ajoutées dans `functions/index.js` (prix serveur pour les liquidations / TP-SL). À déployer : `firebase deploy --only functions:paperTapeMark`.

## v3880 · Défi du jour et Chart Check : plus de graphiques illisibles

- **Bug** (capture : Défi du jour, Or en 15 min) : des graphiques couverts de grandes mèches, où les bougies sont si grandes par rapport à la hauteur du graphique qu'on ne lit plus rien. C'est surtout l'or (PAXG sur Binance, marché mince).
- **Correctif** : nouvelle fonction `chartUnreadable` sur la fenêtre affichée. Un graphique est écarté si ses bougies sont plates ou sans volume (règle de la v3850), ou si la bougie médiane dépasse 10 % de la hauteur du graphique, si les mèches les plus longues (90e centile) dépassent 12 %, ou si les corps sont minuscules face aux mèches.
- Calibré sur 80 graphiques Binance réels : écarte environ 12 % des graphiques crypto et 70 % de ceux de l'or. L'or reste au programme quand son graphique est propre.
- **Défi du jour** : appliqué à partir du 27/11/2026 et en mode illimité. Les jours d'avant gardent leurs graphiques (archives identiques pour tout le monde). Si trop peu de graphiques lisibles passent, le défi reprend les anciennes règles plutôt que de ne rien afficher.
- **Chart Check** : la même règle s'ajoute au filtre des graphiques peu liquides.

## v3890 · Compète live (3 équipes, écrans et caméras en direct)

- **Créer** : onglet Admin › bouton « 🏆 Compète live ». Une compète est créée (code à 6 chiffres) et la **régie** s'ouvre en plein écran (`?compete=CODE&regie=1`, admins seulement). En lobby : QR code et lien pour les équipes, noms des 3 équipes (par défaut Cerine & Jeanne, Raph & Gabriel, Arthur & Ruben), durée (20 min par défaut) et capital de référence (10 000 $).
- **Équipes** : sur chaque ordinateur, ouvrir le lien `?compete=CODE`, se connecter à un compte Paper Tape, choisir son équipe dans le panneau en bas à gauche, puis « Partager écran + caméra » (choisir l'écran entier ou la fenêtre Paper Tape). Le flux part en direct vers la régie en WebRTC (pair à pair, signalisation par Firestore, STUN Google).
- **Règles pendant la compète** : levier x5 maximum (le curseur est plafonné), exposition totale plafonnée à capital × levier (50 000 $ par défaut), ordres bloqués avant le départ et après la fin. Score = gain en $ de l'équité depuis le départ (frais compris). À la fin, les positions des équipes sont fermées automatiquement.
- **Régie** : chrono (décompte de 5 s au départ), classement en direct, pour chaque équipe son écran, sa caméra, son gain, ses positions (actif, sens, levier, taille, entrée, P&L), son exposition et son nombre de trades. Un clic sur une équipe l'affiche en grand : molette pour zoomer dans son écran, glisser pour se déplacer, double-clic pour revenir à 100 %, Échap pour revenir aux 3 équipes. Boutons « Reconnecter » (redemande le flux vidéo) et « Libérer l'équipe ».
- **Firestore** : nouvelles collections `comp/{code}` (admin), `comp/{code}/teams/{tid}` (l'équipe qui l'a prise), `comp/{code}/rtc/{tid}` et `/cand` (signalisation WebRTC). Règles ajoutées dans `firestore.rules` : à déployer avec `firebase deploy --only firestore:rules`.
- **À tester avant le jour J** : sur Mac, autoriser le navigateur dans Réglages Système › Confidentialité et sécurité › Enregistrement de l'écran (puis relancer le navigateur). Mettre les 4 ordinateurs (3 équipes + régie) sur le même Wi-Fi ou partage de connexion : sans serveur TURN, certains réseaux (Wi-Fi d'école, 4G entre opérateurs) peuvent bloquer la vidéo en pair à pair. Le classement et les positions passent par Firestore et marchent même si la vidéo ne passe pas.
- Testé en local avec deux navigateurs : connexion WebRTC établie, écran et caméra reçus par la régie, levier plafonné à x5 côté équipe au départ.

## v3891 · Compète live : lien ouvert avant la connexion

- Un joueur qui ouvrait le lien `?compete=CODE` sans être connecté voyait le panneau, mais l'écoute Firestore était refusée et ne reprenait pas après la connexion (équipes jamais affichées). Désormais le panneau affiche « Connecte-toi… » et la compète se charge dès que le compte est connecté.

## v3900 · Compète live : page équipe verrouillée, micro, régie « plateau TV »

- **Page équipe verrouillée** : une fois connecté, le lien `?compete=CODE` passe Paper Tape en mode compète. La barre latérale, la barre du haut, les bannières et le mode débutant sont masqués, et on ne peut plus changer de page (terminal seul). Un bandeau fixe aux couleurs de l'équipe affiche le chrono, le gain, le rang, le bouton micro et l'état du partage. Écrans plein cadre successifs : choix de l'équipe (3 cartes), « Dernière étape » (partager écran + caméra + micro, règles), compte à rebours 5-4-3-2-1, fiche de fin avec le podium. « Préparer mon graphique » masque l'écran d'attente pour régler le terminal avant le départ.
- **Micro** : capté avec la caméra (suppression d'écho et de bruit) et envoyé à la régie dans la même connexion WebRTC. Il démarre coupé. L'équipe l'active ou le coupe avec le bouton du bandeau ; la régie peut le couper de son côté (champ `adminMute` dans `comp/{code}/rtc/{tid}`), l'équipe voit alors « Coupé par la régie » et ne peut pas le rallumer. La régie entend les équipes (bouton « Activer le son » si le navigateur bloque la lecture).
- **Régie refaite** : fond sombre en dégradé, gros chrono avec barre de progression (rouge et pulsant la dernière minute), pastille LIVE, cours du BTC. Trois « stations » aux couleurs des équipes (orange, bleu, violet) : rang, nom, micro, écran partagé, caméra ronde, gain en grand, courbe du gain (un point toutes les 5 s), exposition, trades, positions. Le leader a un halo. En bas : course des gains (barres centrées sur zéro) et fil d'événements (ouvertures, fermetures, changement de leader). Salle d'attente avec QR code et règles. Compte à rebours et écran de victoire avec podium en plein écran.
- **Contrôles admin** dans un tiroir (bouton ⚙ discret ou touche H) pour garder le stream propre : démarrer, arrêter, nouvelle manche, plein écran, son, lien, noms et réglages, et par équipe : micro, reconnecter, libérer.
- **Raccourcis régie** : clic sur une équipe (ou touches 1, 2, 3) pour la mettre en grand, molette pour zoomer dans son écran, **double-clic sur une caméra pour l'afficher en plein écran, double-clic à nouveau pour revenir** (Échap marche aussi).
- Règles Firestore inchangées (`rtc` déjà ouvert aux comptes connectés).
- Testé en local avec deux navigateurs : écran, caméra et micro reçus par la régie, micro coupé puis rallumé par la régie, caméra plein écran au double-clic et retour au double-clic.

## v3910 · Compète live : gain en direct, équipe en plein écran, compte à rebours, écran de victoire

- **Gain en direct** : chaque équipe envoie son gain et ses positions à la régie environ 12 fois par seconde par un canal de données WebRTC (le même lien que l'écran et la caméra). Chaque mouvement de prix se voit tout de suite sur le stream : gain, P&L de chaque position, course des gains, classement, leader. Le chiffre s'illumine en vert quand il monte, en rouge quand il baisse. Firestore (toutes les 2 s) reste en secours. Le bandeau de l'équipe suit aussi chaque mouvement. La courbe de gain prend un point par seconde.
- **Équipe en plein écran sur la régie** : double-clic sur l'écran d'une équipe, bouton ⤢ (visible au survol), Maj+1/2/3 ou F (le leader). L'écran prend toute la place, la caméra reste en haut à droite, le gain et les positions passent dans un encart en bas à gauche, le chrono et la course restent visibles. Double-clic ou Échap pour revenir. Le leader a maintenant un contour lumineux qui tourne.
- **Compte à rebours de 5 s** sur le stream et chez les équipes : anneau qui se vide chaque seconde, gros chiffre qui apparaît d'un coup, ondes, 3-2-1 en doré, puis « GO · Tradez ! » en vert avec un flash. Un bip par seconde et un bip plus aigu au départ.
- **Écran de victoire refait** : calcul des résultats (2,5 s, le temps que les positions soient fermées), puis podium qui monte (3e, 2e, puis 1er), confettis aux couleurs des équipes, trophée, nom des vainqueurs en grand, gain et rendement, encart de la récompense, et tableau détaillé par équipe : gain final, rendement, trades, meilleur et pire trade, pic de gain, plus bas, exposition max.
- **Récompense** réglable dans le tiroir de la régie (par défaut « Restau offert ») : affichée dans la salle d'attente, sur l'écran de victoire et sur la fiche de fin de l'équipe gagnante.
- Les boutons du tiroir ne sont plus reconstruits à chaque mise à jour (les clics ne sautent plus).
- Testé en local avec deux navigateurs : gain reçu par la régie en moins de 250 ms, plein écran au double-clic et à Maj+3, sortie avec Échap, compte à rebours et écran de victoire.

## v3920 · Compète live : caméra des commentateurs

- Nouvelle caméra commentateurs dans la régie : touche C ou bouton « Activer la caméra » dans le tiroir (H). Elle s'affiche en vignette 16/9 avec un bandeau « Commentateurs · EN DIRECT ». On la déplace en la glissant, un double-clic change sa taille (petite, moyenne, grande). Choix de la caméra dans le tiroir quand il y en a plusieurs (webcam intégrée ou externe). Position, taille et caméra sont mémorisées sur cet ordinateur.
- La caméra reste sur l'ordinateur de la régie : elle n'est affichée que dans la page (donc dans le stream) et rien n'est envoyé ailleurs. Le son des commentateurs passe par le micro du logiciel de stream (OBS).

## v3930 · Compète live : page trader dédiée en thème clair, gain plus visible, plein écran total, compte à rebours stable

- **Page trader dédiée** : en mode compète, le terminal est remplacé par une page simple, en thème clair (Blanc papier) quel que soit le thème choisi. À gauche, le graphique interne seul (indicateurs, unités de temps et outils de dessin gardés ; TradingView, TPO, liquidations, couleurs des bougies et zoom retirés). À droite, une colonne avec le gain de la compète en grand (vert ou rouge, % du capital), l'équité, le PnL latent, une jauge d'exposition (capital × levier), les positions ouvertes (sens, levier, PnL latent en $ et en % de la marge, prix d'entrée et prix actuel, bouton Fermer) et le ticket d'ordre. Les widgets graphique et ticket sont déplacés dans cette page puis remis à leur place en quittant la compète (la disposition habituelle n'est pas modifiée). Bandeau et écrans d'attente passés en clair eux aussi.
- **Frais divisés par 4 pendant la compète** : 0,01 % (taker) et 0,005 % (maker) au lieu de 0,04 % et 0,02 %. Les frais normaux reviennent en quittant la compète.
- **Régie : gain plus visible** : chaque équipe a un bloc « Gain » teinté vert ou rouge avec un halo et la flèche ▲/▼ du rendement, et un bloc « Latent » (somme du PnL des positions ouvertes) avec une barre centrée sur zéro, qui brille quand l'écart devient grand.
- **Plein écran total** : un double-clic sur l'écran d'une équipe l'affiche sur toute la page (chrono en haut au centre, nom en haut à gauche, caméra en haut à droite, gain en bas à gauche). Double-clic à nouveau pour sortir. Un simple clic attend maintenant un court instant avant de mettre une équipe en avant, pour qu'un double-clic ne change plus la disposition entre les deux clics.
- **Compte à rebours corrigé** : il clignotait chez les équipes parce que l'écran d'attente était reconstruit à chaque mise à jour Firestore (toutes les 2 s par équipe) et que le chiffre disparaissait jusqu'au tick suivant. L'écran et le bandeau ne sont plus réécrits que s'ils changent. L'écran « GO · Tradez ! » reste 2 s.

## v3931 · Compète live : « Tradez ! » clignote

- Sur l'écran GO (régie et équipes), le texte « Tradez ! » est plus grand et clignote rapidement (4 fois par seconde) pendant les 2 secondes du départ.

## v3940 · Compète live : compte séparé à 10 000 $, partage plus solide, chrono, caméras coupables

- **Compte de compète séparé** : en ouvrant le lien de la compète, chaque trader passe sur un compte à part qui démarre au capital de la compète (10 000 $ par défaut, réglable dans le tiroir). Le gain = équité − capital de départ, donc tout le monde part de 0. Le vrai compte (et un éventuel compte prop, dont le challenge est mis en pause) est mis de côté : aucune sauvegarde Firestore et aucun rechargement du compte pendant la compète, il revient intact en quittant. Le compte de compète est gardé sur l'ordinateur (localStorage, par code de compète) pour survivre à un rechargement de page, et remis à zéro à chaque « Nouvelle manche ». À la fin, positions fermées et ordres en attente annulés, gain figé.
- **Partage d'écran plus solide** : la connexion est considérée établie dès que le lien WebRTC ou le canal de données est ouvert (avant, certains navigateurs restaient en « Connexion… » et l'écran « Partage coupé » recouvrait le terminal au départ, ce qui ressemblait à une coupure). Plus aucun écran bloquant pendant la compète : le bouton du bandeau passe en rouge clignotant « Partage coupé · relancer » seulement si l'écran n'est vraiment plus partagé. Si la connexion tombe alors que l'écran est toujours partagé, l'équipe relance toute seule (après 3 s, ou toutes les 12 s tant que ça ne passe pas), et la régie redemande une connexion de son côté après 4 s.
- **Chrono refait** : capsule en verre avec contour lumineux qui tourne pendant la compète, gros chiffres, deux-points qui clignotent, barre de progression avec une tête lumineuse. Rouge et pulsant la dernière minute. La phrase « Levier x5 max » sous le chrono est retirée.
- **Caméras des équipes coupables depuis la régie** : bouton « Couper la caméra » par équipe et « Caméras équipes : tout couper / tout rallumer » dans le tiroir. La bulle disparaît du stream et la caméra de l'équipe est mise en pause (champ `camOff` dans `comp/{code}/rtc/{tid}`).

## v3941 · Compète live : les traders voient leur caméra

- En haut de la colonne de droite de la page trader : l'aperçu de sa propre caméra (en miroir, 16/9, contour aux couleurs de l'équipe) avec le badge « Ta caméra · en direct sur le stream ». Si la régie coupe la caméra, l'aperçu affiche « Caméra coupée par la régie ». L'aperçu apparaît dès que l'équipe a partagé écran + caméra et disparaît si le partage s'arrête.

## v3950 · Compète live : compte réel jamais rechargé pendant la compète, révélation des résultats

- **Correctif important** : le compte de compète pouvait être remplacé par le vrai compte du joueur (ex. 247 000 $ affichés, avec un gain énorme sans aucun trade). La relecture automatique du compte quand l'onglet revient au premier plan (autre onglet ouvert sur le même compte, comme la régie, ou passage du serveur) rechargeait l'état réel par-dessus. Pendant la compète, cette relecture, le rattrapage hors ligne et les changements faits par un admin sont maintenant mis en attente et appliqués seulement en quittant la compète. Les anciennes sauvegardes locales du compte de compète (qui pouvaient contenir le vrai compte) sont ignorées : le compte repart de 10 000 $.
- **Révélation des résultats** sur la régie, à la fin : « Les résultats », puis la 3e place, la 2e place (nom en grand, gain qui défile), un roulement « Et les vainqueurs sont… », et les vainqueurs avec un flash, le trophée, une fanfare et les confettis ; ensuite le récapitulatif (podium, récompense, tableau détaillé). Environ 10 secondes. Un clic passe directement au récapitulatif.
- Récompense par défaut : « 2 entrecôtes au restau » (modifiable dans le tiroir).

## v3951 · Compète live : équipe 3 renommée

- Noms d'équipes par défaut d'une nouvelle compète : « Arthur & Vicente » remplace « Arthur & Ruben ». Une compète déjà créée garde ses noms : les changer dans le tiroir de la régie (H › noms › Enregistrer).

## v3960 · Compète live : téléphone comme caméra des commentateurs

- **Régie** : dans le tiroir (touche H), bloc « Caméra commentateurs », bouton « Téléphone caméra ». Il affiche un QR code (lien `?compete=CODE&cam=1`). Le téléphone le scanne, se connecte à un compte Paper Tape et appuie sur « Lancer la caméra » : sa vidéo arrive dans la bulle « Commentateurs » du stream à la place de la webcam de l'ordi. « ● Téléphone connecté » s'affiche dans le tiroir, avec « Masquer / Afficher le téléphone » (touche C aussi).
- **Page du téléphone** : vidéo plein écran, état (« En attente de la régie… », « ● En direct sur la régie »), bouton « Changer de caméra » (avant / arrière, sans couper la connexion ; la caméra arrière n'est pas affichée en miroir sur le stream), « Quitter ». L'écran reste allumé (Wake Lock) ; si le téléphone se verrouille ou si la connexion tombe, il se reconnecte tout seul. Si la régie est rechargée, elle redemande la vidéo au téléphone.
- Signalisation WebRTC dans `comp/{code}/rtc/com` (même collection que les équipes, règles Firestore inchangées). Vidéo seule, pas de son.
- Correctif : quand une régie rechargée redemandait une connexion (champ `want`), elle pouvait réécrire ce champ en boucle jusqu'à la nouvelle offre ; c'est maintenant limité à une demande toutes les 3 s (équipes et téléphone).
- Conseil : téléphone à l'horizontale, branché, sur le même Wi-Fi que la régie.

## v3961 · Compète live : caméra des commentateurs en plein écran

- **Plein écran** : double-clic sur la bulle « Commentateurs » (webcam de l'ordi ou téléphone lié) ou touche **V** pour l'afficher sur toute la régie ; double-clic, V ou Échap pour revenir. Aussi depuis le tiroir : « Caméra en plein écran (V) ».
- **Taille de la bulle** : boutons S / M / L dans le tiroir (le double-clic sert maintenant au plein écran). La taille reste enregistrée.
- Le tiroir de la régie passe au-dessus de la caméra en plein écran pour rester accessible (touche H).

## v3970 · Compète live : tous les actifs, ticket simplifié, équipe 3 avec Ruben

- **Équipe 3** renommée « Arthur, Vicente & Ruben » (nouvelles compètes ; pour une compète déjà créée, renommer dans le tiroir de la régie).
- **Tous les actifs pendant la compète** : barre d'actifs au-dessus du graphique de la page trader (BTC, ETH, SOL, HYPE, XRP, ZEC, ASTER, SUI, DOGE, LINK, AVAX, forex…), avec prix et variation du jour en direct. Un clic change l'actif du graphique et du ticket. L'actif affiché est encadré, un point signale les actifs où l'équipe a une position. Les actifs sans cotation (flux optionnels hors ligne) sont masqués. L'exposition max (capital × levier) compte toutes les positions, tous actifs confondus.
- **Ticket d'ordre simplifié** pendant la compète : Long / Short (gros boutons), levier, taille (montant de marge, curseur et 10/25/50/75/100 %), notionnel et marge requise, bouton d'envoi. Masqués : type d'ordre (toujours au marché), mode de marge, unités, TP/SL, prix limite, détails (liquidation, spread, commission, marge disponible). Le ticket normal revient à la fin de la compète.

## v3971 · Compète live : barre d'actifs classée par marché

- Vérifié : la barre d'actifs de la compète contient tous les marchés de Paper Tape : **Crypto** (BTC, ETH, SOL, HYPE, XRP, ZEC, ASTER, SUI, DOGE, LINK, AVAX), **Forex** (EURUSD, puis GBPUSD, USDJPY, USDKRW quand leur flux répond), **Indices** (SPY, QQQ), **Matières premières** (or, argent, pétrole), **Actions** (ANT, puis AAPL, MSFT, NVDA, TSLA, etc. quand leur flux répond). Seul le DXY (retiré du site) n'y est pas.
- Les actifs sont maintenant groupés avec un petit titre par marché (Crypto, Forex, Indices, Matières premières, Actions).
- La molette de la souris fait défiler la barre horizontalement.

## v3980 · Compète live : clic sur une position, double-clic sur le graphique trader

- **Clic sur une position** (colonne de droite de la page trader) : le graphique et le ticket passent sur l'actif de cette position, la barre d'actifs défile jusqu'à lui. La position de l'actif affiché est encadrée.
- **Double-clic sur le graphique** (page trader) : avant, il lançait le plein écran normal du terminal, ce qui cassait la page de compète. Maintenant, il met le graphique en grand dans la page (barre d'actifs et colonne de droite masquées, bandeau du haut conservé, boutons SHORT / LONG du graphique toujours là). Double-clic, Échap ou le bouton « Quitter le grand écran » pour revenir.

## v3981 · Compète live : caméras moins saccadées

- **Équipes** : la caméra part en priorité haute, 960×540 à 30 images/s (avant 640×480 à 15), réglée pour garder la fluidité plutôt que la définition (900 kb/s max). Le partage d'écran est plafonné à 1,5 Mb/s et 10–12 images/s, réglé pour garder la netteté du graphique : il laisse plus de place aux caméras sur le Wi-Fi (avant 2,5 Mb/s par équipe). Micro en priorité haute.
- **Téléphone caméra** : priorité haute, 30 images/s, 2,5 Mb/s max.
- **Régie** : lecture des vidéos sans tampon supplémentaire (moins de retard), et suppression des flous d'arrière-plan posés au-dessus des vidéos (étiquette des commentateurs, équipe en plein écran), qui étaient recalculés à chaque image.
- Si ça rame encore : tous les appareils sur le même réseau (partage de connexion d'un téléphone en 5 GHz plutôt que le Wi-Fi de l'école), Chrome à jour sur la régie, et fermer les autres onglets de la régie.

## v3990 · Compète live : on rejoint depuis le profil, sans lien ni code

- **Profil › Compétition** : dès qu'une compète est ouverte (salle d'attente ou en cours), une carte « Compétition » apparaît dans la page Profil de tous les comptes connectés : état (Salle d'attente / En cours), durée, capital, levier, récompense, et un bouton par équipe (« Rejoindre », « Déjà prise (pseudo) », ou « Ton équipe · reprendre »). Un clic ouvre la compète et prend l'équipe directement, sans passer par l'écran de choix.
- À l'ouverture d'une compète, les traders connectés reçoivent une fois le message « Compétition ouverte : Profil › Compétition pour rejoindre ton équipe » (pas les admins).
- **Salle d'attente de la régie** : le QR code, le lien et le code sont remplacés par « Paper Tape › Profil › Compétition ». L'ancien lien `?compete=CODE` marche toujours (bouton « Copier le lien » du tiroir) au cas où.
- Les compètes oubliées ne s'affichent pas : salle d'attente de plus de 12 h, ou compète dont la fin est passée depuis plus de 10 min.
- Lecture de `comp` (requête `status in [lobby, running]`) et de `comp/{code}/teams` : déjà autorisées aux comptes connectés, **règles Firestore inchangées**, pas d'index à créer.
- Toujours un compte par équipe.

## v3991 · Compète live : une seule compète dans le profil

- La carte « Compétition » du profil affichait toutes les compètes encore ouvertes (par exemple deux salles d'attente créées le même jour). Elle n'en montre plus qu'une : celle en cours, sinon la plus récente.
- Créer une nouvelle compète ferme automatiquement les anciennes encore en salle d'attente ou en cours (status `done`, `closedBy: "new"`).
- Pour faire disparaître tout de suite les deux anciennes : créer la compète du jour depuis la régie (elle ferme les autres).

## v4000 · Compète live : une seule salle, n'importe quel compte prend son équipe, hébergement depuis Admin

- **Une seule salle** : la compète est toujours le même document `comp/salle` (plus de codes à 6 chiffres). La page Profil n'écoute que cette salle.
- **Admin › « 🏆 Héberger la compète »** : ouvre la régie sur la salle. Si une partie est déjà ouverte (salle d'attente ou en cours), on reprend la régie dessus ; sinon la salle est rouverte en salle d'attente, en gardant les noms d'équipes, la durée, le capital et la récompense. Les anciennes compètes à code encore ouvertes sont fermées.
- **N'importe quel compte peut prendre une équipe** (utile à 2 par équipe) : depuis Profil › Compétition, une équipe déjà utilisée affiche « Prendre la main (actuellement pseudo) ». Après confirmation, l'équipe passe sur ce compte ; l'autre ordinateur est détaché (message « Un autre compte a pris la main sur ton équipe ») et arrête son partage. Même chose depuis l'écran de choix des équipes.
- La publication du gain ne réécrit plus `uid` ni `pseudo` (posés seulement à la prise d'équipe) : un ordinateur détaché ne peut pas reprendre l'équipe par erreur.
- **Règles Firestore modifiées** (`comp/{code}/teams/{tid}`, update) : un compte connecté peut écrire l'équipe s'il la met à son propre nom (`uid` = lui). À déployer : `firebase deploy --only firestore:rules`. Sans ce déploiement, « Prendre la main » est refusé (rejoindre une équipe libre marche).
- Testé en local : régie hébergée depuis Admin, compte A rejoint l'équipe 1 depuis le profil, compte B prend la main, A est détaché, la régie voit B.

## v4001 · Compète live : quitter l'écran de fin

- L'écran de fin de la page trader (podium, gain) n'avait aucune sortie : il fallait recharger la page avec le lien. Bouton **« Quitter et revenir à mon compte »** : coupe le partage, ferme la compète sur cet ordinateur, rend le vrai compte (le compte de compète est mis de côté), le thème et le ticket normal, et revient au terminal.
- Même sortie dans la salle d'attente : « Quitter la compète » (sous « Préparer mon graphique »).

## v4010 · Compète live : retour au lien / QR code pour rejoindre

- Annulation de la v3990 (« rejoindre depuis le profil ») et de la salle unique de la v4000 : on revient au fonctionnement d'avant.
  - La carte « Compétition » du profil est retirée.
  - La salle d'attente de la régie réaffiche le **QR code, le lien `?compete=CODE` et le code**.
  - Admin › « 🏆 Compète live » crée de nouveau une compète avec un code à 6 chiffres (les anciennes compètes encore ouvertes sont toujours fermées à la création).
- Conservé : n'importe quel compte peut prendre la main sur une équipe depuis l'écran de choix (« Prendre la main », règles Firestore v4000), le bouton « Quitter et revenir à mon compte » (v4001), et tout le reste (actifs, ticket simplifié, caméras, téléphone).

## v4011 · CORRECTIF URGENT : la compète écrasait le vrai compte

- **Bug (présent depuis la v3940, compte de compète séparé)** : si une sauvegarde du vrai compte était encore en attente au moment d'entrer dans la compète (ce qui arrive souvent juste après la connexion), elle partait pendant la compète, par exemple quand l'onglet passait en arrière-plan (choix de l'écran à partager, changement d'appli). Elle écrivait alors le compte de compète (10 000 $, historique vide) à la place du vrai compte dans `traders/{uid}`. Les comptes touchés sont ceux qui ont rejoint une compète (lien `?compete=`).
- **Correctif** : en entrant dans la compète, la sauvegarde en attente est annulée, et toute sauvegarde (y compris forcée à la mise en arrière-plan) est refusée tant que le compte de compète est actif. Testé : vrai compte à 100 000 $ avec sauvegarde en attente → entrée en compète → onglet en arrière-plan → le document Firestore reste à 100 000 $.
- **Récupération des comptes touchés** : seulement possible si la restauration à un instant donné (PITR) ou des sauvegardes Firestore étaient activées sur le projet (voir la réponse de Claude). Sinon : `weekStartEquity` (équité du lundi) est resté intact dans chaque document et peut servir à remettre le solde à la main depuis l'admin ; les trades au-delà des 200 derniers sont dans `traders/{uid}/tradeArchive`.

## v4012 · Admin : réparer les comptes écrasés par la compète

- Vérifié : la restauration à un instant donné (PITR) n'était pas activée (`POINT_IN_TIME_RECOVERY_DISABLED`, historique gardé 1 h). L'état d'avant la compète ne peut pas être relu dans Firestore.
- **Admin › « 🩹 Réparer les comptes de la compète »** : liste les comptes à moins de 15 000 $ dont l'équité de lundi (`weekStartEquity`, resté intact) était plus haute d'au moins 5 000 $. Chaque compte coché est remis à son équité de lundi : cash = équité de lundi, positions, ordres, trades de la compète et statistiques retirés (écriture admin avec `adminEpoch`, les appareils ouverts reprennent le document). Décocher les comptes qui ont vraiment perdu leur argent. Les gains ou pertes entre lundi et la compète, et l'historique d'avant, sont perdus.
- À faire une fois : activer PITR (7 jours d'historique) : `firebase firestore:databases:update "(default)" --point-in-time-recovery ENABLED`.

## v4013 · Admin : réparation des comptes, montant au choix

- « 🩹 Réparer les comptes de la compète » liste maintenant **tous** les comptes sous 15 000 $. Ceux dont l'équité de lundi est nettement plus haute sont cochés d'office avec ce montant ; les autres (compte écrasé avant lundi, donc équité de lundi déjà à ~10 000 $) apparaissent décochés avec 100 000 $ proposé : on coche et on tape le solde à remettre.
- La réparation remet aussi `weekStartEquity` au solde restauré (le classement de la semaine ne montre pas un faux gain).
- À faire **avant lundi** : lundi, l'équité de lundi est recalculée à partir du solde actuel (10 000 $) et ne sert plus de repère.

## v4020 · Compète live : fin de la « Reconnexion… » en boucle

- **Cause principale** : avec deux régies ouvertes en même temps (deux onglets, deux ordinateurs, ou une régie restée ouverte), chacune redemandait la vidéo des équipes dès que l'autre l'avait prise. Les équipes refaisaient une connexion toutes les quelques secondes : « Reconnexion… » en boucle et vidéos coupées.
- **Une seule régie reçoit les vidéos** : la dernière ouverte (champ `rtcHost` dans `comp/{code}`). Les autres gardent le classement, le chrono et les positions sans vidéo, avec dans le tiroir « Vidéos sur une autre régie » et le bouton **« Prendre la vidéo ici »**. Le tiroir de la régie active affiche « ● Vidéos reçues sur cette régie ». Même règle pour le téléphone caméra.
- **Côté équipe** : une demande de reconnexion plus ancienne que la dernière connexion est ignorée, et la toute première demande n'était pas prise en compte (corrigé). Relance automatique plus patiente : après 6 s de coupure (avant 3 s), ou 15 s sans réponse (avant 12 s).
- Testé en local : régie A + équipe connectée, ouverture d'une régie B → B reçoit l'écran et la caméra après une seule reconnexion, A les lâche, puis plus aucune reconnexion pendant 15 s.
- Si ça boucle encore avec une seule régie, c'est le réseau (Wi-Fi d'école qui bloque le pair à pair) : partage de connexion d'un téléphone pour tous les appareils, ou serveur TURN à ajouter.

## Week-end EDB · page de réservation (`/weekend/`)

- **Nouvelle page** `site-github/weekend/index.html` (+ photos dans `site-github/weekend/img/`), en ligne sur `…/paper-tape/weekend/`. Page autonome, elle ne touche pas au terminal Paper Tape.
- **Côté élèves** : photos de la grange, programme, compte à rebours jusqu'à la clôture, places restantes en direct, deux formules : **40 € + parrainage Crédit Agricole** (10 places max, engagements à cocher : majeur et pas déjà client du Crédit Agricole d'Aquitaine, ouvrir le compte avec le lien EDB et reverser les 80 €, complément de 130 € si le parrainage n'aboutit pas) ou **170 € classique**. Après envoi : montant, titulaire, IBAN, libellé « WE EDB NOM », date limite. Quand les places sont prises, le formulaire passe en liste d'attente.
- **Admin** : `…/weekend/#admin` (lien « Admin » en bas de page), connexion avec un compte admin Paper Tape (Google ou e-mail). Tableau de toutes les demandes (nom, contact, promo, membre EDB, formule, montant dû, statut, payé, lien de parrainage envoyé, compte ouvert, 80 € reçus, note, suppression), compteurs (demandes, places restantes, payés, encaissé, parrainages), réglages (titulaire, IBAN, lien de parrainage, places, clôture), export CSV et copie des e-mails des élèves en formule parrainage.
- **Firestore** : collections `weekend` (une demande par document) et `weekendConfig/main` (réglages publics + compteurs). Règles ajoutées dans `firestore.rules` : création contrôlée champ par champ pour tout le monde, lecture et modification réservées aux admins, le formulaire ne peut qu'ajouter 1 aux compteurs. **À déployer** : `firebase deploy --only firestore:rules`, puis ouvrir l'admin et cliquer « Enregistrer » une fois pour créer les réglages (sinon le compteur de places ne s'incrémente pas).
- L'IBAN n'est pas écrit dans le code : il se colle dans l'admin.
- **Mise à jour (page week-end)** : calendrier du parrainage précisé partout (formule, case d'engagement, écran de confirmation, FAQ) : paiement avant la clôture, lien envoyé le **23 décembre à 17 h**, une semaine pour ouvrir le compte (jusqu'au **30 décembre à 17 h**). Emplacement prévu pour le logo du Crédit Agricole dans la formule parrainage : déposer le fichier officiel sous `site-github/weekend/img/logo-credit-agricole.png` (tant qu'il n'y est pas, rien ne s'affiche).
- **Correctif mise en ligne (page week-end)** : la page est désormais un seul fichier à la racine, `weekend.html` (adresse `…/paper-tape/weekend.html`), avec les photos à la racine (`grange-nuit.jpg`, `salle.jpg`, `billard.jpg`, `chambre.jpg`, `piscine.jpg`) et le logo éventuel en `logo-credit-agricole.png`. Plus de sous-dossier à envoyer. Admin : `…/paper-tape/weekend.html#admin`.
