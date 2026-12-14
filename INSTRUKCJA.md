# OMICS 2026 — przygotowanie środowiska (Docker + JupyterLab)

Na zajęciach pracujemy w gotowym obrazie Dockera `matdawidziuk/omics-genomika:1.2.0`.
Instrukcja jest wspólna dla **Windows**, **Linux** i **macOS** — komendy są identyczne
na wszystkich systemach. Obraz jest przygotowany zarówno dla procesorów Intel/AMD, jak
i Apple (M1–M4) — Docker sam pobierze wersję pasującą do Twojego komputera.

> **Ważne:** wyniki pracy (notatniki, pobrane pliki referencyjne, BAM/VCF) zapisują się
> w folderze na Twoim komputerze — nie znikają po zamknięciu kontenera. Odpowiada za to
> opcja `-v` w kroku 4 i 5.

---

## 0. Zanim zaczniesz — miejsce na dysku

Potrzebujesz co najmniej **20 GB wolnego miejsca**: sam obraz zajmuje ok. 10 GB,
dane pobierane w trakcie zajęć — kolejne 1–2 GB.

---

## 1. Instalacja Dockera

### Windows
1. Zainstaluj [Docker Desktop for Windows](https://docs.docker.com/desktop/install/windows-install/).
   Instalator sam włączy **WSL 2** — jeśli o to poprosi, zgódź się i zrestartuj komputer.
2. Zainstaluj dystrybucję Ubuntu ze sklepu Microsoft Store (albo w PowerShell: `wsl --install -d Ubuntu`).
3. W Docker Desktop: **Settings → Resources → WSL Integration** → włącz przełącznik przy `Ubuntu` → **Apply & Restart**.

Wszystkie komendy z tej instrukcji wpisujesz potem w **terminalu Ubuntu (WSL)**, nie w PowerShell —
powód wyjaśniony w kroku 4.

### macOS
Zainstaluj [Docker Desktop for Mac](https://docs.docker.com/desktop/install/mac-install/).
Pobierz wersję zgodną z procesorem: **Apple silicon** (M1–M4) albo **Intel chip**.
Komendy wpisujesz w aplikacji **Terminal**.

### Linux (Ubuntu)
Zalecany jest **Docker Engine** (nie Docker Desktop) — instalacja zgodnie z
[oficjalną instrukcją](https://docs.docker.com/engine/install/ubuntu/).
Po instalacji dodaj się do grupy `docker`, żeby nie używać `sudo` przy każdej komendzie:

```bash
sudo usermod -aG docker $USER
```

Następnie **wyloguj się i zaloguj ponownie** (albo zrestartuj komputer).

---

## 2. Sprawdź, czy Docker działa

- **Windows / macOS:** uruchom aplikację Docker Desktop i poczekaj, aż ikonka wieloryba
  przestanie się animować (status *Engine running*).
- **Linux:**

  ```bash
  sudo systemctl start docker
  ```

Test — na każdym systemie:

```bash
docker run --rm hello-world
```

Jeśli zobaczysz „Hello from Docker!", wszystko jest w porządku.

---

## 3. Pobranie obrazu

```bash
docker pull matdawidziuk/omics-genomika:1.2.0
```

Pobieranie trwa kilkanaście minut (zależnie od łącza). Zrób to **przed zajęciami**.

> **Masz już obraz `1.1.0`?** Pobierz wersję `1.2.0` — na Macach z procesorem Apple
> działa natywnie (wersja 1.1.0 wymagała emulacji i kernel `omics-genomika` często się
> nie uruchamiał). Starą wersję możesz potem usunąć, żeby zwolnić ok. 10 GB:
> `docker rmi matdawidziuk/omics-genomika:1.1.0`

---

## 4. Pobranie materiałów — **przed każdymi zajęciami**

Ten krok tworzy na Twoim dysku folder `omics-genomika` i pobiera do niego notatniki
z repozytorium kursu. Uruchom go **przed każdymi zajęciami** — jeśli materiały są już
pobrane, komenda tylko zaciągnie najnowsze poprawki.

> **Zrób to przy zamkniętym JupyterLabie** (krok 4 przed krokiem 5). Jeśli podmienisz
> pliki pod działającym JupyterLabem, notatniki otwarte w przeglądarce będą się wieszać
> na ekranie ładowania — wtedy zatrzymaj kontener (`Ctrl+C`), uruchom go ponownie
> i odśwież kartę przeglądarki.

```bash
mkdir -p ~/omics-genomika

docker run --rm \
  -v "$HOME/omics-genomika:/work" -e HOME=/tmp \
  --entrypoint bash matdawidziuk/omics-genomika:1.2.0 \
  -c 'if [ -d /work/git/edugen_pub ]; then git -C /work/git/edugen_pub pull; else git clone https://github.com/IMID/edugen_pub /work/git/edugen_pub; fi'
```

Za pierwszym razem zobaczysz `Cloning into ...`, przy kolejnych `Already up to date.`
albo listę zaktualizowanych plików. Po wykonaniu w `~/omics-genomika/git/edugen_pub/`
powinny być pliki `0-init.ipynb`, `1-fastq_bam.ipynb` i pozostałe notatniki.

Git jest uruchamiany **wewnątrz kontenera**, więc nie musisz mieć go zainstalowanego
na swoim komputerze — wystarczy Docker.

**A co z moimi rozwiązaniami zadań?** Ta komenda ich nie skasuje — git odmawia nadpisania
zmienionych plików. Jeśli edytowałeś notatnik, który w międzyczasie zmienił się także
w repozytorium, krok 4 zatrzyma się komunikatem:

```
error: Your local changes to the following files would be overwritten by merge
```

Wtedy zapisz swoją wersję pod inną nazwą (w JupyterLab *File → Save Notebook As...*),
a potem w terminalu JupyterLab (*File → New → Terminal*) przywróć oryginał i pobierz
aktualizację — w miejsce `NAZWA_PLIKU` wstaw notatnik wymieniony w komunikacie:

```bash
cd ~/work/git/edugen_pub
git checkout -- NAZWA_PLIKU
git pull
```

Najwygodniej jest od razu pracować na własnej kopii notatnika (*Save Notebook As...*
z nazwą typu `1-fastq_bam-moje.ipynb`) — wtedy ten problem w ogóle nie wystąpi.
Wyniki analiz (foldery `sandbox`, `bam`, `vcf` itd.) nie są przez git ruszane.

**Windows (WSL):** folder `~/omics-genomika` znajduje się w systemie plików Ubuntu, nie na
dysku C:. Tak ma być — mount z dysku Windows (`/mnt/c/...`) działa wielokrotnie wolniej,
a na tych zajęciach przetwarzamy pliki wielkości gigabajtów. Żeby dostać się do tych
plików z Eksploratora Windows, wpisz w pasku adresu:

```
\\wsl$\Ubuntu\home\TWOJA_NAZWA_UZYTKOWNIKA\omics-genomika
```

---

## 5. Uruchomienie JupyterLab — **przy każdych zajęciach**

```bash
docker run --rm -it \
  -p 127.0.0.1:8888:8888 \
  -v "$HOME/omics-genomika:/home/jovyan/work" \
  matdawidziuk/omics-genomika:1.2.0 \
  jupyter-lab --ip='*' --NotebookApp.token='' --NotebookApp.password='' \
  --notebook-dir=/home/jovyan/work
```

Co robią poszczególne opcje:

| opcja | znaczenie |
|---|---|
| `-v "$HOME/omics-genomika:/home/jovyan/work"` | podpina folder z Twojego dysku — **dzięki temu wyniki nie znikają** |
| `-p 127.0.0.1:8888:8888` | JupyterLab dostępny tylko z Twojego komputera (logowanie jest wyłączone, więc nie wystawiamy go na sieć) |
| `--rm` | sprząta kontener po zamknięciu; dane są w podpiętym folderze, więc nic nie tracisz |
| `--notebook-dir=/home/jovyan/work` | JupyterLab startuje od razu w folderze z materiałami |

---

## 6. Praca w JupyterLab

1. Otwórz w przeglądarce: <http://localhost:8888/lab>
2. Przejdź do `git/edugen_pub/` i otwórz `0-init.ipynb`.
3. **W prawym górnym rogu sprawdź, czy wybrany jest kernel `omics-genomika`,
   a nie `Python 3`.** Bez tego część komend nie zadziała.

## 7. Zakończenie pracy

W terminalu, w którym działa kontener, naciśnij `Ctrl+C` (na Macu również `Ctrl+C`, nie `Cmd`).
Przy kolejnych zajęciach wykonujesz **krok 4** (pobranie aktualnych materiałów),
a potem **krok 5**. Kroki 1–3 były jednorazowe.

---

## Rozwiązywanie problemów

**`port is already allocated` / `bind: address already in use`**
Port 8888 jest zajęty przez inny program. Uruchom na innym porcie — zmień tylko lewą liczbę:
`-p 127.0.0.1:8889:8888`, a w przeglądarce wejdź na <http://localhost:8889/lab>.

**`Permission denied` przy zapisie plików (tylko Linux)**
Zdarza się, gdy Twój identyfikator użytkownika nie jest równy 1000 (sprawdzisz: `id -u`).
Uruchom wtedy kontener tak:

```bash
docker run --rm -it \
  -p 127.0.0.1:8888:8888 \
  -v "$HOME/omics-genomika:/home/jovyan/work" \
  --user root -e NB_UID=$(id -u) -e NB_GID=$(id -g) -e CHOWN_HOME=yes -e CHOWN_HOME_OPTS=-R \
  matdawidziuk/omics-genomika:1.2.0 \
  start.sh jupyter-lab --ip='*' --NotebookApp.token='' --NotebookApp.password='' \
  --notebook-dir=/home/jovyan/work
```

**JupyterLab startuje, ale folder `git/` jest pusty**
Krok 4 nie został wykonany albo wykonał się na inny folder niż ten z kroku 5.
Powtórz krok 4 i upewnij się, że ścieżka `$HOME/omics-genomika` jest w obu komendach taka sama.
Jeśli komenda kończy się błędem sieci, sprawdź połączenie — materiały pobierane są z GitHuba.

**Chcę zacząć od zera**
Usuń folder z danymi i powtórz krok 4:

```bash
rm -rf ~/omics-genomika
```

**Windows: `docker: command not found` w terminalu Ubuntu**
Nie jest włączona integracja WSL — wróć do kroku 1, punkt 3.

**Mac z procesorem Apple: `GenomicsDBImport` kończy się błędem `Could not load genomicsdb native library`**
Narzędzie GenomicsDBImport z pakietu GATK nie ma wersji dla procesorów Apple. Pliki gVCF
połącz wtedy narzędziem `CombineGVCFs`, a wynik podaj do `GenotypeGVCFs` zamiast `gendb://...`:

```bash
gatk CombineGVCFs -R ref/ref.fasta \
  -V gvcf/mother.g.vcf.gz -V gvcf/father.g.vcf.gz -V gvcf/son.g.vcf.gz \
  -L 20:10,000,000-10,200,000 -O sandbox/trio.g.vcf.gz
gatk GenotypeGVCFs -R ref/ref.fasta -V sandbox/trio.g.vcf.gz -O sandbox/trioGGVCF.vcf
```
