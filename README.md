#PL=
# PYAI – Lokalny System Sztucznej Inteligencji / Local AI System

**Pyai** to lekki, w 100% lokalny asystent terminalowy napisany w czystym Pythonie (bez zewnętrznych bibliotek). Wykorzystuje wbudowaną bazę danych **SQLite (`a.ai`)**, bezpieczny parser matematyczny (`ast`), izolowane środowiska projektowe oraz wbudowany menedżer pakietów wiedzy z Wikipedii.

---

## Struktura projektu / Project Structure

* `ai.py` – Główny punkt startowy, menu interaktywne oraz parser flag terminalowych / *Main entry point, interactive menu, and CLI flag parser.*
* `silnik.py` – Silnik bazy danych SQLite, kalkulator naukowy oraz moduł tłumaczenia słowo po słowie / *SQLite database engine, scientific calculator, and word-by-word translator.*
* `wiki_manager.py` – Instalator pakietów wiedzy z oficjalnych zrzutów Wikimedia (`.xml.bz2`) / *Knowledge package installer from official Wikimedia dumps.*
* `a.ai` – Lokalna baza danych SQLite przechowująca artykuły, zagadki i słownik PL–EN / *Local SQLite database storing articles, riddles, and the PL–EN dictionary.*

---

## Flagi i komendy terminalowe / CLI Flags & Commands

| Komenda / Command | Opis (Polski) | Description (English) |
| :--- | :--- | :--- |
| `python ai.py` | Uruchamia główne menu interaktywne systemu Pyai. | Launches the main interactive menu of the Pyai system. |
| `python ai.py -freebox` | Uruchamia tryb swobodnej rozmowy i przeszukiwania bazy `a.ai`. | Starts free chat mode and searches the `a.ai` knowledge base. |
| `python ai.py -freebox -eng` | Uruchamia czat z włączonym tłumaczeniem po każdym wyrazie (`wyraz / eng`). | Starts chat mode with word-by-word English translation enabled (`word / eng`). |
| `python ai.py -sandbox "nazwa"` | Tworzy izolowane środowisko robocze o podanej nazwie. | Creates an isolated workspace environment with the given name. |
| `python ai.py wiki -install -pl` | Pobiera i instaluje polską Wikipedię do pliku `a.ai`. | Downloads and installs the Polish Wikipedia into `a.ai`. |
| `python ai.py wiki -install -en` | Pobiera i instaluje angielską Wikipedię do pliku `a.ai`. | Downloads and installs the English Wikipedia into `a.ai`. |
| `python ai.py wiki -install -<kod>` | Instaluje dowolną edycję językową Wikipedii (np. `-de`, `-es`, `-fr`). | Installs any Wikipedia language edition (e.g., `-de`, `-es`, `-fr`). |
| `python ai.py wiki -install -all` | Masowo pobiera i instaluje zestaw głównych języków (`pl, en, de, es, fr, it, uk, ru`). | Batch-downloads and installs the core language pack (`pl, en, de, es, fr, it, uk, ru`). |

---

## Komendy wewnętrzne (wewnątrz trybów) / In-Mode Commands

### Tryb Freebox / Freebox Mode
* `-eng` – Włącza lub wyłącza dopisywanie tłumaczenia angielskiego po każdym słowie / *Toggles word-by-word English translation on or off.*
* `slowo` – Pozwala ręcznie dodać nowe tłumaczenie (PL → EN) do bazy `a.ai` / *Allows manually adding a new translation (PL → EN) to `a.ai`.*
* `exit` – Zamyka tryb Freebox i wraca do menu lub terminala / *Exits Freebox mode and returns to the menu or terminal.*

### Tryb Sandbox / Sandbox Mode
* `historia` – Wyświetla wszystkie komendy zapisane w bieżącej sesji / *Displays all commands recorded in the current session.*
* `zapisz` – Eksportuje logi sesji do pliku `sandbox_<nazwa>.txt` / *Exports session logs to `sandbox_<name>.txt`.*
* `exit` – Zamyka środowisko Sandbox / *Closes the Sandbox environment.*

### Moduł Matematyczny / Math Module
* Obsługiwane operacje / *Supported operations*: `+`, `-`, `*`, `/`, `**` (potęgi / *powers*), `sqrt(x)` (pierwiastek / *square root*), `sin(x)`, `cos(x)`, `silnia(x)` (factorial), stałe `pi` i `e` oraz automatyczna zamiana na ułamki zwykłe (*fractions*).
* `wroc` / `exit` – Wyjście z kalkulatora / *Exit the calculator.*
#ENG=
# PYAI – Local Artificial Intelligence System

**Pyai** is a lightweight, 100% offline terminal assistant written in pure Python (zero external dependencies). It features an embedded **SQLite database (`a.ai`)**, a safe mathematical expression parser (`ast`), isolated project workspaces, and a built-in Wikipedia knowledge package manager.

---

## Project Structure

* `ai.py` – Main entry point, interactive menu, and command-line interface (CLI) flag parser.
* `silnik.py` – Core engine handling SQLite queries, scientific math calculations, natural question parsing, and word-by-word translation.
* `wiki_manager.py` – Knowledge package installer that downloads and unpacks official Wikimedia dumps (`.xml.bz2`) directly into `a.ai`.
* `a.ai` – Local SQLite database storing encyclopedia articles, logic riddles, and the bilingual dictionary.
* `about.md` / `EngAbout.md` – Project documentation files (Bilingual and English).

---

## Command-Line Flags (CLI)

| Command | Description |
| :--- | :--- |
| `python ai.py` | Launches the main interactive menu of the Pyai system. |
| `python ai.py -freebox` | Starts Freebox chat mode to query the `a.ai` knowledge base and teach new facts. |
| `python ai.py -freebox -eng` | Starts Freebox chat mode with word-by-word English translation enabled (`word / eng`). |
| `python ai.py -sandbox "<name>"` | Creates and opens an isolated workspace environment with the specified name. |
| `python ai.py wiki -install -pl` | Downloads and installs the Polish Wikipedia dump into `a.ai`. |
| `python ai.py wiki -install -en` | Downloads and installs the English Wikipedia dump into `a.ai`. |
| `python ai.py wiki -install -<lang>` | Downloads and installs any Wikipedia language edition (e.g., `-de`, `-es`, `-fr`, `-it`). |
| `python ai.py wiki -install -all` | Batch-downloads and installs the core language pack (`pl, en, de, es, fr, it, uk, ru`). |

---

## In-Mode Commands

### Freebox Mode (`-freebox`)
* `-eng` – Toggles live word-by-word English translation (`word / eng`) on or off.
* `slowo` – Prompts you to manually add a new bilingual dictionary entry (`PL -> EN`) into `a.ai`.
* `exit` – Exits Freebox mode and returns to the main menu or terminal.

### Sandbox Mode (`-sandbox`)
* `historia` – Displays all commands and notes recorded during the current session.
* `zapisz` – Exports the current session logs to `sandbox_<name>.txt` inside the project directory.
* `exit` – Closes the Sandbox environment.

### Math Module
* **Supported operators & functions:** `+`, `-`, `*`, `/`, `**` (powers), `sqrt(x)` (square root), `sin(x)`, `cos(x)`, `silnia(x)` (factorial), constants `pi` and `e`, plus automatic conversion to simplified fractions.
* `wroc` / `exit` – Exits the calculator and returns to the main menu.

---

## Quick Start

1. Navigate to the project directory:
   ```bat
   E:
   cd \Users\user\Prosource\AI
   ```
2. Run the assistant:
   ```bat
   python ai.py
   ```

<!--
**Gober2137-2/Gober2137-2** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
