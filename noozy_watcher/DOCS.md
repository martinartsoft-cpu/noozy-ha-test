# Noozy Watcher

Česky · [English](#english)

Watcher běží v Home Assistantu a hlídá tiskárny i ve chvíli, kdy je počítač s Noozy vypnutý. Zapíše každý tisk,
i ten spuštěný z Bambu Handy nebo z cloudu, i krátký a zrušený. Když pak zapneš počítač, tisky na tebe počkají
v Noozy v Tiscích k odečtu.

Watcher sám nic neodečítá, to dělá Noozy v počítači. Když Watcher viděl tisk od začátku do konce, ví i to, ze kterých
slotů AMS se tisklo a jaké cívky v nich byly. Takový tisk pak Noozy odečte samo, i když AMS během tisku přepnul
na záložní cívku. Podmínka je, že cívky jsou pořád tam, kde byly na konci tisku. Jinak tisk počká, až ho odečteš
ručně. Každý odečet najdeš v Historii odečtů a jde vrátit.

## Instalace

1. V Home Assistantu: Nastavení → Aplikace → Obchod s aplikacemi → ⋮ → Repozitáře a přidej
   `https://github.com/martinartsoft-cpu/noozy-ha-test`.
2. Nainstaluj Noozy Watcher a spusť ho. V levém panelu se objeví Noozy Watcher.
3. V Noozy v počítači: Nastavení → Telefon a sync → Přidat Noozy Watcher → Zkopírovat odkaz.
4. Odkaz vlož na stránku Watcheru a klikni na Spárovat. Odkaz platí 2 minuty.

Watcher si z počítače vezme kopii dat a nastavení tiskáren, v počítači se nic nemění. Watcher a Noozy v počítači
musí mít stejnou verzi databáze, takže je aktualizuj spolu. Když se verze liší, Watcher napíše, co aktualizovat.

## Entity v Home Assistantu

Pokud máš Mosquitto broker, Watcher sám založí zařízení Noozy Watcher:

- `<tiskárna> <slot>` - kolik gramů zbývá na cívce ve slotu. Počítá se se skladem z Noozy a s tisky, které ještě
  čekají na odečet. V atributech je výrobce, materiál, barva a ID cívky.
- `<tiskárna> - málo filamentu` - zapne se, když začne tisk, na který filament nestačí. Gramy bere ze souboru
  na tiskárně (zatím Bambu a Creality) a počítá i se záložní cívkou stejného filamentu v AMS.
- `<tiskárna> - tisk` - události `print_finished` a `filament_short`. U `print_finished` jsou i sloty a cívky,
  ze kterých se tisklo (`spools`, `used_slots`).
- `Tisky k odečtu` - kolik tisků čeká.
- `Údržba po termínu` - kolik úkonů na tiskárnách čeká. V atributu `tasks` je tiskárna, úkon a o kolik dní nebo hodin
  tisku je po termínu. Intervaly se nastavují v Noozy na PC nebo v telefonu.
- `<tiskárna> - poslední tisk` - název posledního tisku, v atributech gramy, výsledek a cívky.
- `Dochází filament` - kolik filamentů je pod hranicí z nastavení doplňku, seznam je v atributech. Počítají se
  všechny cívky téhož filamentu dohromady.
- `Sklad celkem` (kg) a `Spotřeba tento měsíc` (g).
- `Spojení s PC` - jestli je Watcher spojený s Noozy v počítači, kdy se naposledy synchronizoval a jestli nesedí verze.
- Na přání stav, průběh, zbývající čas, teploty a chyba tiskáren. Netýká se Bambu, na ty je v Home Assistantu
  samostatná integrace.

Co se posílá, v jakém jazyce se entity jmenují a kterému MQTT brokeru, nastavíš na kartě Konfigurace doplňku. Po změně
Watcher restartuj. Nic z toho není podmínka: sklad, statistiku i upozornění má Noozy v počítači a v telefonu samo.

K tomu je tu hotový blueprint **Noozy - málo filamentu před tiskem**. Pošle upozornění a když chceš, tisk pozastaví
tlačítkem pauzy z integrace tiskárny. Pauzu dá jen u cívky, která je zvážená, ne u odhadu. Bambu s novějším firmwarem
pustí ovládání z Home Assistantu jen v režimu LAN Only se zapnutým Developer Mode, a ten tiskárnu odpojí od cloudu.
Další blueprinty: `noozy_print_finished.yaml` (tisk hotový), `noozy_running_out.yaml` (dochází filament)
a `noozy_prints_waiting.yaml` (tisky čekají na odečet). Import: Nastavení →
Automatizace → Blueprinty → Importovat blueprint a adresa souboru `blueprints/automation/noozy/noozy_filament_check.yaml`.

## Zásuvky

Když má tiskárna chytrou zásuvku, kterou znáš z Home Assistantu, Watcher z ní umí číst spotřebu a vypínat ji.

1. Otevři stránku Watcheru a na kartě tiskárny klepni na Přiřadit zásuvku.
2. Klepni na zásuvku tiskárny. U každé vidíš, kolik zrovna odebírá, takže zapnutou tiskárnu poznáš. Můžeš přidat i čidlo teploty a vlhkosti v okolí. Když se zásuvka
   v seznamu nenajde správně, ulož nejbližší a oprav ji přes Vybrat ručně.
3. Zásuvku bez tiskárny (odsávání, sušička) přidej s vlastním názvem, započítá se do spotřeby dílny.

Cenu dopočítá Noozy podle svého nastavení ceny za kWh. Naměřená spotřeba tisku se počítá z přírůstku počítadla
zásuvky, po výpadku Watcheru si ji doplní z historie Home Assistantu.

Vypínání nastavíš v Noozy na PC nebo v telefonu u tiskárny přes Nastavit hlídání: po dotištění, po zadaném počtu hodin
bez práce, a mez příkonu. Vypíná Watcher, takže PC může být vypnuté, a vždy až po vychladnutí. Události u `<tiskárna> - tisk`
pro vlastní automatizace: `plug_heating` (topí, i když netiskne), `plug_lost` (zásuvka během tisku přestala odpovídat),
`plug_overload` (příkon nad mezí), `plug_idle` (stojí zapnutá moc dlouho), `plug_not_cooled` (do hodiny nevychladla,
zůstala zapnutá) a `plug_turned_off` (Watcher ji vypnul).

**Než zásuvku použiješ:**

- **Není to protipožární ochrana.** Watcher může být vypnutý, bez sítě nebo se splést. Tiskárnu bez dozoru hlídej
  kouřovým hlásičem, ne zásuvkou.
- Zásuvka musí zvládnout nejvyšší příkon tiskárny, najdeš ho v jejích parametrech. Nejvíc bere při nahřívání podložky.
- Po tisku musí tiskárna dochladit trysku, proto Watcher s vypnutím čeká. Zrušený nebo chybný tisk ji nechá zapnutou.
- **Přístup k Home Assistantu:** jemnější oprávnění HA doplňkům nenabízí, Watcher tedy technicky dostane stejný přístup jako
  správce. Seznam zařízení si načte, jen když otevřeš jeho stránku. Jinak čte a spíná jen to, co mu tu přiřadíš. Kdo to nechce, nechá zásuvky nepřiřazené,
  zbytek Watcheru jede stejně.
- Měj Home Assistant aspoň ve verzi 2026.12.2, opravuje bezpečnostní chybu.

## Dobré vědět

- Přístupové kódy tiskáren jsou v datech Watcheru nešifrované, chrání je oprávnění Home Assistantu.
  Záloha HA je obsahuje.
- Stránka Watcheru jde otevřít jen přes Home Assistant, ne přímo z domácí sítě.
- Zrušit párování smaže kopii dat i nastavení tiskáren. Tisky, které ještě nedošly do počítače, se ztratí.
- Bambu A1 a P1 zvládnou jen pár spojení naráz. Mimo tisk se Watcher ptá jednou za 30 s a hned se odpojí.
  Během tisku drží jedno spojení a jen poslouchá, takže zachytí každé přepnutí AMS.

---

## English

The Watcher runs in Home Assistant and keeps an eye on your printers even while the PC with Noozy is off. It records
every print, including prints started from Bambu Handy or the cloud, and short or cancelled ones. When you switch the PC
on, the prints are waiting in Noozy under Prints to deduct.

The Watcher itself never deducts anything, Noozy on the PC does. If the Watcher saw a print from start to finish, it also
knows which AMS slots were used and which spools were in them. Noozy then deducts that print by itself, even if the AMS
switched to a backup spool during the print, as long as the spools are still where they were when the print ended.
Otherwise the print waits for you. Every deduction shows up in the Deduction history and can be undone.

### Installation

1. In Home Assistant: Settings → Apps → App store → ⋮ → Repositories and add
   `https://github.com/martinartsoft-cpu/noozy-ha-test`.
2. Install Noozy Watcher and start it. Noozy Watcher shows up in the sidebar.
3. In Noozy on the PC: Settings → Phone and sync → Add Noozy Watcher → Copy link.
4. Paste the link on the Watcher page and click Pair. The link is valid for 2 minutes.

The Watcher takes a copy of the PC data and printer settings, nothing changes on the PC. The Watcher and Noozy on the PC
need the same database version, so update them together. If they differ, the Watcher tells you what to update.

### Home Assistant entities

With the Mosquitto broker installed, the Watcher creates a Noozy Watcher device:

- `<printer> <slot>` - grams left on the spool in the slot, from the Noozy stock minus prints still waiting
  to be deducted. Attributes: brand, material, colour, spool ID.
- `<printer> - low filament` - turns on when a print starts and the filament won't be enough. Grams come from the file
  on the printer (Bambu and Creality for now), a backup spool of the same filament in the AMS counts too.
- `<printer> - print` - `print_finished` and `filament_short` events. `print_finished` also lists the slots and spools
  used (`spools`, `used_slots`).
- `Prints to deduct` - how many prints are waiting.
- `Maintenance overdue` - how many printer tasks are waiting. The `tasks` attribute lists the printer, the task and how many
  days or print hours it is overdue. Set the intervals in Noozy on the PC or phone.
- `<printer> - last print` - name of the last print, with grams, outcome and spools in the attributes.
- `Filament running out` - how many filaments are below the limit set in the add-on, listed in the attributes. All spools
  of the same filament count together.
- `Total stock` (kg) and `Usage this month` (g).
- `PC connection` - whether the Watcher is connected to Noozy on the PC, the last sync and a version mismatch.
- Optionally the state, progress, time left, temperatures and errors of your printers. Not for Bambu, Home Assistant has
  a dedicated integration for those.

The Configuration tab of the add-on sets what is sent, the language of the entity names and the MQTT broker. New installs
use Czech names, so set the language to `en` first. Restart the Watcher after a change. None of this is required: Noozy
on the PC and phone has the stock, statistics and notifications on its own.

There's also a ready-made blueprint, **Noozy - low filament before printing**. It sends a notification and, if you want,
pauses the print with the pause button of your printer integration. It only pauses for a weighed spool, not an estimate.
Newer Bambu firmware accepts control from Home Assistant only in LAN Only mode with Developer Mode on, which disconnects
the printer from the cloud. More blueprints: `noozy_print_finished.yaml`, `noozy_running_out.yaml` and
`noozy_prints_waiting.yaml`.
Import it via Settings → Automations → Blueprints → Import blueprint with the URL of
`blueprints/automation/noozy/noozy_filament_check.yaml`.

### Smart plugs

If your printer runs from a smart plug you already have in Home Assistant, the Watcher can read its consumption and switch it.

1. Open the Watcher page and click Assign a plug on the printer's card.
2. Click the printer's plug. Each one shows its current draw, so a printer that is on is easy to tell. You can add an ambient temperature and humidity sensor too. If the
   right plug isn't listed properly, save the closest one and correct it under Select manually.
3. Add a plug without a printer (fume extraction, filament dryer) under its own name to count it towards the workshop.

Noozy turns kWh into money using the price per kWh in its settings. The energy of a print is the increase of the plug's
meter; after a Watcher outage it is filled in from the Home Assistant history.

Set turning off in Noozy on the PC or phone, at the printer under Set up monitoring: after a print, after a number of idle
hours, and the power limit. The Watcher does the switching, so the PC can be off, and always after cooling down. Events of
`<printer> - print` for your automations: `plug_heating` (heating while not printing), `plug_lost` (the plug stopped responding
during a print), `plug_overload` (power above the limit), `plug_idle` (on for too long), `plug_not_cooled` (still hot after an
hour, left on) and `plug_turned_off` (the Watcher turned it off).

**Before you use a plug:**

- **This is not fire protection.** The Watcher can be off, offline or wrong. Protect an unattended printer with a smoke
  detector, not a plug.
- The plug must handle the printer's peak power, see its specifications. It is highest while the bed heats up.
- A printer has to cool its nozzle after a print, so the Watcher waits before turning it off. A cancelled or failed print
  leaves the printer on.
- **Access to Home Assistant:** HA has no finer permissions for add-ons, so technically the Watcher gets the same access as
  an administrator. It loads the list of devices only when you open its page. Otherwise it reads and switches only what
  you assign here. If you don't want
  that, leave the plugs unassigned, the rest of the Watcher works the same.
- Use Home Assistant 2026.12.2 or newer, it fixes a security issue.

### Good to know

- Printer access codes are stored unencrypted in the Watcher data, protected by Home Assistant permissions.
  HA backups include them.
- The Watcher page only opens through Home Assistant, not directly from your network.
- Unpair deletes the data copy and printer settings. Prints that haven't reached the PC yet are lost.
- Bambu A1 and P1 only handle a few connections at once. Outside of prints the Watcher asks every 30 s and disconnects.
  During a print it keeps one connection and only listens, so it catches every AMS switch.
