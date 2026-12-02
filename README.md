<div align="center">

<img src="img/title.png" alt="Schermata iniziale di Stellar Breach" width="360">

# STELLAR BREACH

**Sparatutto arcade spaziale in pixel art, da giocare nel browser con le frecce e la barra spaziatrice.**

### [▶ GIOCA ORA](https://l0ll391.github.io/stellar-breach/)

![HTML5](https://img.shields.io/badge/HTML5-Canvas-ff4fd8?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-38f2ff?style=flat-square)
![Nessuna installazione](https://img.shields.io/badge/installazione-nessuna-7dff6b?style=flat-square)
![Lingua](https://img.shields.io/badge/lingua-italiano-ffd23f?style=flat-square)

</div>

---

## La storia

La stazione orbitale è l'ultima difesa del sistema. Ondate di alieni scendono dall'alto in formazione e, a ogni passo, si avvicinano di più. Tu hai una sola navicella, quattro barriere di energia e tutto il tempo che riesci a guadagnare. Se gli alieni toccano il fondo è finita.

<div align="center">
<img src="img/gameplay.png" alt="Una partita in corso: formazione aliena, colpo triplo e power-up in caduta" width="420">
</div>

## Comandi

| Tasto | Azione |
|---|---|
| **← →** (oppure **A D**) | Muovi la navicella |
| **Spazio** (oppure **↑**) | Spara: tienilo premuto per il fuoco continuo |
| **P** / **Esc** | Pausa |
| **M** | Audio sì / no |
| **Invio** | Inizia / ricomincia |

Da telefono o tablet compaiono i tasti a schermo: ◀ ▶ e **FUOCO**.

## I nemici

| Alieno | Punti | Come attacca |
|---|---|---|
| 🟡 **Cristallo** | 40 | Mira direttamente a te. Va colpito **due volte**. |
| 🩷 **Falena** | 20 | Spara colpi a zig-zag e si lancia spesso **in picchiata**. |
| 🟢 **Occhio** | 10 | Lascia cadere colpi dritti verso il basso. |
| 💠 **Cargo** | 100–300 | Attraversa lo schermo in alto. Se lo abbatti lascia sempre un power-up. |

La formazione accelera man mano che si svuota. Dall'ondata 2 alcuni alieni si staccano e scendono in picchiata verso di te: abbatterli in volo vale **il doppio dei punti**.

## Power-up

| Capsula | Effetto |
|---|---|
| **T** · Triplo | Tre colpi a ventaglio per 10 secondi |
| **R** · Rapido | Cadenza di fuoco tripla per 10 secondi |
| **S** · Scudo | Assorbe un colpo |
| **B** · Bomba | Ripulisce lo schermo dai colpi nemici e danneggia tutti gli alieni |
| **+** · Vita | Una vita in più |

Ottieni anche una vita extra ogni **10.000 punti**.

## La Nave Madre

Ogni 5 ondate arriva il boss. Ha tre schemi d'attacco: ventaglio di sfere, raffiche mirate e alieni sganciati in picchiata. Quando ha perso metà della vita diventa rossa e attacca più in fretta.

<div align="center">
<img src="img/boss.png" alt="La Nave Madre attacca con un ventaglio di sfere" width="420">
</div>

## Punteggio e combo

- Abbatti alieni uno dopo l'altro senza pause per far salire il **moltiplicatore combo**, fino a **x8**.
- Puoi distruggere i colpi nemici sparandoci contro.
- Ogni ondata superata dà un bonus di **100 × numero dell'ondata**.
- Il record viene salvato nel browser.

## Giocare sul tuo PC

Non serve installare nulla:

1. Scarica la repo (**Code → Download ZIP**) ed estraila.
2. Fai doppio clic su `index.html`.

Il gioco funziona anche offline. Il carattere pixel delle scritte arriva da Google Fonts; senza internet viene usato un carattere di riserva.

## Com'è fatto

- Un unico file `index.html` in **HTML5 Canvas + JavaScript**, senza librerie né motori di gioco.
- Grafica pixel art disegnata nel codice, con bagliori al neon, particelle, scie e linee CRT.
- Musica ed effetti sonori sintetizzati in tempo reale con la **Web Audio API**, senza file audio.
- Barriere distruttibili pixel per pixel e rendering nitido su qualsiasi schermo, anche ad alta densità.

---

<div align="center">
Creato con Claude Code · 2026
</div>
