# 🐧 Linux Systems & Terminal Operations: Dalla Base al Medio Livello

Manuale di riferimento tecnico e operativo per l'amministrazione dei sistemi Linux (Ubuntu/Debian). Questa guida copre l'intero percorso dai comandi fondamentali fino ai concetti avanzati di gestione delle periferiche, permessi, manipolazione dei flussi di dati, scripting e servizi di sistema.

---

## 📑 Indice dei Contenuti
1. [Introduzione e Filosofia del Terminale](#1-introduzione-e-filosofia-del-terminale)
2. [Navigazione e Struttura del File System (FHS)](#2-navigazione-e-struttura-del-file-system-fhs)
3. [Gestione dei File e delle Directory](#3-gestione-dei-file-e-delle-directory)
4. [Gestione dei Processi e Monitoraggio Risorse](#4-gestione-dei-processi-e-monitoraggio-risorse)
5. [Identificazione Hardware e Periferiche (CLI)](#5-identificazione-hardware-e-periferiche-cli)
6. [Gestione Dischi, Partizioni e Mount (`lsblk`, `df`)](#6-gestione-dischi-partizioni-e-mount-lsblk-df)
7. [Gestione dei Dischi Non Allocati e Formattazione](#7-gestione-dischi-non-allocati-e-formattazione)
8. [Utilizzo di GParted (Interfaccia Grafica)](#8-utilizzo-di-gparted-interfaccia-grafica)
9. [Permessi del File System, Utenti e Gruppi (`chmod`, `chown`)](#9-permessi-del-file-system-utenti-e-gruppi-chmod-chown)
10. [Redirezione dell'I/O, Pipe e Manipolazione Testo (`grep`, `sed`, `awk`)](#10-redirezione-delli-o-pipe-e-manipolazione-testo-grep-sed-awk)
11. [Gestione Pacchetti, Repository e Servizi Systemd (`apt`, `systemctl`)](#11-gestione-pacchetti-repository-e-servizi-systemd-apt-systemctl)
12. [Scripting in Bash (Automazione e Logica)](#12-scripting-in-bash-automazione-e-logica)

---

## 1. Introduzione e Filosofia del Terminale

Il terminale Linux (Shell / Bash) è l'interfaccia testuale diretta con il kernel del sistema operativo. A differenza delle interfacce grafiche (GUI), la CLI offre un controllo deterministico, leggero e scriptabile su ogni aspetto della macchina.
* **Privilegi di Amministratore (`sudo`)**: Molti comandi di configurazione richiedono i poteri dell'utente radice (*root*). Il prefisso `sudo` (SuperUser DO) eleva temporaneamente i permessi per la singola operazione.

---

## 2. Navigazione e Struttura del File System (FHS)

La gerarchia delle directory in Linux segue lo standard FHS (*Filesystem Hierarchy Standard*):
* `/`: La directory radice (*Root*) che contiene l'intero albero del file system.
* `/boot`: File per l'avvio del sistema, inclusi il kernel Linux e la partizione EFI (`/boot/efi`).
* `/home`: Contiene le cartelle personali degli utenti (es. `/home/antonio`).
* `/etc`: File di configurazione di sistema globali e degli applicativi installati.
* `/var`: File di dati variabili, inclusi i log di sistema (`/var/log`), le code di stampa e i database temporanei.
* `/mnt` o `/media`: Punti di mount temporanei o automatici per dischi secondari, partizioni esterne e chiavette USB.
* `/dev`: File speciali di dispositivo (*Device Files*) che rappresentano l'hardware di sistema (es. `/dev/sda`, `/dev/null`).

### Comandi di Spostamento
* `pwd`: Mostra la directory corrente in cui ci si trova.
* `ls -la`: Elenca tutti i file (inclusi i nascosti che iniziano con `.`) in formato dettagliato.
* `cd /percorso`: Sposta la directory di lavoro.

---

## 3. Gestione dei File e delle Directory

* **Creazione e Copia**:
  * `mkdir -p cartella/sottocartella`: Crea una directory (e i relativi rami mancanti).
  * `cp file.txt copia.txt`: Copia un file. Per le cartelle usare `cp -r`.
* **Spostamento e Rinomina**:
  * `mv vecchio_nome.txt nuovo_nome.txt`: Rinomina o sposta file e cartelle.
* **Eliminazione**:
  * `rm file.txt`: Rimuove un file.
  * `rm -rf cartella/`: Rimuove ricorsivamente e forzatamente una directory intera (*attenzione: operazione irreversibile*).

---

## 4. Gestione dei Processi e Monitoraggio Risorse

* **`top` / `htop`**: Monitoraggio visivo in tempo reale dell'utilizzo di CPU, memoria RAM, spazio di Swap e lista dei processi attivi.
* **`ps aux`**: Elenco esaustivo di tutti i processi in esecuzione nel sistema (dettagliando PID, %CPU, %MEM e comando di avvio).
* **`kill <PID>` / `killall <nome>`**: Invio di segnali di terminazione ai processi:
  * `kill -15 <PID>` (SIGTERM): Chiusura controllata ed elegante.
  * `kill -9 <PID>` (SIGKILL): Chiusura forzata e immediata del processo bloccato.
* **`df -h`**: Visualizzazione dello spazio disponibile e occupato sui file system montati (in formato `human-readable` GB/MB).
* **`free -h`**: Controllo istantaneo dello stato di occupazione della RAM e della partizione/file di Swap.

---

## 5. Identificazione Hardware e Periferiche (CLI)

Comandi rapidi da terminale per identificare e diagnosticare l'hardware collegato:
* **`lsusb`**: Elenca le periferiche collegate alle porte USB (chiavette, mouse, tastiere, webcam). Con `lsusb -t` mostra la struttura ad albero gerarchica dei bus USB e le relative velocità.
* **`lspci`**: Mostra l'hardware interno collegato direttamente ai bus PCI/PCIe (schede video, schede di rete Wi-Fi/Ethernet, controller di archiviazione). Esempio di filtro: `lspci | grep -i vga`.
* **`lsblk`**: Elenca tutti i dispositivi a blocchi (`sda`, `sdb`, `sdc`) mostrando le relative partizioni, dimensioni e punti di mount attivi.
* **`lshw`**: Genera un report hardware dettagliato. Si consiglia l'uso sintetico con `sudo lshw -short`.

---

## 6. Gestione Dischi, Partizioni e Mount (`lsblk`, `df`)

* **Analisi dei blocchi**: Tramite `lsblk` è possibile distinguere i dischi fisici principali (es. `sda` con partizione di boot `/boot/efi` e partizione root `/`) dalle unità secondarie o esterne (`sdb`, `sdc`).
* **Montaggio Manuale (`mount` / `umount`)**:
  * Creazione del punto di mount: `sudo mkdir -p /mnt/mia_chiavetta`
  * Montaggio della partizione: `sudo mount /dev/sdc1 /mnt/mia_chiavetta`
  * Smontaggio sicuro prima della rimozione: `sudo umount /mnt/mia_chiavetta`

---

## 7. Gestione dei Dischi Non Allocati e Formattazione

Quando un disco o una chiavetta USB (es. `/dev/sdc`) presenta spazio **"non allocato"**, significa che manca di una tabella delle partizioni o di un file system attivo.

### Procedura da Terminale (CLI)
1. **Creare la tabella delle partizioni (GPT)**:
   ```bash
   sudo parted /dev/sdX mklabel gpt
