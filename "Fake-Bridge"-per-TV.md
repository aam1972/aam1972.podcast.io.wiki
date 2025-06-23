Opzione 2: "Fake Bridge" o Bridge di Livello 3 (Proxy ARP + Routing) - Quella che probabilmente ti serve
Questa è la soluzione più comune e praticabile quando non puoi fare un bridge Layer 2 puro tra Wi-Fi ed Ethernet (il che è spesso il caso). Invece di un vero bridge Layer 2, il tuo server agirà da router/gateway tra enp1s0 e wlo1, ma in modo tale che la TV sembri essere sulla stessa rete del Wi-Fi.

Ecco come si fa, usando il concetto di Proxy ARP:

Idea di base:
Il server Debian intercetterà le richieste ARP della TV (che cerca il gateway o altri dispositivi sulla rete 192.168.1.x) e risponderà per loro conto, inoltrando poi il traffico. La TV penserà di parlare direttamente con il router e gli altri dispositivi Wi-Fi.

Passaggi per configurare enp1s0 per la TV con Proxy ARP (mantenendo wlo1 separata):

1. Configura enp1s0 senza un indirizzo IP
Innanzitutto, assicurati che enp1s0 non abbia alcun indirizzo IP assegnato.

Bash

# Identifica la connessione attiva su enp1s0.
# Esempio (se è ancora "Wired connection 1" o simile):
sudo nmcli connection down "Wired connection 1"
sudo nmcli connection delete "Wired connection 1"

# O se non gestita da NetworkManager, assicurati che non abbia IP:
# sudo ip address flush dev enp1s0
Verifica con ip a che enp1s0 sia UP ma senza inet (senza indirizzo IP assegnato).

2. Abilita l'IP Forwarding sul Server Debian
Questo permette al server di inoltrare pacchetti tra le sue interfacce.

Bash

sudo sysctl -w net.ipv4.ip_forward=1
sudo sysctl -w net.ipv6.conf.all.forwarding=1 # Se usi anche IPv6
Per rendere la modifica persistente (dopo un riavvio):
Apri il file /etc/sysctl.conf con un editor:

Bash

sudo nano /etc/sysctl.conf
Aggiungi o decommenta le seguenti righe:

net.ipv4.ip_forward=1
net.ipv6.conf.all.forwarding=1
Salva e chiudi il file.

3. Abilita il Proxy ARP su enp1s0 e wlo1
Il Proxy ARP farà sì che il tuo server risponda alle richieste ARP per indirizzi che non gli appartengono ma che si trovano sull'altra interfaccia.

Bash

sudo sysctl -w net.ipv4.conf.enp1s0.proxy_arp=1
sudo sysctl -w net.ipv4.conf.wlo1.proxy_arp=1
Per rendere la modifica persistente (dopo un riavvio), aggiungi queste righe a /etc/sysctl.conf:

net.ipv4.conf.enp1s0.proxy_arp=1
net.ipv4.conf.wlo1.proxy_arp=1
4. Configura Regole di iptables per l'Inoltro (Masquerading, se necessario)
Normalmente, con Proxy ARP, la NAT non dovrebbe essere strettamente necessaria se la TV ottiene un IP dalla tua rete principale e il tuo router la vede come un client diretto. Tuttavia, per essere sicuri che il traffico vada e venga correttamente, specialmente per Internet, potresti voler aggiungere una regola di NAT (masquerading) da enp1s0 verso wlo1.

Bash

# Per il traffico in uscita dalla TV (verso Internet via wlo1)
sudo iptables -t nat -A POSTROUTING -o wlo1 -j MASQUERADE

# Per inoltrare il traffico dalla TV a Internet e viceversa
sudo iptables -A FORWARD -i enp1s0 -o wlo1 -j ACCEPT
sudo iptables -A FORWARD -i wlo1 -o enp1s0 -m state --state RELATED,ESTABLISHED -j ACCEPT
Per rendere persistenti le regole iptables:
Le regole iptables non persistono al riavvio per impostazione predefinita. Dovrai installare un pacchetto come iptables-persistent:

Bash

sudo apt install iptables-persistent
Durante l'installazione ti verrà chiesto se vuoi salvare le regole IPv4 e IPv6 attuali. Scegli "Yes". Se le hai già configurate prima, puoi salvarle manualmente:

Bash

sudo netfilter-persistent save
5. Configura la TV per Usare DHCP
Assicurati che la tua TV sia configurata per ottenere un indirizzo IP automaticamente tramite DHCP. Il server Debian risponderà alle richieste DHCP della TV e le inoltrerà al tuo router Wi-Fi.

6. Verifica la Connessione della TV
Dopo aver impostato tutto, riavvia la TV e verifica l'indirizzo IP che ha ottenuto. Dovrebbe essere un indirizzo nella rete 192.168.1.x.
