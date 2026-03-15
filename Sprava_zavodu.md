# Správa závodu
Radio-O Manager je navržen jako single-race manager, což znamená, že všechna data v jednom závodě jsou nezávislá na ostatních závodech. Mazání a vytváření nových závodníků, kategorií, vyčítání a dalších dat neovlivní žádné jiné závody. To ale znamená, že se data musí importovat zvlášť pro každý závod.

Celkový proces vyhodnocení závodu lze rozdělit do následujících kroků:
1. Vytvoření závodu
2. Vytvoření nebo import kategorií
3. Vytvoření nebo import závodníků
4. Vyčítání SI čipů
5. Export výsledků

## Vytvoření / import nového závodu
### Nový závod
Tato volba vytvoří nový závod od začátku. Vyplň všechny požadované parametry, včetně limitu závodu a typu závodu, které se následně použijí při vyhodnocování výsledků. Přidej také ROBis API klíč, pokud chceš používat online odesílání výsledků na ROBis.

<img width="402" height="800" alt="image" src="https://github.com/user-attachments/assets/00dfa395-4742-4477-93d5-440cadda081c" />

<img width="434" height="737" alt="image" src="https://github.com/user-attachments/assets/0cbef5b7-6144-4438-931c-8e554bf92d0c" />

### Import závodu ze souboru
Závod můžeš také importovat ze souboru ve formátu ARDF JSON. Pokud je soubor neplatný, zobrazí se informační dialog s konkrétní chybou. Po načtení dat je možné upravit základní informace o závodě stejně jako při vytváření nového závodu.

<img width="376" height="270" alt="image" src="https://github.com/user-attachments/assets/c7a7ba2a-2907-4aba-958e-911684098b62" />

### Import závodu z internetu
Pro načtení závodu z internetu nejprve vyber typ poskytovatele dat, poté zadej API klíč a zvol OK. Následně můžeš upravit parametry stejně jako při vytváření nového závodu.

<img width="397" height="286" alt="image" src="https://github.com/user-attachments/assets/c69ab2eb-fe98-4572-bcd4-b8ea0568f33a" />
<img width="398" height="302" alt="image" src="https://github.com/user-attachments/assets/493dcdac-6a05-4423-bb5f-9155cd388a8f" />


## Otevírání a správa závodu
Všechny vytvořené závody se zobrazují v seznamu, řazeném podle data a času startu 00. Každý závod můžeš upravit, exportovat nebo smazat pomocí kontextového menu napravo.

<img width="426" height="243" alt="wiki_race_02" src="https://github.com/user-attachments/assets/b3900787-f25c-4869-b6a3-e46f32297bb2" />

Vyber závod, který chceš otevřít, kliknutím na jeho název.  
Otevřený závod můžeš upravovat pomocí volby Upravit závod v menu fragmentu.

<img width="461" height="274" alt="wiki_race_03" src="https://github.com/user-attachments/assets/bdb181c7-5cf7-4fe7-997a-19f4219261b0" />
