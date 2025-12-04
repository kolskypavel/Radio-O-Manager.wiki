# Správa závodu
Radio-O Manager je navržen jako single-race manager, což znamená, že všechna data v jednom závodě jsou nezávislá na ostatních závodech. Mazání a vytváření nových závodníků, kategorií, vyčítání a dalších dat neovlivní žádné jiné závody. To ale znamená, že se data musí importovat zvlášť pro každý závod.

Celkový proces vyhodnocení závodu lze rozdělit do následujících kroků:
1. Vytvoření závodu
2. Vytvoření nebo import kategorií
3. Vytvoření nebo import závodníků
4. Vyčítání SI čipů
5. Export výsledků

## Vytvoření nového závodu
### Pomocí dialogu
Pomocí plovoucího tlačítka je možné vytvořit nový závod od začátku. Vyplň všechny požadované parametry, včetně limitu závodu a typu závodu, které se následně použijí při vyhodnocování výsledků. Přidej také ROBis API klíč, pokud chceš používat online odesílání výsledků na ROBis.

<img width="388" height="467" alt="wiki_race_00" src="https://github.com/user-attachments/assets/f564bb55-e52e-4201-910e-65dbaa10db04" />

### Import závodu ze souboru
Závod můžeš také importovat ze souboru ve formátu ARDF JSON. Pokud je soubor neplatný, zobrazí se informační dialog s konkrétní chybou.

<img width="432" height="350" alt="wiki_race_01" src="https://github.com/user-attachments/assets/56020e39-e5e5-4c1b-a93f-c0010e24dfa2" />

## Otevírání a správa závodu
Všechny vytvořené závody se zobrazují v seznamu, řazeném podle data a času startu 00. Každý závod můžeš upravit, exportovat nebo smazat pomocí kontextového menu napravo.

<img width="426" height="243" alt="wiki_race_02" src="https://github.com/user-attachments/assets/b3900787-f25c-4869-b6a3-e46f32297bb2" />

Vyber závod, který chceš otevřít, kliknutím na jeho název.  
Otevřený závod můžeš upravovat pomocí volby Upravit závod v menu fragmentu.

<img width="461" height="274" alt="wiki_race_03" src="https://github.com/user-attachments/assets/bdb181c7-5cf7-4fe7-997a-19f4219261b0" />
