# Antifurto micro:bit

Sistema di antifurto dimostrativo basato su **micro:bit** e comunicazione radio. Il progetto simula l’attivazione, il rilevamento di un movimento, la segnalazione sonora e la disattivazione tramite PIN.

> Questo progetto è didattico: non sostituisce un sistema di sicurezza certificato.

## Demo

Apri il simulatore del progetto:

[Apri Antifurto su MakeCode](https://flaviomag2017-tech.github.io/Antifurto/)

## Come funziona

| Stato | Azione |
|---|---|
| Disattivato | Premere i tasti **A+B** |
| Inserimento in corso | Muovere o scuotere il micro:bit |
| Allarme | Immettere il PIN tramite i pin sensibili al tocco |
| Disattivato | Inserire correttamente il PIN |

Il progetto usa:

- PIN di disattivazione predefinito: `123`
- Gruppo radio: `1`
- Numero radio `99`: invio segnale di furto
- Numero radio `0`: disattivazione o falso allarme

## Comandi

| Input | Funzione |
|---|---|
| `A+B` | Attiva il sistema |
| Movimento / scossa | Avvia la sequenza di allarme |
| Pin `P0` | Inserisce la cifra `1` |
| Pin `P1` | Inserisce la cifra `2` |
| Pin `P2` | Inserisce la cifra `3` |
| PIN corretto `123` | Disattiva l’allarme |

Dopo tre cifre errate, il sistema mostra una `X` sul display. Inserire una nuova sequenza di tre cifre per riprovare.

## Comunicazione radio

`Antifurto` comunica con il progetto gemello [antifurto-radio](https://github.com/flaviomag2017-tech/antifurto-radio), che può essere usato come unità remota di controllo:

- invia `99` quando viene rilevata una scossa
- riceve `0` dopo la disattivazione tramite PIN
- utilizza lo stesso gruppo radio `1`

Entrambi i micro:bit devono essere alimentati separatamente e configurati sullo stesso gruppo radio.

## Uso in MakeCode

### Simulatore

1. Apri [MakeCode per micro:bit](https://makecode.microbit.org/).
2. Seleziona **Importa**.
3. Scegli **Importa URL**.
4. Incolla:

```text
https://github.com/flaviomag2017-tech/Antifurto
```

5. Seleziona il progetto importato e premi **Avvia simulatore** oppure scarica l’applicazione sul micro:bit.

### Come estensione

Il progetto può essere importato come estensione in MakeCode:

1. Crea un nuovo progetto.
2. Apri **Estensioni** dal menu.
3. Cerca l’URL:

```text
https://github.com/flaviomag2017-tech/Antifurto
```

## Componenti

- 1 micro:bit per la centrale
- 1 micro:bit opzionale per il telecomando radio
- Batterie o porta USB per l’alimentazione
- Niente componenti esterni per la versione base

Per aumentare la robustezza del progetto si possono collegare banalmente cucchiai o altri materiali conduttori, con dei cavi a coccodrillo, senza bisogno di riadattare il codice
> Nota: per il suono è consigliato usare un micro:bit V2, altrimenti con la micro:bit centrale e la micro:bit telecomando avranno bisogno di un altoparlante esterno, cosa un po' scomoda se è da portare in giro

## Personalizzazione

Nel file `main.ts` è possibile modificare:

- il PIN predefinito:

```typescript
PIN = 123
```

- il gruppo radio:

```typescript
radio.setGroup(1)
```

- le frequenze e la durata degli allarmi
- i messaggi visualizzati sul LED 5×5

## Sviluppo

Il repository contiene sia i blocchi MakeCode (`main.blocks`) sia il codice TypeScript generato (`main.ts`). Modificare il progetto nel suo editor preferito può rigenerare entrambi i formati.

## Licenza

Consulta il file [License](License) incluso nel repository.
