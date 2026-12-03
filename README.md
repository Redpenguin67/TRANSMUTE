<div align="center">

<img src="assets/logo.png" width="160" alt="Transmute">

# Transmute

![Versione](https://img.shields.io/badge/versione-1.3.8-c0392b) ![Sistemi](https://img.shields.io/badge/Linux_·_Windows-0078d4) ![Licenza](https://img.shields.io/badge/Licenza-MIT-blue)

[![Scarica il .deb](https://img.shields.io/badge/⬇_Scarica-rp--transmute__1.3.8__all.deb-c0392b?style=for-the-badge&logo=debian&logoColor=white)](https://github.com/Redpenguin67/TRANSMUTE/releases/download/v1.3.8/rp-transmute_1.3.8_all.deb)

</div>

---

## 🎯 A cosa serve

Indichi un programma Python, premi «Genera» ed esce il setup.exe per Windows: Transmute prende la cartella dei sorgenti, un pacchetto .deb, un repository GitHub pubblico o un semplice script e lo trasforma in un installatore completo, lavorando anche da LMDE/Debian.

## ✨ Che cosa fa

- 📦 **Cartella, .deb, GitHub, script:** accetta i sorgenti, un .deb Python, una cartella con la struttura di un pacchetto, un indirizzo GitHub (repository, ramo o Release) e uno script .py singolo
- 🔎 **Riconoscimento automatico:** nome, versione, icona, dipendenze e documenti li trova da solo; avvisa se servono programmi da installare a parte e si ferma sui programmi che funzionano solo su Linux
- 🐧 **Da LMDE, senza Windows:** «Prepara Wine» installa una volta sola Python per Windows in un Wine dedicato; su Windows basta Python da python.org
- 📄 **PDF anche su Windows:** se il programma stampa PDF con WeasyPrint, Transmute aggiunge da solo le librerie necessarie
- ✔️ **Prova d'avvio:** prima di creare il setup l'eseguibile viene avviato in modo invisibile; se qualcosa non va si ferma e lo scrive nel log
- 🪟 **Installatore completo:** in italiano, con logo e licenza, cartella in Programmi\Red-Penguin, menu Start con i manuali PDF, icona sul desktop e voce in «App installate»
- 🧹 **Disinstallabile in tre modi:** dal Pannello di controllo, dal menu Start o rilanciando il setup.exe; i dati dell'utente restano
- 🔐 **Impronte:** accanto al setup.exe il file SHA256SUMS.txt e il log completo

## Cosa serve

LMDE 7, Debian 12/13 e derivate con il pacchetto .deb (porta con sé Wine e NSIS). Transmute produce setup per Windows, ma non ne ha uno suo: su Windows si avvia dai sorgenti con start.bat (Python 3.10 o successivo). I setup prodotti funzionano su Windows 10/11 a 64 bit.

## ⬇️ Scarica

Versione **1.3.8** · 🐧 Linux · 🪟 Windows (setup.exe)

| File | Che cos'è |
|---|---|
| [`rp-transmute_1.3.8_all.deb`](https://github.com/Redpenguin67/TRANSMUTE/releases/download/v1.3.8/rp-transmute_1.3.8_all.deb) | 📦 Pacchetto per Linux |
| [`Transmute-1.3.8-setup.exe`](https://github.com/Redpenguin67/TRANSMUTE/releases/download/v1.3.8/Transmute-1.3.8-setup.exe) | 🪟 Setup per Windows |
| [`Transmute_v1.3.8_Scheda.pdf`](https://github.com/Redpenguin67/TRANSMUTE/releases/download/v1.3.8/Transmute_v1.3.8_Scheda.pdf) | 📄 Scheda |
| [`Transmute_v1.3.8_Manuale_Operativo.pdf`](https://github.com/Redpenguin67/TRANSMUTE/releases/download/v1.3.8/Transmute_v1.3.8_Manuale_Operativo.pdf) | 📘 Manuale operativo |
| [`Transmute_Credits.pdf`](https://github.com/Redpenguin67/TRANSMUTE/releases/download/v1.3.8/Transmute_Credits.pdf) | 🏷️ Credits |

Tutti i file sono anche nella [Release v1.3.8](https://github.com/Redpenguin67/TRANSMUTE/releases/tag/v1.3.8); la versione precedente è fra le [Release](https://github.com/Redpenguin67/TRANSMUTE/releases).

## 🚀 Installazione su Linux

Scarica i file nella stessa cartella, apri un terminale lì e installa:
```bash
sudo apt install ./rp-transmute_1.3.8_all.deb
```
Lo trovi nel menu principale, categoria **Red Penguin Software**, o con il comando `rp-transmute`. Si installa sopra la versione precedente: i parametri restano. I documenti sono anche in `/usr/share/doc/rp-transmute/`.

Se la cartella è nella tua home, alla fine apt può scrivere «Lo scaricamento è eseguito come root, ma non in una sandbox…»: è solo un avviso, l'installazione è completa.

## 🪟 Windows

Scarica [`Transmute-1.3.8-setup.exe`](https://github.com/Redpenguin67/TRANSMUTE/releases/download/v1.3.8/Transmute-1.3.8-setup.exe) e avvialo: installa il programma con il suo menu Start; si disinstalla dal Pannello di controllo. Provato su Windows 11.

> [!IMPORTANT]
> **Avviso dell'antivirus.** Alcuni motori antivirus possono segnalare il `setup.exe` o il programma installato
> come sospetti. Sono **falsi positivi**: una reazione frequente ai programmi Python trasformati in eseguibile e
> **non firmati digitalmente**. Confronta l'impronta SHA-256 qui sotto e guarda il referto pubblico di VirusTotal.

| File | SHA-256 | VirusTotal |
|---|---|---|
| `Transmute-1.3.8-setup.exe` | `7ae87ddd50916331308035635471a80ea99279239fad3dfcf4933c1515a198dd` | [Referto](https://www.virustotal.com/gui/file/7ae87ddd50916331308035635471a80ea99279239fad3dfcf4933c1515a198dd) |

- **PowerShell:** `Get-FileHash .\Transmute-1.3.8-setup.exe -Algorithm SHA256`
- Al primo avvio Windows può mostrare *«Windows ha protetto il PC»* (SmartScreen) perché il file non è firmato: verificata l'impronta, scegli **Ulteriori informazioni → Esegui comunque**.

## 🔎 Impronte SHA-256

```
1d24e51a5dc7b8ff8fb44062faa89e097d5d59989e3a6151e4befea42318b3df  rp-transmute_1.3.8_all.deb
7ae87ddd50916331308035635471a80ea99279239fad3dfcf4933c1515a198dd  Transmute-1.3.8-setup.exe
```
Su Linux: `sha256sum <nome del file>`. Ogni nuova versione ha impronte diverse: confronta sempre con questa pagina.

## ⚖️ Uso lecito

> [!WARNING]
> Usa questo programma solo su sistemi, reti e dati di cui sei responsabile o per cui hai un'autorizzazione scritta. L'autore declina ogni responsabilità per un uso non corretto o illegale del software.

---

<div align="center">

⬅️ **[Torna a Red Penguin Software](https://redpenguin67.github.io/)**

<sub>Powered by Red-Penguin 🐧 · licenza MIT · <a href="mailto:IamRedPenguin@proton.me">IamRedPenguin@proton.me</a></sub>

</div>
