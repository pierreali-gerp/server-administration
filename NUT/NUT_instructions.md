# Getting to know the basics
In NUT we mainly distinguish two kinds of systems, as defined in the official documentation:

* **_Primary_ systems** are those with direct connection to an UPS (such as via serial or USB cable). Primary systems run the NUT driver and `upsd` server locally and can manage the device, and it would often tell the UPS to completely power itself off as a step in power-race avoidance. This system will shutdown last, allowing the secondary systems time to shutdown first. Tipically, there's only one primary system for each UPS you want to monitor and manage.
* **_Secondary_ systems** typically monitor the power environment state through the `upsd` processes running on the remote (often "primary") systems and do not directly interact with an UPS (no local NUT drivers are running on the secondary systems). As such, secondaries typically shut down as soon as there is a sufficiently long power outage, or a low-battery alert from the UPS, or a loss of connection to the primary while the power was last known to be missing.

# PRIMARY system configuration

## 1. NUT installation and UPS connection check

### Install NUT
All examples below assume the primary system features an Ubuntu (or Debian) OS, but NUT is straightly available from the official repositories of many Linux distributions.
```bash
sudo apt install nut nut-monitor nut-cgi
```
The `nut-monitor` and `nut-cgi` packages provide UPS graphical and web monitoring interfaces, respectively.

### Try scanning for compatible devices

```bash
sudo nut-scanner
```

**If the program blames about missing drivers**, install the ones you need (e.g., for `libusb-1.0` drivers, we need the _dev_ package on Ubuntu):
apt search libusb-1.0
sudo apt install libusb-1.0-0-dev

**Then, retry scanning with `nut-scanner`**, which should now work and detect your USB-connected UPS.

## 2. UPS connection configuration

### Establishing communication via the UPS's driver
If the UPS is detected, proceed by creating a `ups.conf` file, as indicated [here](https://networkupstools.org/docs/user-manual.chunked/Configuration_notes.html#6-2-basic-configuration). The configuration file should be created in the base path of NUT. In Ubuntu, that should be in `/etc/nut`:
```bash
cd /etc/nut
sudo vim ups.conf
```

Modifichiamo il file aggiungendo queste righe nella sezione iniziale:
```ini
[mydevice]
        driver = mydriver
        port = /dev/ttyS1
        desc = "Workstation"
```

**Note:**
* Sostituiamo `[mydevice]` con un nome a nostra scelta per l'UPS; in `driver` inseriamo il nome del driver individuato con `nut-scanner` in precedenza.
* In `port` sostituiamo l'indirizzo della porta (seriale o USB-to-serial) tramite la quale monitorare l'UPS; in generale, è sufficiente sostituire il contenuto del campo _port_ restituito da `nut-scanner` (con gli UPS Riello e di altre marche specifiche questo campo potrebbe essere settato a `"auto"`; va benissimo: limitiamoci a replicare il contenuto di questo campo nel file di configurazione).
* In `desc` sostituiamo una descrizione (tipicamente, l'elenco delle principali periferiche alimentate dall'UPS).

**Esempio completo:**
```ini
[riellosentineldual]
        driver = "riello_usb"
        port = "auto"
        desc = "WS Lella Ubuntu (NUT server), WS Lella Pavia, PC Beniamino, InfoMedStorage1"
```

Dopo aver salvato le modifiche al file, lanciare in sequenza i seguenti comandi per riavviare i servizi di NUT e cominciare a comunicare con l'UPS configurato (`-D` serve ad avere qualche informazione di debug in più; per debuggare l'attività del driver, seguire le istruzioni riportate da `sudo upsdrvctl -DD start`):
```bash
sudo upsdrvctl -D stop
sudo upsdrvctl -D start
```

**NB:** Se si notano errori o warnings a questo step, questi sono molto probabilmente dovuti alla configurazione del driver effettuata in `ups.conf`. 

### Configurazione della lettura dei dati tramite il server upsd
Creare l'utente tramite il quale poter leggere i dati dall'UPS e assegniamolo al gruppo `nut` (creato automaticamente durante l'installazione tramite `apt`).

> **NB:** Dalle mie prove, questo step **non sembra essere necessario**, ma pare essere una "good practice" suggerita nella guida di NUT. In generale, quindi, si può tranquillamente saltare.
```bash
sudo adduser ups
sudo usermod -aG nut ups
```

Abilitiamo il server `upsd` tramite il quale leggeremo i dati dall'UPS. Per farlo, modifichiamo il file `/etc/nut/upsd.conf`, andando a de-commentare questa linea:
```ini
LISTEN 127.0.0.1 3493
```
Così facendo, autorizzeremo NUT a leggere le informazioni trasmesse dal driver dell'UPS sulla porta 3493 del localhost.

Per consentire l'avvio del servizio di lettura dei dati, dovremo anche modificare il parametro `MODE` in `/etc/nut/nut.conf`.
Per macchine singole e testing iniziale del solo sistema primario, settiamolo a `standalone`; potremo modificarlo in seguito in `netserver`, una volta configurata correttamente la connessione con il sistema primario, per consentire il monitoraggio dello stesso UPS da parte dei sistemi secondari.

Ora che ne abbiamo completato la configurazione, possiamo avviare il server `upsd` per leggere i dati dall'UPS:
```bash
sudo systemctl start nut-server.service
```

**NB:** È sempre meglio interagire direttamente con il servizio automaticamente creato da apt in fase di installazione. Se questo non dovesse funzionare (verifica prima lo stato e gli eventuali errori con `systemctl status nut-server`, dopo aver lanciato il comando di cui sopra) o se `systemctl` non dovesse essere abilitato nel sistema in uso, puoi provare ad eseguire:
```bash
sudo upsd
```

### Test di lettura dati dall'UPS
Ora possiamo testare la lettura dei dati dall'UPS. Cominciamo verificandone lo stato. Tramite qualsiasi utente, basta eseguire il seguente comando:
```bash
upsc riellosentineldual@localhost ups.status
```
Se tutto va bene e l'UPS è alimentato da rete, questo dovrebbe restituire "OL" (online), seguito da eventuali altre info di dettaglio. In caso di funzionamento a batteria, il comando restituirà "OB" (on battery).

Possiamo leggere tutti i dati forniti dall'UPS tramite il seguente comando, eseguibile da qualsiasi utente:
```bash
upsc riellosentineldual@localhost
```

Ora prova ad effettuare un riavvio della macchina per vedere se tutti i servizi vengono avviati automaticamente. Per farlo, dopo il riavvio, prova a lanciare direttamente i seguenti comandi, che dovrebbero ora restituire gli output attesi senza ulteriori steps.
```bash
upsc riellosentineldual@localhost ups.status
upsc riellosentineldual@localhost
```

**NB:** In caso questa prova non andasse a buon fine, sarà necessario settare i processi e i servizi nominati in precedenza per lo start automatico all'avvio (il servizio `nut-server` dovrebbe essere già enabled di default dopo l'installazione su Ubuntu).

Se la prova va a buon fine, proseguire la configurazione con le istruzioni riportate [qui](https://networkupstools.org/docs/user-manual.chunked/Configuration_notes.html#6-3-configuring-automatic-shutdowns-for-low-battery-events), che vengono riassunte nella sezione successiva.

## 3. Configuring automatic shutdowns for low battery events

First, define a user to monitor the UPS in `/etc/nut/upsd.users`:
```ini
[monuser]
        password = mypass
        upsmon primary
```

> **Note:** You will use `upsmon secondary`, instead, to define users for monitoring the UPS from other devices than that physically connected via USB.
> Check that the file above has the recommended ownership (`root:nut`) and permissions (readable by the group and not by the world and writable only by root, i.e., `640`). This file contains passwords that could be used by an attacker to start a shutdown, so keep it secure!

Reload the upsd service to incorporate the change (`upsd.service` is an alias for `nut-server.service`):
```bash
sudo systemctl reload upsd.service
```
> As with the `nut-server` service, if the above doesn't work (it _should_ on Ubuntu), run `sudo upsd -c reload`.

Create a MONITOR directive for `upsmon` by modifying `/etc/nut/upsmon.conf` **(the same remark for file ownership and permissions made above for _upsd.users_ applies here too!)**. To do so, add the following directive to the file:
```ini
# Since this system is the UPS manager (i.e., it’s connected to this UPS directly and can manage it
# using a suitable NUT driver), its upsmon is the primary:
MONITOR myupsname@mybox 1 monuser mypass primary

# Full example (mybox is the localhost because the upsd server to be monitored is running on this
# machine):
MONITOR riellosentineldual@localhost 1 monuser mypass primary
```

On the same file, check that a POWERDOWNFLAG location is set for upsmon. In `upsmon.conf`, add a `POWERDOWNFLAG` directive with a filename. The upsmon will create this file when the UPS needs to be powered off during a power failure when low battery is reached. By default, this directive should be set to the following in the sample configuration file (but check considerations [here](https://networkupstools.org/docs/user-manual.chunked/Configuration_notes.html#power-off-flag-file) to change it to a safer location, like in the `/run` path):
```ini
POWERDOWNFLAG /etc/killpower
```
> Note that moving the POWERDOWNFLAG to the _/run_ path shouldn't be necessary as upsmon (i.e., `nut-monitor.service`) will clear that file every time it starts (thus, on every system boot too). However, if you decide to move it to the _/run_ path, do it into a subfolder with ownership `root:nut` and permissions `640`. 

Still in `upsmon.conf`, add a directive that tells upsmon how to shut down your system. This example seems to work on most systems (and it is set by default in `upsmon.conf` likely for this reason):
```ini
SHUTDOWNCMD "/sbin/shutdown -h +0"
```
**Notice the presence of "quotes" here to keep it together.**

Start the `upsmon` (an alias for `nut-monitor`) service:
```bash
sudo systemctl start upsmon.service
```
> As usual, if the above doesn't work (though it _should_ on Ubuntu), run `sudo upsmon` instead.

Look for messages in the service status and system journal indicating success:
```bash
sudo systemctl status upsmon.service
sudo journalctl -b 0 --no-pager | grep ups
```

In particular, you should see a message like this towards the end of the extracted log, indicating the `MONITOR` directive defined above has been applied as expected:
```
upsd[xxxx]: User monuser@127.0.0.1 logged into UPS [myupsname]
```

### Testing all the required services are started at boot

Reboot the system and check the following services are _active_ and _enabled_:
```bash
systemctl status nut-server.service
systemctl status nut-monitor.service
```

Verify that upsmon has successfully authenticated by running the following (basically, a more sofisticated version of my `journalctl` command above):
```bash
sudo journalctl -b 0 -u nut-server -u nut-monitor --no-pager
```
Look for messages similar to:
```
Connected to UPS [myupsname]
UPS: myupsname@localhost (primary) (power value 1)
User monuser@127.0.0.1 logged into UPS [myupsname]
```

### Testing the shutdown sequence

Follow the instructions [here](https://networkupstools.org/docs/user-manual.chunked/Configuration_notes.html#testing-shutdowns) to perform some basic tests on the primary system and verify its current _standalone_ configuration works.

**NB:** Ensure any secondary systems powered by the UPS are powered off _before_ attempting the Full Shut Down (FSD) procedure at this point: NUT still has to be configured for them, and it is still operating in _standalone_ mode on the primary system!

## 4. Switching from _standalone_ to a _netserver_ configuration

To allow the _primary_ system to coordinate the shutdown of all machines powered by the UPS, we need to make some changes to the current _standalone_ configuration.

### Change the NUT operating mode

In `/etc/nut/nut.conf`, replace `MODE=standalone` with:
```ini
MODE=netserver
```

### Allow remote clients to connect to upsd

In `/etc/nut/upsd.conf`, keep the existing localhost listener and add a listener on the LAN IP address of the _primary_ system (e.g., `192.168.1.100`):
```ini
LISTEN 127.0.0.1 3493
LISTEN 192.168.1.100 3493
```
Replace the example IP address with the actual address of the _primary_ system, preferably static or reserved via DHCP. Keeping the localhost listener allows the existing local `MONITOR` directive to remain unchanged.

### Define credentials for secondary systems

In `/etc/nut/upsd.users`, keep the existing _primary_ monitoring account and append a separate account for the _secondary_ systems:
```ini
[secmonuser]
        password = mysecondarypass
        upsmon secondary
```
Replace the example password with a strong, unique password. Use the same credentials when configuring `upsmon` on the _secondary_ systems. You can also define separate accounts for individual clients. These are NUT accounts, not Linux system users; no additional `actions` or `instcmds` permissions are required.

Check that the file is still owned by `root:nut` and has permissions `640`.

### Configure the firewall (if applicable)

First, test whether UFW is enabled on the _primary_ system:
```bash
sudo ufw status
```
If `disabled` is returned, skip the instructions in this subsection. 

Allow incoming TCP connections on port 3493 from the _secondary_ systems. For example, if UFW is active and a secondary has IP address `192.168.1.101`:
```bash
sudo ufw allow from 192.168.1.101 to any port 3493 proto tcp
```
Repeat for the other secondary systems as needed. Do not expose the NUT server to the Internet.

### Restart the services and verify the configuration

While the UPS is online and no shutdown is pending, restart the NUT services:
```bash
sudo systemctl restart nut-server.service
sudo systemctl restart nut-monitor.service
```
**NB:** A full restart of `nut-server` is required because the `LISTEN` directives are only read at startup.

Verify that `upsd` is listening on both configured addresses and that local monitoring still works:
```bash
sudo ss -ltnp | grep ':3493'
upsc riellosentineldual@localhost ups.status
```

You can quickly test the connection from one of the secondary systems to the primary by running:
```bash
upsc riellosentineldual@<primarySystem_IP> ups.status
```
If the connection is refused, it's likely due to a misconfiguration in one of the above steps.

Once the _secondary_ systems have been configured, verify their authentication and connections from the primary:
```bash
sudo journalctl -b -u nut-server.service --no-pager
upsc -c riellosentineldual@localhost
```
The journal should show successful logins for the secondary monitoring accounts, and `upsc -c` should list the connected monitoring clients.

### Shutdown coordination

No mandatory changes to `/etc/nut/ups.conf` or `/etc/nut/upsmon.conf` are required.

However, review `HOSTSYNC`, `FINALDELAY`, and the **UPS low battery percentage or runtime thresholds**, if supported, once all secondary systems are configured.

* `HOSTSYNC` is the maximum time the primary waits for secondary monitors (`upsmon`) to disconnect after setting FSD. By default, `upsmon` on a secondary exits shortly after initiating the OS shutdown.
* `FINALDELAY` is an unconditional waiting time the primary waits before executing its own `SHUTDOWNCMD`, after the synchronization phase.
* Setting a safe **UPS low battery percentage/runtime threshold** ensures sufficient battery runtime for all machines to complete their shutdown before the UPS cuts output power. Specifically, we need to set this threshold so that, when the FSD event is triggered, the remaining battery capacity allows sufficient time for `HOSTSYNC + FINALDELAY + time for primary system shutdown + additional safety margin`. On a high quality UPS, I would define an additional safety margin of \~5-10 minutes. Alternatively, you could trigger a shutdown earlier (i.e., before the UPS raises a _low battery_ event) using NUT's `upssched` functionality, but I rather set the LB event properly to keep NUT configuration less complicated.

Fine tuning the above parameters is especially important if the setup includes **Proxmox secondary systems**: allow a few minutes for each VM to be powered off. **3 minutes** is the _default timeout_ of a graceful shutdown command issued by PVE when a node reboot/shutdown is requested; thus, accounting for maximum 3 minutes for each VM to shutdown + 2 minutes for the Proxmox host should be the safest solution. Of course, we need to ensure that **UPS battery capacity allows for this estimated time, given its average load.** If this is not the case, we either need to adjust our safe margins or change the default shutdown timeout for the Proxmox VMs (_3 minutes_ is kinda a long time, TBH).

To guarantee enough time for Proxmox secondary systems to shut down their VMs before the primary initiates its own shutdown, the general recommendation is to keep `HOSTSYNC` to its default (so we don't have to worry about _when_ `upsmon` is actually stopped on the secondary systems) and solely rely on `FINALDELAY` to set the time before the primary's shutdown (and, lastly, the UPS's) is initiated. **Adjust the `FINALDELAY` based on the system with the longest shutdown time in your setup.** 

#### Configuration example
Thus, assuming the Proxmox secondary system needs 180 seconds tops for each of its five VMs to complete the shutdown, plus 120 seconds for the host itself, we can configure the primary's `/etc/nut/upsmon.conf` as follows:
```ini
HOSTSYNC 15
FINALDELAY 1020
```
Consequently, configure the **UPS low battery runtime threshold** to a value higher than 17 minutes. For example, we might choose _25 minutes_ to account for additional _2 minutes_ for the primary system to shut down and another _6 minutes_ of safety margin.

On the Proxmox secondary (see subsequent section), we will set these times:
```ini
HOSTSYNC 15
FINALDELAY 0
```
This allows Proxmox to initiate its shutdown immediately while the primary waits.

#### Important note
**Before performing a simulated FSD test, replace the actual shutdown commands with harmless alternatives** on the primary and every connected secondary (or disconnect the other secondary monitors). After testing, stop the monitors, clear FSD by restarting `nut-server`, remove any test power-down flags, verify that the UPS is online without FSD, and restore the production configurations before restarting the monitors. Do not reboot or shut down the primary while a test power-down flag is active.

# SECONDARY systems configuration

Before we start configuring _secondary_ systems, we must keep in mind a fundamental aspect: since secondary systems will communicate with the primary and receive the shut down signal through the network, we must ensure that all the routers or switches connecting them stay alive for the entire time needed to shut all the machines down!

A best practice is **not to rely on any pre-existing network infrastructure** (e.g., in the InfoMedLab, I have already tested that Ethernet connections fail just seconds after the beginning of power outages!), but **establish a dedicated connection channel between the primary and the secondary systems using a network switch powered by the same UPS** that is used to power them.

## Linux systems

### 1. Install NUT
Example with Ubuntu (or Debian, including Proxmox):
```bash
sudo apt install nut-client
```
**Note:** The `nut-client` package provides both `upsc` and `upsmon`, which are all we need on a Linux _secondary_ system. The `nut` metapackage also installs the server components, which are not needed here. The `nut-monitor` and `nut-cgi` packages can be omitted to reduce the installation footprint and avoid unnecessary dependencies. The `nut-monitor.service` systemd service is provided by `nut-client`, despite its name.

### 2. Set the secondary system to monitor the primary

First, check that the primary system is reachable and its `upsd` server can transmit UPS data to other devices in the network:
```bash
upsc riellosentineldual@192.168.100.1 ups.status
```
Replace `192.168.100.1` with the actual IP address of the primary system. If the query fails, check the network connection, the primary's `LISTEN` directives and its firewall (TCP port 3493).

If the command above works, configure the operating mode in `/etc/nut/nut.conf`:
```ini
MODE=netclient
```

Create a MONITOR directive for `upsmon` by modifying `/etc/nut/upsmon.conf`. Use the NUT account created on the primary for secondary systems: _secmonuser_. Before adding credentials to this file, check its ownership and permissions (you can use `ls -l`): **it must be owned by `root:nut` and its permissions set to `640`.** 
```ini
MONITOR riellosentineldual@192.168.100.1 1 secmonuser mysecondarypass secondary
```
The value `1` indicates that this UPS supplies the secondary system, and `secondary` specifies its monitoring role.

For a system powered by this single UPS, check that the following directives are also set in `upsmon.conf`:
```ini
MINSUPPLIES 1
SHUTDOWNCMD "/sbin/shutdown -h +0"
POLLFREQ 5
POLLFREQALERT 5
DEADTIME 15
HOSTSYNC 15
FINALDELAY 0
```
`MINSUPPLIES 1` makes the system shut down when its only monitored power source becomes critical. `FINALDELAY 0` avoids an unnecessary delay on the secondary; the remaining settings are standard starting values. Ensure that the primary's `HOSTSYNC` exceeds the secondary's `FINALDELAY`, and that enough battery runtime and UPS output shutdown delay are available for the secondary to finish shutting down. On Proxmox secondary systems, also account for the time required to stop VMs and containers.

**NB:** The `POWERDOWNFLAG` is not needed on the secondary; only the primary should command the physical UPS to cut output power. Thus, **you should comment this out on the secondary system**, for clarity. If you need to change `SHUTDOWNCMD`, **remember to properly use quotes**.

While the UPS is online and no FSD or critical power condition is pending, restart the upsmon (more precisely, _nut-monitor_) service:
```bash
# Try with the systemctl service first (note: upsmon.service is simply an alias for
# nut-monitor.service):
sudo systemctl restart nut-monitor.service
# If the nut-monitor.service was not installed on your platform during NUT setup, use:
sudo upsmon
```


### 3. Verify that the secondary system is correctly monitoring the primary

#### Check the service on the secondary system

```bash
systemctl status nut-monitor.service
sudo journalctl -b -u nut-monitor.service --no-pager
```
The first two commands should normally return `active` and `enabled`, respectively. Look for messages similar to:
```
UPS: riellosentineldual@192.168.100.1 (secondary) (power value 1)
```
Check that there are no persistent authentication errors (`ACCESS-DENIED`, `LOGIN-FAILED`), communication failures or stale data warnings. A successful `upsc` query alone does not prove that `upsmon` has authenticated or is running.

#### Verify authentication from the primary system

Run the following commands **on the primary system**:
```bash
sudo journalctl -b -u nut-server.service --no-pager
upsc -c riellosentineldual@localhost
```
The journal should contain a successful login from the secondary, for example:
```
User secmonuser@192.168.100.2 logged into UPS [riellosentineldual]
```
The second command should list the connected monitoring clients, including the primary's loopback address and the secondary's IP address (e.g., `192.168.100.2`).

#### Verify persistence and power-state monitoring

Repeat the service, journal and client-list checks after the next planned reboot of the secondary system to confirm that monitoring starts automatically without manual intervention.

**The following checks have been suggested by ChatGPT, but I haven't tested them yet!**

Optionally, while the UPS is sufficiently charged and its battery operation is known to be reliable, follow the secondary's journal in real time:
```bash
sudo journalctl -f -u nut-monitor.service
```
Briefly interrupt the UPS mains input using an appropriate upstream switch that preserves protective earth (do not disconnect the UPS output or the network). The secondary should report that the UPS is on battery and, after restoring mains power, back on line power. Restore mains promptly; do not intentionally discharge the battery to the low-battery threshold. This test carries a risk of interruption if the battery or UPS is faulty.

These checks verify communication, authentication and monitoring, but do not prove that the local shutdown command will execute successfully. For a simulated FSD test, follow the precautions in section 4 of the primary configuration: **every connected monitor (on both primary and secondary systems) must use a harmless temporary shutdown command** (e.g., `/usr/bin/logger -t NUT-SHUTDOWN-TEST Simulated-shutdown` on Linux) or be disconnected. Restore the production configuration and clear the FSD state after testing. Never trigger FSD with the real shutdown commands active unless an actual shutdown is intended.


## Windows systems