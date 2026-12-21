# Virtuell laboration: inverterad pendel på vagn

Laborationen går igenom en inverterad pendel på vagn, från fysikalisk modellering till regulatordesign och digital implementering. Notebooken innehåller lösningar, så att du kan följa med och testa begreppen från kursen.

## 1. Installera Miniforge

Ladda ner och installera Miniforge: https://github.com/conda-forge/miniforge

- **Windows:** kör alla kommandon nedan i programmet *Miniforge Prompt*.
- **macOS/Linux:** använd en vanlig terminal och starta om den efter installationen.

## 2. Hämta labben

Du kan hämta labben på två sätt:

- **Utan Git:** klicka på **Code → Download ZIP** och packa upp filen. Mappen heter då `ERE091-laboration-main`.
- **Med Git:**

```bash
git clone https://github.com/adamburman/ERE091-laboration.git
```

## 3. Skapa miljön (görs en gång)

Gå till mappen med labben och skapa miljön:

```bash
cd ERE091-laboration
mamba env create -f environment.yml
```

## 4. Starta labben

```bash
conda activate ere091-laboration
jupyter lab
```

Öppna notebooken i Jupyter Lab och kör cellerna uppifrån och ned.

## Bra att veta

- Figurer och animationer syns inte när notebooken visas på GitHub. Du behöver köra den lokalt.
- Om du vill experimentera kan du först göra en kopia av notebooken. Då har du alltid originalet kvar.
- Om `conda activate` inte fungerar, kontrollera att du använder Miniforge Prompt (Windows) eller har startat om terminalen.
