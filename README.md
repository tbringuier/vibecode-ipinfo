# ipinfo

Tout sur une IP en une commande : lieu, opérateur, routage BGP, registre, réputation, chemin depuis cette machine.

```sh
install -Dm755 ipinfo ~/.local/bin/ipinfo
```

```sh
ipinfo                      # votre IP, v4 et v6
ipinfo --exitnode           # celle de l'exit node Tailscale
ipinfo 8.8.8.8              # une IP
ipinfo 195.154.137.93/24    # une IP avec son masque
ipinfo dns.google           # un nom d'hôte
ipinfo -4 | -6              # une seule famille
ipinfo -j                   # JSON
```

Requiert `python3`, `curl`, `getent`, `dig`, `ip` et `ping`. Facultatif : `tailscale`, et le module `localisation` de
[whereami](https://github.com/tbringuier/vibecode-whereami) pour trouver votre IP réelle hors exit node.

Sources sans clé ni compte : RIPEstat, PeeringDB, listes noires DNS, liste des sorties Tor (gardée une heure en cache).
Une adresse privée ne quitte pas la machine.
