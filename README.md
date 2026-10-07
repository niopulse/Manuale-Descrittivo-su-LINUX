# 🐧 Linux, Bash & KVM: Guida di Riferimento Rapido

Una guida completa e ordinata che raccoglie i concetti chiave, i comandi essenziali, le regole di sintassi, le basi dello scripting in Bash, i fondamenti della virtualizzazione con KVM e una panoramica dettagliata su caratteri speciali, operatori e convenzioni di sintassi.

## 📑 Indice

1. [Linux e Comandi Fondamentali](#1-linux-e-comandi-fondamentali)
2. [Sintassi, Caratteri Speciali e Operatori (Bash/Linux)](#2-sintassi-caratteri-speciali-e-operatori-bashlinux)
3. [Scripting in Bash](#3-scripting-in-bash)
4. [KVM (Kernel-based Virtual Machine)](#4-kvm-kernel-based-virtual-machine)

---

## 1. Linux e Comandi Fondamentali

### 📁 Gestione di File e Directory
* `pwd` — Mostra la directory di lavoro corrente (Print Working Directory).
* `ls -la` — Elenca tutti i file (inclusi i nascosti) con dettagli approfonditi.
* `cd <directory>` — Spostati in una directory specifica.
* `mkdir -p <dir>` — Crea una directory e le eventuali sottodirectory mancanti.
* `cp -r <sorgente> <destinazione>` — Copia ricorsivamente file o directory.
* `mv <vecchio> <nuovo>` — Sposta o rinomina file e directory.
* `rm -rf <percorso>` — Rimuove ricorsivamente e forzatamente *(usare con estrema cautela!)*.

### 🔍 Ricerca e Analisi del Testo
* `find /percorso -name "nomefile"` — Cerca file in base al nome.
* `grep "termine" <file>` — Cerca una stringa di testo all'interno di un file.
* `cat <file>` — Mostra l'intero contenuto di un file.
* `less <file>` — Visualizza file di grandi dimensioni scorrendo pagina per pagina.
* `head -n 20 <file>` / `tail -n 20 <file>` — Mostra le prime o ultime 20 righe di un file (`tail -f` monitora i log in tempo reale).

### 🔒 Gestione dei Permessi e della Proprietà
* `chmod [permessi] <file>` — Modifica i permessi (es. `chmod 755 script.sh`).
  * *Legenda Numerica:* `r` (read = 4), `w` (write = 2), `x` (execute = 1). Somma i valori per i gruppi (es. `7` = 4+2+1).
* `chown <utente>:<gruppo> <file>` — Cambia il proprietario e il gruppo di un file.

### ⚙️ Gestione dei Processi e Sistema
* `ps aux` — Mostra tutti i processi attivi in esecuzione sul sistema.
* `top` / `htop` — Monitoraggio interattivo in tempo reale di CPU, RAM e processi.
* `kill <PID>` / `killall <nome_processo>` — Termina un processo tramite il suo ID o nome.
* `df -h` — Mostra lo spazio disponibile sui dischi in formato leggibile.
* `du -sh <dir>` — Calcola lo spazio occupato da una directory.
* `free -h` — Mostra l'utilizzo della memoria RAM e Swap.

---

## 2. Sintassi, Caratteri Speciali e Operatori (Bash/Linux)

In Linux e Bash, lettere, numeri e simboli speciali assumono significati specifici per la gestione dei flussi, dei pattern e della formattazione.

### 🔣 Segni e Caratteri Speciali (Metacaratteri)
* `#` — Commento: tutto ciò che segue su quella riga viene ignorato dall'interprete (tranne il *shebang* `#!`).
* `$` — Introduzione di variabili (es. `$VAR`) o sostituzione di comandi (`$(comando)`).
* `\` — Carattere di escape: neutralizza il significato speciale del carattere successivo (es. `\$` stampa un dollaro letterale).
* `;` — Separatore di comandi: consente di eseguire più comandi in sequenza sulla stessa riga (es. `cd /tmp ; ls`).
* `&` — Esecuzione in background: posizionato alla fine di un comando, lo esegue in background (es. `sleep 100 &`).
* `&&` — Operatore AND logico: esegue il comando successivo *solo se* il precedente ha avuto successo (uscita `0`).
* `||` — Operatore OR logico: esegue il comando successivo *solo se* il precedente è fallito (uscita diversa da `0`).
* `|` (Pipe) — Reindirizzamento: invia l'output standard del primo comando come input standard del secondo.
* `>` — Reindirizzamento di output: sovrascrive un file con l'output di un comando (`comando > file.txt`).
* `>>` — Reindirizzamento in append: accoda l'output alla fine di un file esistente (`comando >> file.txt`).
* `<` — Reindirizzamento di input: legge l'input da un file anziché dalla tastiera.

### 🔤 Wildcard (Globbing per i nomi di file)
* `*` — Corrisponde a qualsiasi stringa di zero o più caratteri (es. `*.txt` trova tutti i file di testo).
* `?` — Corrisponde a un singolo carattere qualsiasi (es. `file?.txt` trova `file1.txt`, `fileA.txt`, ecc.).
* `[abc]` — Corrisponde a uno qualsiasi dei caratteri racchiusi tra parentesi (es. `file[12].txt` trova `file1.txt` o `file2.txt`).
* `[!abc]` o `[^abc]` — Corrisponde a qualsiasi carattere *tranne* quelli elencati.

### 🔢 Numeri e File Descriptor
* `0` — **Stdin** (Standard Input): il canale di ingresso predefinito (tastiera).
* `1` — **Stdout** (Standard Output): il canale di uscita predefinito per i messaggi corretti.
* `2` — **Stderr** (Standard Error): il canale di uscita dedicato agli errori.
  * *Esempio d'uso avanzato:* `comando > out.txt 2> err.txt` (separa output ed errori in due file differenti).

---

## 3. Scripting in Bash

### 🚀 Struttura di Base
Ogni script Bash inizia con un *shebang* che indica l'interprete da utilizzare:
```bash
#!/bin/bash
# Questo è un commento
echo "Benvenuto nello script!"
```

### 📥 Variabili e Input
Le variabili non richiedono dichiarazione di tipo. **Attenzione a non inserire spazi attorno al segno `=`**.
```bash
NOME="Mario"
echo "Ciao, $NOME"

# Lettura da input utente
read -p "Inserisci la tua età: " ETA
echo "Hai $ETA anni."
```

### 🔀 Condizionali (`if` / `elif` / `else`)
La sintassi delle condizioni si racchiude tra parentesi quadre doppie `[[ ... ]]`.
```bash
if [[ $ETA -ge 18 ]]; then
    echo "Sei maggiorenne."
elif [[ $ETA -eq 17 ]]; then
    echo "Quasi maggiorenne!"
else
    echo "Sei minorenne."
fi
```
* **Operatori numerici:** `-eq` (uguale), `-ne` (diverso), `-gt` (maggiore), `-lt` (minore), `-ge` (maggiore o uguale), `-le` (minore o uguale).
* **Operatori di stringa:** `==` (uguale), `!=` (diverso), `-z` (stringa vuota).

### 🔄 Cicli (`Loops`)
**Ciclo For:**
```bash
for file in *.txt; do
    echo "Elaborando il file: $file"
done

# Ciclo numerico classico
for ((i=1; i<=5; i++)); do
    echo "Numero: $i"
done
```

**Ciclo While:**
```bash
CONT=1
while [[ $CONT -le 3 ]]; do
    echo "Contatore: $CONT"
    ((CONT++))
done
```

### 📦 Funzioni
```bash
saluta() {
    local UTENTE=$1
    echo "Buongiorno, $UTENTE!"
}
saluta "Alice"
```

---

## 4. KVM (Kernel-based Virtual Machine)

KVM trasforma Linux in un hypervisor di tipo 1 (bare-metal) nativo tramite i moduli del kernel.

### 💻 1. Verifica dei Requisiti Hardware
Verifica che la CPU supporti la virtualizzazione hardware (Intel VT-x o AMD-V):
```bash
egrep -c '(vmx|svm)' /proc/cpuinfo
```
*(Se il risultato è maggiore di `0`, il supporto è attivo).*

### 🛠️ 2. Installazione dei Pacchetti Principali (Debian / Ubuntu)
```bash
sudo apt update
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst
sudo systemctl enable --now libvirtd
sudo usermod -aG libvirt,kvm $USER
```

### 🖥️ 3. Gestione delle VM con CLI (`virsh` e `virt-install`)
* **Creare una nuova VM (`virt-install`):**
  ```bash
  sudo virt-install \
    --name vm-test \
    --ram 2048 \
    --vcpus 2 \
    --disk path=/var/lib/libvirt/images/vm-test.qcow2,size=20 \
    --os-variant ubuntu22.04 \
    --network network=default \
    --graphics none \
    --location /percorso/iso/ubuntu.iso \
    --extra-args 'console=ttyS0,115200n8 serial'
  ```
* **Elencare le VM (attive e spente):** `virsh list --all`
* **Avviare una VM:** `virsh start vm-test`
* **Arrestare (spegnimento pulito ACPI):** `virsh shutdown vm-test`
* **Forzare lo spegnimento (brutale):** `virsh destroy vm-test`
* **Eliminare una VM (incluso il disco):** `virsh undefine vm-test --remove-all-storage`
* **Accedere alla console seriale:** `virsh console vm-test`

### 🌐 4. Reti e Storage Pools
* **Elencare le reti virtuali:** `virsh net-list --all`
* **Elencare i pool di storage:** `virsh pool-list --all`
