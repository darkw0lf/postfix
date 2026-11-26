# postfix

Fichiers de configuration et scripts pour une passerelle mail **Postfix** avec filtrage antivirus/antispam via **Amavis** et **SpamAssassin**.

## Contenu

| Fichier | Rôle |
|---|---|
| `amavisd.conf ` | Configuration d'amavisd-new (interface entre Postfix, l'antivirus et SpamAssassin). ⚠️ Le nom du fichier se termine par un espace : renommez-le en `amavisd.conf` avant usage. |
| `sa_rules_update.sh` | Télécharge des jeux de règles SpamAssassin complémentaires (SARE, FVGT, mime_validate) dans `/etc/spamassassin/` puis redémarre Amavis |

## Utilisation

```bash
sudo cp "amavisd.conf " /etc/amavis/amavisd.conf     # adapter le chemin à votre distribution
sudo install -m 755 sa_rules_update.sh /usr/local/sbin/
sudo /usr/local/sbin/sa_rules_update.sh
```

Exemple d'exécution hebdomadaire via cron :

```
0 4 * * 1  root  /usr/local/sbin/sa_rules_update.sh
```

## Remarques

- Les sources de règles utilisées (`rulesemporium.com`, `nospamtoday.com`) ne sont plus maintenues depuis longtemps. Sur un serveur actuel, préférez `sa-update` (canal officiel de SpamAssassin) et, si besoin, des canaux tiers signés.
- Le script utilise la syntaxe `&> /dev/null` alors qu'il est lancé par `/bin/sh` : sur Debian (dash), remplacez par `> /dev/null 2>&1`.
