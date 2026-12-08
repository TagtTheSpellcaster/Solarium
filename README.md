# Solarium — Machina N° 028 (V1.0)

Storia, lettura e realizzazione della meridiana. File HTML singolo, senza CDN, senza cookie; localStorage solo per esercizi risolti e per i campi della scheda Realizzazione (in try/catch).

[![Version](https://img.shields.io/badge/version-1.0-blue)](https://github.com/)
[![HTML5](https://img.shields.io/badge/HTML5-single--file-orange?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-yellow?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)]()
[![Code License](https://img.shields.io/badge/code%20license-GPL--3.0--or--later-blue)](https://www.gnu.org/licenses/gpl-3.0.html)
[![Content License](https://img.shields.io/badge/content%20license-CC%20BY--SA%204.0-lightgrey)](https://creativecommons.org/licenses/by-sa/4.0/)


[Puoi usarla qui](https://tagtthespellcaster.github.io/Solarium/)

## Schede:
1. Presentazione (3)
2. Storia (6)
3. Le parti (8: piano; gnomone, stilo e punta; perché lo stilo è inclinato e verso dove, con sezione nord-sud e animazione del piano stilo-Sole parallelo all'asse terrestre; linee orarie; curve di declinazione; ombra; orizzontale o verticale con ore di illuminazione calcolate; ora civile)
4. Dimostrazione (11 passi)
5. Esercitazione di **lettura** (9 esercizi)
6. **Realizzazione**. Realizza una meridiana tutta tua. Calcola la tua posizione (scegli fra una delle città presenti nel codice oppure inserisci la tua posizione prendendola da Google Maps), scegli se creare una meridiana orizzontale o verticale, scegli un motto da applicare sulla meridiana e scarica il file SVG in grandezza 1:1 da stampare. Potrai poi riportarlo su una tavola e posarlo a terra o appenderlo al muro per la tua personale meridiana. 

## Modello
- Geometria vettoriale 3D (Est, Nord, Alto): Sole con angolo orario H e declinazione δ; piano orizzontale o verticale con declinazione d (positiva verso ovest); stilo polare parallelo all'asse terrestre dalla parte rivolta al muro. Le linee orarie sono la proiezione dell'ombra dello stilo (tutte passano dal piede O); le curve di declinazione sono l'ombra della punta (21 giu, equinozi, 21 dic, δ = ±23,44°).
- Declinazione solare e equazione del tempo: calcolate da elementi orbitali approssimati del JPL (Jet Propulsion Laboratory, NASA: il laboratorio che pubblica le posizioni dei pianeti; Terra) con obliquità 23,4393°; EdT = longitudine media − ascensione retta, in minuti. Date: anno 2026.
- Ora civile = ora vera + 4 min·(15° − λ) − EdT + 60 min (ora legale). Segno di EdT: tempo vero meno tempo medio. Ora legale con regola UE (ultima domenica di marzo – ultima di ottobre).
- Realizzazione: tabella con H, angolo α di ogni linea, coordinate (x, y) del punto in cui la linea esce dalla tavola rispetto al piede O; angolo dello stilo sul piano e linea sostilare; tabella delle correzioni (1° e 15° di ogni mese); calcolatore dell'ora civile e del mezzogiorno vero; declinazione del muro da due punti (coordinate copiate da Google Maps); 33 motti con traduzione italiana o testo libero; file SVG in cm (stampare al 100 %).
- Lunghezza dello stilo = lunghezza lungo lo stilo da O alla punta; l'altezza della punta sul piano è indicata a parte.

## Formule
- Orizzontale: tan α = sin φ · tan H (da nord). Verticale a sud: tan α = cos φ · tan H (dalla verticale verso il basso).
- Verticale declinante (d positivo a ovest): **tan α = cos φ · sin H / (cos d · cos H + sin φ · sin d · sin H)**, dalla verticale verso il basso. Derivata analiticamente e confrontata col motore 3D: scarto massimo 1,4·10⁻¹⁴ gradi su d = −60…55°, H = −75…75°.
- La formula del messaggio per il muro declinante (con φ′ e H′, e `sin d` al denominatore con segno negativo) non è applicabile così com'è: φ′ e H′ non sono definiti. Non è stata usata né verificata. Le altre due formule e quella dell'ora civile sono corrette con le convenzioni indicate (EdT = tempo vero − medio).

## Controlli numerici eseguiti
- EdT 2026: 3 nov +16,42; 11 feb −14,24; 15 apr −0,11; 13 giu +0,03; 1 set −0,10; 25 dic +0,08 min (confronto con valori ricordati, non da fonte).
- Declinazione solare: 21 giu +23,44°, 21 dic −23,44°.
- Orizzontale: motore = formula, scarto 10⁻¹⁴°. Verticale a sud: coincide con la formula (angolo dalla verticale verso il basso). Punta dell'ombra a mezzogiorno equinoziale: 1/cos φ, come atteso.
- Regola ora legale 2026: 29 mar sì, 25 ott no.
- Declinazione del muro da due punti: linea E-O → d = 0°; linea NE-SO → d = −45,3° (muro a sud-est), come atteso.
- Tutti i percorsi giusti e sbagliati di l1–l9 provati; nessuno scorrimento orizzontale a 390, 768, 1024, 1366, 1920 px; nessun errore JS.

Fonti: Wikipedia «Sundial», «History of sundials» e «List of sundial mottos»; JPL «Approximate Positions of the Planets».

Licenze: codice GPL-3.0-or-later, testi CC BY-SA 4.0, font OFL-1.1. Copyright (C) 2026 Alessandro Valli.
