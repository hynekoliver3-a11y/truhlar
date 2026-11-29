# Hoblina – aplikace pro truhláře

Jednosouborová webová aplikace (`index.html`, bez instalace a bez serveru). Data se ukládají v prohlížeči (localStorage), zálohu lze zkopírovat/stáhnout jako JSON.

## Funkce
- **Přehled** – aktivní zakázky, rozpracovaný objem, nejbližší termíny, zakázky podle stavu.
- **Zakázky** – zákazník, kontakt, adresa, termín (upozornění na blížící se / prošlý), stav Poptávka → Nabídka → Ve výrobě → Montáž → Hotovo.
- **Cenová nabídka** – položky materiál / kování / práce / doprava, přirážka na materiál (zákazník ji nevidí), sleva, DPH 21 % (lze vypnout pro neplátce), kopírování textu nabídky a tisk do PDF.
- **Nářezový plán** – optimalizace dělení velkoplošných desek gilotinovými řezy (jako na formátovací pile), prořez pily, zarovnání okraje, zámek směru dekoru/let, výpočet ABS hran, vizualizace desek, přenos desek a hran do nabídky.
- **Kalkulačky** – rozpis korpusu skříňky na díly (→ nářezový plán), objem a cena řeziva v m³ s odpadem, spotřeba oleje/laku.
- **Ceník a data** – vlastní ceník, údaje firmy, hodinová sazba, záloha/obnova dat.

## Inspirace
Funkce vychází z toho, co truhláři používají v existujících nástrojích: dělení desek (CutList Optimizer, OptiCutter, Optimik), rozpis korpusů (Polyboard, Cabinet Planner), nabídky a zakázky (Joist, Houzz Pro) a dřevařské kalkulačky (Woodworker's Calculator).

## Spuštění
Otevřete `index.html` v prohlížeči. Pro veřejný odkaz zapněte GitHub Pages (Settings → Pages → Deploy from a branch).
