# 🐧 Linux Systems & Terminal Operations: Dalla Base al Medio Livello

Manuale di riferimento tecnico e operativo completo per l'amministrazione dei sistemi Linux (Ubuntu/Debian). Questo documento è strutturato come una guida progressiva: parte dai comandi e concetti fondamentali fino a raggiungere argomenti di livello medio come l'ispezione hardware, la gestione delle partizioni, i permessi avanzati, le redirezioni di I/O, i servizi systemd e lo scripting Bash.

---

## 📑 Indice dei Contenuti
1. [Introduzione e Filosofia del Terminale](#1-introduzione-e-filosofia-del-terminale)
2. [Navigazione e Struttura del File System (FHS)](#2-navigazione-e-struttura-del-file-system-fhs)
3. [Gestione dei File e delle Directory](#3-gestione-dei-file-e-delle-directory)
4. [Gestione dei Processi e Monitoraggio Risorse](#4-gestione-dei-processi-e-monitoraggio-risorse)
5. [Identificazione Hardware e Periferiche (CLI)](#5-identificazione-hardware-e-periferiche-cli)
6. [Gestione Dischi, Partizioni e Mount (`lsblk`, `df`)](#6-gestione-dischi-partizioni-e-mount-lsblk-df)
7. [Gestione dei Dischi Non Allocati e Formattazione](#7-gestione-dei-dischi-non-allocati-e-formattazione)
8. [Utilizzo di GParted (Interfaccia Grafica)](#8-utilizzo-di-gparted-interfaccia-grafica)
9. [Permessi del File System, Utenti e Gruppi (`chmod`, `chown`)](#9-permessi-del-file-system-utenti-e-gruppi-chmod-chown)
10. [Redirezione dell'I/O, Pipe e Manipolazione Testo (`grep`, `sed`, `awk`)](#10-redirezione-delli-o-pipe-e-manipolazione-testo-grep-sed-awk)
11. [Gestione Pacchetti, Repository e Servizi Systemd (`apt`, `systemctl`)](#11-gestione-pacchetti-repository-e-servizi-systemd-apt-systemctl)
12. [Scripting in Bash (Automazione e Logica)](#12-scripting-in-bash-automazione-e-logica)

---

## 1. Introduzione e Filosofia del Terminale

Il terminale è la finestra testuale in cui lavora la shell (di solito Bash): è la shell a interpretare i comandi e a chiedere al kernel di eseguirli. A differenza delle interfacce grafiche (GUI), la CLI offre un controllo deterministico, leggero e scriptabile su ogni aspetto della macchina.

* **Privilegi di Amministratore (`sudo`)**: Molti comandi di configurazione e gestione hardware richiedono i poteri dell'utente radice (*root*). Il prefisso `sudo` (SuperUser DO) eleva temporaneamente i permessi per la singola operazione.
* **Autocompletamento e Cronologia**: Utilizza il tasto `Tab` per completare automaticamente percorsi e comandi, e le frecce `Su`/`Giù` per scorrere i comandi precedenti.

---

## 2. Navigazione e Struttura del File System (FHS)

La gerarchia delle directory in Linux segue lo standard FHS (*Filesystem Hierarchy Standard*):

* `/`: La directory radice (*Root*) che contiene l'intero albero del file system.
* `/boot`: File necessari per l'avvio del sistema, inclusi il kernel Linux e la partizione EFI (`/boot/efi`).
* `/home`: Contiene le cartelle personali degli utenti normali (es. `/home/antonio`). Gli utenti di sistema di solito non hanno una home qui.
* `/etc`: File di configurazione di sistema globali e degli applicativi installati.
* `/var`: File di dati variabili, inclusi i log di sistema (`/var/log`), le code di stampa (`/var/spool`) e la cache dei pacchetti (`/var/cache`).
* `/mnt` o `/media`: Punti di mount temporanei o automatici per dischi secondari, partizioni esterne e chiavette USB.
* `/dev`: File speciali di dispositivo (*Device Files*) che rappresentano l'hardware di sistema (es. `/dev/sda`, `/dev/null`).

### Comandi Fondamentali di Navigazione
* **`pwd`**: Print Working Directory — Mostra il percorso assoluto della cartella in cui ti trovi.
* **`ls -la`**: Elenca tutti i file e le cartelle (inclusi i file nascosti che iniziano con `.`) mostrando permessi, proprietario e dimensioni.
* **`cd /percorso`**: Sposta la sessione corrente nella directory specificata (`cd ..` per salire di un livello, `cd ~` per tornare alla Home).

---

## 3. Gestione dei File e delle Directory

* **Creazione e Copia**:
  * `mkdir -p cartella/sottocartella`: Crea una directory (e i relativi rami intermedi mancanti).
  * `touch file.txt`: Crea un file vuoto o aggiorna il marcatore temporale di un file esistente.
  * `cp file.txt copia.txt`: Copia un file. Usare `cp -r` per copiare ricorsivamente l'intero contenuto di una cartella.
* **Spostamento e Rinomina**:
  * `mv vecchio_nome.txt nuovo_nome.txt`: Rinomina oppure sposta file e cartelle in altre destinazioni.
* **Eliminazione**:
  * `rm file.txt`: Rimuove un file in modo definitivo.
  * `rm -rf cartella/`: Rimuove ricorsivamente e forzatamente una directory intera con tutto il suo contenuto (*operazione irreversibile*).

---

## 4. Gestione dei Processi e Monitoraggio Risorse

* **`top` / `htop`**: Monitoraggio visivo e interattivo in tempo reale dell'utilizzo di CPU, memoria RAM, spazio di Swap e lista dei processi attivi.
* **`ps aux`**: Elenco esaustivo e statico di tutti i processi in esecuzione nel sistema (dettagliando PID, %CPU, %MEM e comando di avvio).
* **`kill <PID>` / `killall <nome>`**: Invio di segnali di terminazione ai processi:
  * `kill -15 <PID>` (SIGTERM): Chiusura controllata ed elegante del processo.
  * `kill -9 <PID>` (SIGKILL): Chiusura forzata e immediata (utile per processi bloccati).
* **`df -h`**: Visualizzazione dello spazio disponibile e occupato sui file system montati (in formato leggibile `human-readable` GB/MB).
* **`free -h`**: Controllo istantaneo dello stato di occupazione della memoria RAM e dello spazio di Swap.

---

## 5. Identificazione Hardware e Periferiche (CLI)

Comandi rapidi da terminale per identificare, diagnosticare e verificare l'hardware collegato:

* **`lsusb`**: Elenca le periferiche collegate alle porte USB (chiavette, mouse, tastiere, webcam). Usare `lsusb -t` per visualizzare la struttura ad albero dei bus USB e la relativa velocità di trasferimento.
* **`lspci`**: Mostra l'hardware interno collegato direttamente ai bus PCI/PCIe (schede video, schede di rete Wi-Fi/Ethernet, controller di archiviazione).
  * *Esempio filtro scheda video:* `lspci | grep -i vga`
* **`lsblk`**: Elenca tutti i dispositivi a blocchi (`sda`, `sdb`, `sdc`) mostrando le relative partizioni, le dimensioni e gli eventuali punti di mount attivi.
* **`lshw`**: Genera un report hardware dettagliato di tutta la macchina.
  * *Esempio visualizzazione sintetica:* `sudo lshw -short`

---

## 6. Gestione Dischi, Partizioni e Mount (`lsblk`, `df`)

* **Analisi della struttura dei blocchi**: Tramite il comando `lsblk` è possibile distinguere facilmente l'unità principale del sistema (es. `sda` con la partizione EFI `/boot/efi` e la partizione root `/`) dalle unità secondarie o esterne inserite (`sdb`, `sdc`).
* **Montaggio e Smontaggio Manuale (`mount` / `umount`)**:
  * 1. Creare la directory che farà da punto di accesso: `sudo mkdir -p /mnt/mia_chiavetta`
  * 2. Montare la partizione specifica: `sudo mount /dev/sdc1 /mnt/mia_chiavetta`
  * 3. Smontare in sicurezza prima di scollegare il dispositivo: `sudo umount /mnt/mia_chiavetta`

---

## 7. Gestione dei Dischi Non Allocati e Formattazione

Quando un disco o una chiavetta USB (es. `/dev/sdc`) presenta spazio **"non allocato"**, significa che non possiede una tabella delle partizioni attiva o che la memoria non è formattata con un file system leggibile.

> ⚠️ **Attenzione:** partizionare e formattare cancella i dati presenti. Prima di iniziare verifica con `lsblk` di aver individuato il disco giusto e smonta le sue partizioni con `umount` se sono montate.

### Procedura Completa da Terminale (CLI)

1. **Inizializzare la tabella delle partizioni (GPT)**:
   ```bash
   sudo parted /dev/sdX mklabel gpt
   ```
   *(Sostituire `sdX` con la lettera corretta del disco identificato con `lsblk`).*

2. **Creare la partizione primaria occupando il 100% dello spazio**:
   ```bash
   sudo parted /dev/sdX mkpart primary ext4 0% 100%
   ```

3. **Formattare la nuova partizione**:
   * Per uso esclusivo su sistemi Linux (`ext4`):
     ```bash
     sudo mkfs.ext4 /dev/sdX1
     ```
   * Per compatibilità universale con Windows e macOS (`exFAT`, richiede il pacchetto `exfatprogs`):
     ```bash
     sudo mkfs.exfat /dev/sdX1
     ```

---

## 8. Utilizzo di GParted (Interfaccia Grafica)

GParted è l'editor di partizioni grafico standard per ambienti Linux.

1. **Installazione**:
   ```bash
   sudo apt update && sudo apt install gparted -y
   ```
2. **Avvio con privilegi amministrativi**:
   ```bash
   sudo gparted
   ```
3. **Procedura operativa**:
   * Selezionare con massima attenzione il disco di destinazione dal menu a tendina nell'angolo in alto a destra (es. `/dev/sdc`).
   * Creare una tabella partizioni se assente: **Dispositivo > Crea tabella partizioni...** (selezionare `gpt` o `msdos`).
   * Fare clic con il tasto destro sullo spazio grigio/arancione *non allocato* -> **Nuova** -> Impostare la dimensione e il File System voluto (`ext4`, `ntfs`, `exfat`) -> fare clic su **Aggiungi**.
   * Confermare ed eseguire la modifica cliccando sull'icona della **spunta verde (✓)** (*Applica tutte le operazioni*).

---

## 9. Permessi del File System, Utenti e Gruppi (`chmod`, `chown`)

Ogni file e cartella in Linux è associato a tre categorie di utenti:
* **u** (User): Il proprietario del file.
* **g** (Group): Il gruppo assegnato al file.
* **o** (Others): Tutti gli altri utenti del sistema.

### Struttura della Stringa dei Permessi (`ls -l`)
Visualizzando un file con `ls -l` compare una stringa di 10 caratteri (es. `-rwxr-xr--`):
* `r` (Read = valore 4): Permesso di leggere il file o elencare i file in una cartella.
* `w` (Write = valore 2): Permesso di modificare/salvare il file o creare/eliminare file in una cartella.
* `x` (Execute = valore 1): Permesso di eseguire uno script/binario o di accedere a una cartella (`cd`).

### Modifica dei Permessi (`chmod`)
* **Sintassi Ottale (Numerica)**:
  * `chmod 755 script.sh` -> Proprietario: `rwx` (4+2+1=7), Gruppo: `r-x` (4+1=5), Altri: `r-x` (5).
  * `chmod 644 dati.txt` -> Proprietario: `rw-` (6), Gruppo: `r--` (4), Altri: `r--` (4).
  * `chmod 700 privato.sh` -> Accesso completo ed esclusivo solo al proprietario.
* **Sintassi Simbolica**:
  * `chmod +x script.sh`: Aggiunge il permesso di esecuzione (a proprietario, gruppo e altri, salvo i bit bloccati dalla `umask`). Per darlo solo a te: `chmod u+x script.sh`.
  * `chmod u+w,g-w documento.txt`: Aggiunge la scrittura al proprietario e la rimuove al gruppo.

### Modifica del Proprietario e del Gruppo (`chown`)
* Cambiare il proprietario di un file: `sudo chown nuovo_utente file.txt`
* Cambiare proprietario e gruppo simultaneamente: `sudo chown nuovo_utente:nuovo_gruppo file.txt`
* Applicare le modifiche in modo ricorsivo su una cartella intera: `sudo chown -R utente:gruppo /var/www/html`

---

## 10. Redirezione dell'I/O, Pipe e Manipolazione Testo (`grep`, `sed`, `awk`)

In Linux, tutti i comandi operano con tre flussi dati standard:
* **`stdin` (0)**: Standard Input (tastiera o dati in entrata).
* **`stdout` (1)**: Standard Output (schermo o testo generato).
* **`stderr` (2)**: Standard Error (messaggi di errore generati dal comando).

### Redirezione dei Flussi (`>`, `>>`, `2>`)
* **`>` (Sovrascrittura)**: Invia l'output standard a un file salvandolo da capo.
  ```bash
  ls -la > elenco_file.txt
  ```
* **`>>` (Append / Aggiunta)**: Accoda l'output in fondo a un file esistente senza sovrascriverlo.
  ```bash
  echo "[$(date)] Test completato" >> log_sistema.log
  ```
* **`2>` (Redirezione degli Errori)**: Scarta o reindirizza solo i messaggi di errore (es. inviandoli al dispositivo nullo `/dev/null` per pulire lo schermo):
  ```bash
  find / -name "config.py" 2> /dev/null
  ```

### Le Pipe (`|`)
Il carattere Pipe (`|`) prende l'output generato dal comando di sinistra e lo invia direttamente come input al comando di destra:
```bash
ps aux | grep steam
```

### Strumenti Nativi per la Manipolazione di Testo
* **`grep` (Ricerca di Stringhe)**:
  * Ricerca ignorando maiuscole/minuscole: `grep -i "error" /var/log/syslog`
  * Contare il numero di righe corrispondenti (righe, non occorrenze): `grep -c "FAILED" /var/log/auth.log`
* **`awk` (Estrazione e Selezione Colonne)**:
  * Estrae e stampa solo colonne specifiche dell'output (es. 1ª e 4ª colonna di `lsblk`):
    ```bash
    lsblk | awk '{print $1, $4}'
    ```
* **`sed` (Stream Editor / Sostituzione Testo)**:
  * Sostituisce una parola con un'altra direttamente all'interno di un file (es. rimpiazzare "DEBUG" con "INFO"):
    ```bash
    sed -i 's/DEBUG/INFO/g' impostazioni.conf
    ```

---

## 11. Gestione Pacchetti, Repository e Servizi Systemd (`apt`, `systemctl`)

### Gestione dei Pacchetti Software (`apt`)
Sui sistemi Ubuntu/Debian, l'Advanced Package Tool (`apt`) gestisce l'installazione e la manutenzione del software dai repository di rete.

* Aggiornare l'indice locale dei pacchetti disponibili: `sudo apt update`
* Aggiornare tutti i software installati all'ultima versione: `sudo apt upgrade -y`
* Installare un nuovo programma: `sudo apt install nome_pacchetto -y`
* Rimuovere un programma (mantenendo i file di configurazione): `sudo apt remove nome_pacchetto`
* Rimuovere un programma cancellando anche tutte le sue configurazioni: `sudo apt purge nome_pacchetto`
* Rimuovere le dipendenze rimaste orfane: `sudo apt autoremove`. Per svuotare anche la cache dei pacchetti scaricati: `sudo apt clean`

### Gestione dei Servizi di Sistema (`systemctl`)
**Systemd** è il gestore di sistema ed è responsabile dell'avvio e del controllo dei demoni/servizi in background.

* **Verificare lo stato di un servizio**:
  ```bash
  systemctl status nome_servizio
  ```
  *(Es. `systemctl status ssh` per verificare l'accesso SSH).*
* **Avviare, Arrestare e Riavviare un servizio**:
  ```bash
  sudo systemctl start nome_servizio
  sudo systemctl stop nome_servizio
  sudo systemctl restart nome_servizio
  ```
* **Gestire l'avvio automatico al boot del computer**:
  * Abilitare all'avvio: `sudo systemctl enable nome_servizio` (con `--now` lo avvia anche subito)
  * Disabilitare all'avvio: `sudo systemctl disable nome_servizio`

---

## 12. Scripting in Bash (Automazione e Logica)

Lo scripting in Bash consente di combinare comandi sequenziali per automatizzare operazioni ripetitive di sistema.

### Struttura Base e Permessi
Ogni script Bash deve iniziare con la dichiarazione dell'interprete (*Shebang*) `#!/bin/bash` e possedere i permessi di esecuzione:
```bash
chmod +x mio_script.sh
./mio_script.sh
```

### Esempio Integrato di Script Bash
Il seguente script combina lettura dell'input, verifica dei permessi di root, condizioni `if/else` e cicli `for`:

```bash
#!/bin/bash

# 1. Verifica che lo script sia eseguito con sudo/root
if [ "$EUID" -ne 0 ]; then
  echo "[-] Errore: Eseguire lo script con i privilegi di root (sudo)."
  exit 1
fi

echo "[+] Privilegi di amministratore confermati."
echo "----------------------------------------------"

# 2. Input utente e variabili
read -r -p "Inserisci il prefisso per i file di log da analizzare: " prefix

# 3. Ciclo for di elaborazione
echo "Fase di controllo nella cartella corrente..."
for file in *"${prefix}"*.log; do
  # Se non trova file corrispondenti, evita l'errore del ciclo
  [ -e "$file" ] || continue
  
  echo "--> Analisi in corso sul file: $file"
  # Conteggio delle righe di errore
  error_count=$(grep -c -i "error" "$file")
  echo "    Totale errori trovati: $error_count"
done

echo "----------------------------------------------"
echo "[OK] Analisi completata con successo."
```

---

## 13. Ripasso Rapido: Log, Rete ed Errori da Evitare

Comandi che tornano sempre nel lavoro quotidiano e ai colloqui:

* **Log di sistema**: `journalctl -xe` (ultimi eventi con dettagli), `journalctl -u ssh -f` (log di un servizio in tempo reale), `journalctl -b` (log dell'avvio corrente).
* **Rete**: `ip a` (indirizzi delle interfacce), `ip route` (gateway), `ss -tulpn` (porte in ascolto e processi), `ping -c 4 8.8.8.8` (connettività), `dig nome.dominio` (risoluzione DNS).
* **Spazio e file grandi**: `df -h` per i file system, `du -sh cartella/` per il peso di una cartella, `find /percorso -type f -size +100M` per trovare i file grossi.
* **Accesso remoto**: `ssh utente@host` per collegarsi, `scp file utente@host:/percorso/` per copiare file in sicurezza.

Errori comuni da non fare:
* Dare `chmod 777` a tutto "per farlo funzionare": apri il file a chiunque. Meglio capire quale permesso manca davvero.
* Usare `kill -9` come prima mossa: prova prima `kill <PID>` (SIGTERM) e lascia al processo il tempo di chiudersi bene.
* Lanciare `rm -rf` senza ricontrollare il percorso: non c'è cestino, la cancellazione è definitiva.
* Modificare file di configurazione senza una copia di backup (`cp file.conf file.conf.bak`).
