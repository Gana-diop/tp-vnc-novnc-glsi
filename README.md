# TP VNC et noVNC

Projet universitaire de **Licence 3 GLSI** : accès à distance au bureau d'une machine Ubuntu, d'abord avec un client VNC natif, puis depuis un navigateur Web avec noVNC.

## Environnement

| Élément | Valeur |
|---|---|
| Poste client | MacBook Air M1, macOS 26.6.2 |
| Serveur | Machine virtuelle Ubuntu 26.04.1 ARM64 (UTM) |
| Utilisateur Ubuntu | `ganadiop` |
| Adresse IP de la VM | `192.168.64.2` |
| Interface réseau | `enp0s1` |
| Environnement graphique distant | XFCE |
| Serveur VNC | TigerVNC, display `:2` |
| Port SSH | `22` |
| Port VNC | `5902` |
| Port noVNC | `6080` |
| Client natif | TigerVNC Viewer (macOS) |
| Client Web | Safari |
| Proxy WebSocket | Websockify |

## Sommaire

| Partie | Documents |
|---|---|
| 1. VNC | [Documentation](01-VNC/README.md) · [Commandes](01-VNC/commandes.md) |
| 2. noVNC | [Documentation](02-noVNC/README.md) · [Commandes](02-noVNC/commandes.md) · [Questions de réflexion](02-noVNC/reflexion.md) |

## Organisation

```text
TP-VNC/
├── README.md
├── 01-VNC/
│   ├── README.md
│   ├── commandes.md
│   └── captures/
└── 02-noVNC/
    ├── README.md
    ├── commandes.md
    ├── reflexion.md
    └── captures/
```

## Captures d'écran

Les images sont à déposer dans le dossier `captures/` de chaque partie. Chaque README indique leur emplacement et le nom prévu.

## Sécurité

Aucun mot de passe ne figure dans ce dépôt. Avant de publier une capture, vérifier qu'elle ne montre aucune information sensible.
