# Jak opravit chybějící disk při instalaci Windows (ASUS ROG Zephyrus G16 - GU603)

Tento návod řeší situaci, kdy instalátor Windows nevidí vnitřní SSD disk po předchozím smazání Linuxu nebo při čisté instalaci. Důvodem je aktivní technologie Intel VMD, pro kterou základní instalátor Windows nemá ovladače.

---

## Možnost 1: Vypnutí VMD v ASUS BIOSu (Nejrychlejší metoda)
Tento postup změní přístup k disku na standardní režim (AHCI), který Windows bez problému rozpozná bez nutnosti stahovat ovladače.

1. **Vypněte** notebook.
2. Zapněte ho a ihned opakovaně mačkejte klávesu **F2**, dokud se neotevře červeno-černé prostředí **ASUS ROG UEFI BIOS**.
3. Stiskněte klávesu **F7**, abyste se přepnuli do rozšířeného nastavení (**Advanced Mode**).
4. Pomocí šipek na klávesnici nebo myši přejděte v horním menu na záložku **Advanced**.
5. Najděte a otevřete položku **VMD setup menu**.
6. Položku **Enable VMD controller** přepněte na **Disabled**.
7. Potvrďte změnu stisknutím **OK**.
8. Stiskněte klávesu **F10** (Save & Exit) a zvolte možnost **Ok / Confirm** pro uložení a restartování.

Nyní znovu spusťte instalaci Windows z USB. Disk by se měl v tabulce okamžitě objevit.

---

## Možnost 2: Stažení a načtení oficiálního IRST ovladače
Pokud chcete nechat technologii VMD v BIOSu zapnutou, musíte instalačnímu programu Windows ovladač ručně podstrčit z USB disku.

1. Na jiném funkčním počítači přejděte na oficiální stránku podpory pro řadu **[ASUS GU603](https://www.asus.com/supportonly/gu603zv/helpdesk_download/)**.
2. Stáhněte si ovladač **Intel Rapid Storage Technology (IRST) Driver** (obvykle se nachází v sekci *Chipset* nebo *Storage*).
3. Pokud se stáhl soubor `.zip`, **rozbalte ho**. Pokud se stáhl soubor `.exe`, spusťte jej a zvolte možnost **Extract** (Rozbalit) – neinstalujte ho do cizího počítače. Potřebujete získat samotnou složku se soubory jako `.inf` a `.sys`.
4. Celou rozbalenou složku zkopírujte na váš **instalační USB disk s Windows**.
5. Zapojte toto USB do notebooku Zephyrus a spusťte instalátor Windows.
6. V kroku, kde výběr disků zeje prázdnotou, klikněte vlevo dole na tlačítko **Načíst ovladač** (Load Driver) a následně na **Procházet** (Browse).
7. Vyhledejte složku s ovladačem na vašem USB disku a potvrďte. Instalátor načte ovladač řadiče, disk se rozbliká a ihned se zobrazí.

---

## ⚠️ Důležitý krok: Kompletní vyčištění zbytků Linuxu
Jakmile se vám disk jednou z výše uvedených metod zobrazí, pravděpodobně na něm uvidíte několik menších oddílů (Partitions), u kterých Windows napíše, že na ně nelze systém nainstalovat (kvůli linuxovému formátu).

1. V tabulce disků klikněte postupně na **každý jeden oddíl** a dole zvolte **Smazat** (Delete).
2. Tento krok opakujte pro všechny oddíly, dokud z celého disku nevznikne jedno jediné **„Nepřidělené místo na disku 0“** (Unallocated Space).
3. Klikněte na toto prázdné nepřidělené místo a zvolte **Další** (Next). Windows si disk automaticky naformátuje a spustí instalaci systému.
