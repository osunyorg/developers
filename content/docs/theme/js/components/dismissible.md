---
title: Dismissible
---

Composant javascript qui affiche un encart (alerte, bandeau, message...) que le visiteur peut fermer via un bouton. L'état de fermeture est mémorisé côté navigateur : l'encart ne réapparaît pas tant que la durée d'expiration n'est pas écoulée ou la session terminée.

`Dismissible` hérite de `window.osuny.Popup`.

## Utilisation

### Markup HTML

```html
<div class="alert dismissible"
     data-dismissible-id="{{ .id }}"
     data-dismissible-expiration="24"
     data-dismissible-use-session="true"
     aria-hidden="true">
    <!-- contenu -->
    <button class="close" type="button" aria-expanded="false">Fermer</button>
</div>
```

Points importants :

- L'élément doit porter la classe `dismissible` (sélecteur utilisé pour l'enregistrement du composant).
- Il doit contenir un élément `.close` : c'est le bouton de fermeture. Sans lui, l'initialisation échoue.
- `aria-hidden="true"` est présent par défaut dans le HTML : l'encart n'est révélé par le script que s'il n'a pas été fermé précédemment (voir [Fonctionnement](#fonctionnement)).

### Attributs d'options

| Attribut | Obligatoire | Défaut | Description |
| --- | --- | --- | --- |
| `data-dismissible-id` | Oui | – | Identifiant unique de l'encart. Sert à construire la clé de stockage. Deux encarts avec le même id partagent leur état de fermeture. |
| `data-dismissible-expiration` | Non | `24` | Durée, **en heures**, pendant laquelle l'encart reste masqué après fermeture. |
| `data-dismissible-use-session` | Non | `false` | Si la valeur est exactement `"true"`, l'état est stocké dans `sessionStorage` (perdu à la fermeture de l'onglet). Sinon, `localStorage` (persistant). |

## Fonctionnement

1. À l'instanciation, le composant lit ses attributs et choisit le stockage (`sessionStorage` ou `localStorage`).
2. La clé de stockage est `osuny-popup-dismissed:<id>`.
3. Le composant vérifie si l'encart a été fermé récemment :
   - **oui** → `close()` : `aria-hidden="true"` est posé ;
   - **non** → `open()` : `aria-hidden` est retiré et `aria-expanded="true"` est posé sur le bouton `.close`.
4. Au clic sur `.close`, l'horodatage courant (en millisecondes) est enregistré sous la clé, puis l'encart est fermé.
5. Lors des visites suivantes, l'encart reste masqué tant que `maintenant - horodatage <= durée d'expiration`. Passé ce délai, il réapparaît.

> Si le stockage est indisponible (navigation privée stricte ou stockage bloqué), les erreurs sont ignorées : l'encart se ferme pour la page courante mais réapparaîtra au prochain chargement.

## Instanciation

Le composant est enregistré automatiquement via `window.osuny.page.registerComponent` (nom `dismissible`, sélecteur `.dismissible`). Il n'y a normalement pas besoin de l'instancier à la main.

```javascript
new window.osuny.Dismissible(element);
```

### Propriétés d'instance

| Propriété | Description |
| --- | --- |
| `element` | Élément DOM racine (défini par `Popup`). |
| `shouldUseSession` | `true` si `data-dismissible-use-session="true"`. |
| `storage` | `window.sessionStorage` ou `window.localStorage`. |
| `expirationDuration` | Durée d'expiration en millisecondes. |
| `storageKey` | Clé de stockage (`osuny-popup-dismissed:<id>`). |
| `closeButton` | Élément `.close` de l'encart. |

### Méthodes

| Méthode | Description |
| --- | --- |
| `open()` | Affiche l'encart (retire `aria-hidden`, `aria-expanded="true"` sur le bouton). |
| `close()` | Masque l'encart (`aria-hidden="true"`). |
| `isDismissed()` | Retourne `true` si l'encart a été fermé et n'a pas expiré. Retourne `false` en cas d'erreur de stockage. |
| `isExpired()` | Retourne `true` si l'encart a été fermé et que le délai **n'est pas** écoulé (voir remarque ci-dessous). |
| `onClickCloseButton()` | Enregistre l'horodatage de fermeture puis appelle `close()`. |

Méthodes internes (préfixées par `_`) : `_init()` (démarrage) et `_listen()` (écouteur de clic sur `.close`).

> **Remarque sur le nommage** : malgré son nom, `isExpired()` retourne `true` quand la fermeture est **encore valide** (`!isExpired` en interne) et `false` quand rien n'est stocké ou quand le délai est dépassé. Elle est utilisée telle quelle par `isDismissed()`.

## Exemples

Encart masqué 7 jours après fermeture, mémorisé entre les sessions :

```html
<div class="alert alert--info dismissible"
     data-dismissible-id="newsletter-2026"
     data-dismissible-expiration="168"
     aria-hidden="true">
    …
    <button class="close" type="button">Fermer</button>
</div>
```

Encart masqué uniquement pour la durée de l'onglet :

```html
<div class="alert alert--warning dismissible"
     data-dismissible-id="maintenance"
     data-dismissible-use-session="true"
     aria-hidden="true">
    …
    <button class="close" type="button">Fermer</button>
</div>
```

### Exemple d'usage

Sur le site de la Gaîté Lyrique, ce composant est utilisé pour afficher une exposition mise en avant : 

![](images/dismissible-gl-exemple.png)


```html
<div class="block block-custom-exhibitions--highlight popup dismissible"
      data-dismissible-id="{{ $id }}"
      data-dismissible-expiration="4"
      aria-hidden="true">
      …
</div>
```

https://github.com/osunyorg/gaitelyrique-www/blob/main/layouts/_partials/custom/blocks/exhibitions--highlight/exhibition.html

