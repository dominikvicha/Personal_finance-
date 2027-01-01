# Osobní finance

Basic AI app. Havent written a single line of code. 

Jednoduchá webová aplikace na osobní finance – funguje v telefonu i počítači, jde přidat na plochu a běží i offline.

- **Rozpočet** – příjem, společný účet, osobní a roční výdaje, investice → kolik měsíčně zbývá
- **Společný účet** – import CSV výpisu z banky, automatické třídění plateb do kategorií, limity, nákupy po týdnech
- **Osobní účet** – import výpisu z osobního účtu a srovnání plán vs. skutečnost: kolik ti z výplaty reálně zbylo a co šlo mimo rozpočet
- **Peníze navíc** – kolik ti každý měsíc reálně zbylo
- **Majetek** – zůstatky účtů a investic (i v EUR), čisté jmění
- **Půjčky** – zůstatky úvěrů, splátky, kdy budeš bez dluhů (odečítá se od čistého jmění)
- **Smlouvy** – pojistky a smlouvy s upozorněním 3 měsíce před výročím, ať stihneš vyjednat lepší cenu

**Data zůstávají jen v zařízení** (v prohlížeči). Nikam se neodesílají. Zálohu si stáhneš v Nastavení.

## Jak ji nainstalovat do telefonu

- **Android (Chrome):** otevři odkaz → menu ⋮ → *Přidat na plochu* / *Nainstalovat aplikaci*
- **iPhone (Safari):** otevři odkaz → tlačítko Sdílet → *Přidat na plochu*

## Import z banky

Umí CSV z Air Bank a většinu běžných CSV výpisů (hledá sloupce Datum, Částka, Protistrana/Popis).
