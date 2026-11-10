# 🐧 Linux Systems & Terminal Operations: Manuale Tecnico Completo

Manuale di riferimento operativo per l'amministrazione di sistema Linux (Ubuntu/Debian), focalizzato sull'uso avanzato del terminale, diagnostica hardware, gestione dei dischi, permessi, flussi di dati e scripting in Bash. Pensato per attività di Help Desk, SysAdmin e supporto tecnico.

---

## 📑 Indice
1. [Navigazione e Struttura del File System](#1-navigazione-e-struttura-del-file-system)
2. [Gestione dei Processi e Monitoraggio Risorse](#2-gestione-dei-processi-e-monitoraggio-risorse)
3. [Identificazione Hardware e Periferiche (CLI)](#3-identificazione-hardware-e-periferiche-cli)
4. [Gestione Dischi, Partizioni e Mount (`lsblk`, `df`)](#4-gestione-dischi-partizioni-e-mount-lsblk-df)
5. [Gestione dei Dischi Non Allocati e Formattazione](#5-gestione-dei-dischi-non-allocati-e-formattazione)
6. [Utilizzo di GParted (Interfaccia Grafica)](#6-utilizzo-di-gparted-interfaccia-grafica)
7. [Scripting in Bash (Fondamenti e Automazione)](#7-scripting-in-bash-fondamenti-e-automazione)
8. [Permessi del File System, Utenti e Gruppi (`chmod`, `chown`)](#8-permessi-del-file-system-utenti-e-gruppi-chmod-chown)
9. [Redirezione dell'I/O, Pipe e Manipolazione Testo (`grep`, `sed`, `awk`)](#9-redirezione-delli-o-pipe-e-manipolazione-testo-grep-sed-awk)
10. [Gestione Pacchetti, Repository e Servizi Systemd (`apt`, `systemctl`)](#10-gestione-pacchetti-repository-e-servizi-systemd-apt-systemctl)

---

## 1. Navigazione e Struttura del File System

La gerarchia delle directory in Linux segue lo standard FHS (*Filesystem Hierarchy Standard*):
* `/`: La directory radice (*Root*) che contiene l'intero albero del file system.
* `/boot`: File per l'avvio del sistema, inclusi il kernel Linux e la partizione EFI (`/boot/efi`).
* `/home`: Contiene le cartelle personali degli utenti (es. `/home/antonio`).
* `/etc`: File di configurazione di sistema globali e degli applicativi installati.
* `/var`: File di dati variabili, inclusi i log di sistema (`/var/log`), le code di stampa e i database temporanei.
* `/mnt` o `/media`: Punti di mount temporanei o automatici per dischi secondari, partizioni esterne e chiavette USB.
* `/dev`: File speciali di dispositivo (*Device Files*) che rappresentano l'hardware di sistema (es. `/dev/sda`, `/dev/null`).

---

## 2. Gestione dei Processi e Monitoraggio Risorse

* **`top` / `htop`**: Monitoraggio visivo in tempo reale dell'utilizzo di CPU, memoria RAM, spazio di Swap e lista dei processi attivi.
* **`ps aux`**: Elenco esaustivo di tutti i processi in esecuzione nel sistema (dettagliando PID, %CPU, %MEM e comando di avvio).
* **`kill <PID>` / `killall <nome>`**: Invio di segnali di terminazione ai processi:
  * `kill -15 <PID>` (SIGTERM): Chiusura controllata ed elegante.
  * `kill -9 <PID>` (SIGKILL): Chiusura forzata e immediata del processo.
* **`df -h`**: Visualizzazione dello spazio disponibile e occupato sui file system montati (in formato `human-readable` GB/MB).
* **`free -h`**: Controllo istantaneo dello stato di occupazione della RAM e della partizione/file di Swap.

---

## 3. Identificazione Hardware e Periferiche (CLI)

Comandi rapidi da terminale per identificare e diagnosticare l'hardware collegato:
* **`lsusb`**: Elenca le periferiche collegate alle porte USB (chiavette, mouse, tastiere, webcam). Con `lsusb -t` mostra la struttura ad albero gerarchica dei bus USB e le relative velocità.
* **`lspci`**: Mostra l'hardware interno collegato direttamente ai bus PCI/PCIe (schede video, schede di rete Wi-Fi/Ethernet, controller di archiviazione). Esempio di filtro: `lspci | grep -i vga`.
* **`lsblk`**: Elenca tutti i dispositivi a blocchi (`sda`, `sdb`, `sdc`) mostrando le relative partizioni, dimensioni e punti di mount attivi.
* **`lshw`**: Genera un report hardware dettagliato. Si consiglia l'uso sintetico con `sudo lshw -short`.

---

## 4. Gestione Dischi, Partizioni e Mount (`lsblk`, `df`)

* **Analisi dei blocchi**: Tramite `lsblk` è possibile distinguere i dischi fisici principali (es. `sda` con partizione di boot `/boot/efi` e partizione root `/`) dalle unità secondarie o esterne (`sdb`, `sdc`).
* **Montaggio Manuale (`mount` / `umount`)**:
  * Creazione del punto di mount: `sudo mkdir -p /mnt/mia_chiavetta`
  * Montaggio della partizione: `sudo mount /dev/sdc1 /mnt/mia_chiavetta`
  * Smontaggio sicuro prima della rimozione: `sudo umount /mnt/mia_chiavetta`

---

## 5. Gestione dei Dischi Non Allocati e Formattazione

Quando un disco o una chiavetta USB (es. `/dev/sdc`) presenta spazio **"non allocato"**, significa che manca di una tabella delle partizioni o di un file system attivo.

### Procedura da Terminale (CLI)
1. **Creare la tabella delle partizioni (GPT)**:
   ```bash
   sudo parted /dev/sdX mklabel gpt
