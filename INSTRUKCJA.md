# Instrukcja Wdrożenia Systemu Automatyzacji n8n

Gratulacje! Poniżej znajdziesz szczegółowy przewodnik, który krok po kroku pomoże Ci uruchomić kompletny system do automatycznego pozyskiwania leadów. Cały proces podzielony jest na proste etapy.

---

### **Wymagania Wstępne**

Zanim zaczniesz, upewnij się, że masz przygotowane następujące elementy (zgodnie z naszą wcześniejszą rozmową):

1.  **Link do Arkusza Google Sheets** z odpowiednimi kolumnami.
2.  **16-znakowe Hasło do Aplikacji Gmail**, które wygenerowałeś.
3.  **Klucz API do OpenAI** (zaczynający się od `sk-...`).

---

### **Etap 1: Konfiguracja Danych Uwierzytelniających (Credentials) w n8n**

To najważniejszy krok, w którym bezpiecznie dodajesz swoje klucze i hasła do "sejfu" n8n.

1.  Zaloguj się do swojej instancji n8n (`https://stallar.app.n8n.cloud`).
2.  W menu po lewej stronie kliknij **"Credentials"**, a następnie niebieski przycisk **"Add credential"**.
3.  Teraz dodamy trzy różne zestawy danych:

    **A. Dane do Google (dla Sheets i Gmail)**
    *   W polu wyszukiwania wpisz `Google` i wybierz **"Google OAuth2 API"**.
    *   Postępuj zgodnie z instrukcjami na ekranie, aby połączyć swoje **dedykowane konto Gmail**. To standardowy proces logowania i przyznawania uprawnień.
    *   Po pomyślnym połączeniu, n8n zaproponuje nazwę. Zapisz i zamknij.

    **B. Dane do OpenAI**
    *   Ponownie kliknij **"Add credential"**.
    *   Wyszukaj `OpenAI` i wybierz **"OpenAI API"**.
    *   W polu **"API Key"** wklej swój klucz API od OpenAI.
    *   Zapisz i zamknij.

---

### **Etap 2: Import i Konfiguracja Gotowych Workflow**

Teraz zaimportujemy i skonfigurujemy każdy z trzech przygotowanych plików `.json`.

#### **Workflow 1: Wyszukiwanie i Zapisywanie Leadów (`workflow1_get_leads.json`)**

1.  Wróć do głównego widoku **"Workflows"** i kliknij **"Import from File"**. Wybierz plik `workflow1_get_leads.json`.
2.  Zobaczysz zaimportowany workflow. Kliknij na węzeł **"Google Sheets"**.
3.  Po prawej stronie otworzy się panel konfiguracji:
    *   **Credential:** Wybierz z listy swoje właśnie dodane poświadczenie Google.
    *   **Document ID:** Tutaj musisz wkleić ID swojego arkusza. Znajdziesz go w linku do arkusza, np. `.../spreadsheets/d/`**`TO_JEST_TWOJE_ID`**`/edit...`.
    *   **Sheet Name:** Wpisz dokładną nazwę arkusza (zakładki), np. `Arkusz1`.
4.  To wszystko! Kliknij niebieski przycisk **"Save"** w prawym górnym rogu.

#### **Workflow 2: Automatyzacja Pierwszego Kontaktu (`workflow2_first_contact.json`)**

1.  Zaimportuj plik `workflow2_first_contact.json`.
2.  Skonfiguruj następujące węzły:
    *   **Google Sheets (Read):** Tak jak poprzednio, wybierz swoje poświadczenie Google, wklej ID dokumentu i nazwę arkusza.
    *   **OpenAI (Personalize Intro):** W polu **"Credential"** wybierz swoje poświadczenie OpenAI.
    *   **Gmail (Send Email):**
        *   **Credential:** Wybierz swoje poświadczenie Google.
        *   **Personalizacja Treści:** Kliknij w pole **"HTML"**. Zobaczysz szablon wiadomości. Zmień `[Twoje Imię]`, `[Nazwa Twojej Firmy]` itd. na swoje prawdziwe dane.
    *   **Google Sheets (Update 'Sent')** oraz **Google Sheets (Update 'No Email')**: W obu tych węzłach, tak jak poprzednio, wybierz poświadczenie Google, ID dokumentu i nazwę arkusza.
3.  Zapisz workflow.

#### **Workflow 3: Inteligentne Zarządzanie Odpowiedziami (`workflow3_handle_replies.json`)**

1.  Zaimportuj plik `workflow3_handle_replies.json`.
2.  Skonfiguruj węzły:
    *   **Gmail Trigger:** W polu **"Credential"** wybierz swoje poświadczenie Google.
    *   **Google Sheets (Find Lead):** Wybierz poświadczenie, wklej ID dokumentu i nazwę arkusza.
    *   **OpenAI (Categorize Reply):** Wybierz poświadczenie OpenAI.
    *   **Send Notification Email:**
        *   **Credential:** Wybierz swoje poświadczenie Google.
        *   **To:** Zmień adres `TWOJ.GLOWNY.EMAIL@example.com` na **swój prawdziwy, główny adres e-mail**, na który chcesz otrzymywać powiadomienia.
    *   **Wszystkie pozostałe węzły Google Sheets:** W każdym z nich (`Update 'Pozytywna'`, `'Negatywna'`, `'Inna'`) wybierz poświadczenie, ID dokumentu i nazwę arkusza.
3.  Zapisz workflow.

---

### **Etap 3: Testowanie i Aktywacja**

1.  Otwórz **Workflow 1** i kliknij **"Execute Workflow"**, aby ręcznie go uruchomić. Sprawdź, czy w Twoim Arkuszu Google pojawiły się nowe wiersze.
2.  Otwórz **Workflow 2** i również uruchom go ręcznie. Powinien on znaleźć nowe leady, wyszukać ich e-maile i wysłać wiadomości.
3.  Odpowiedz na e-mail wysłany przez automat. Sprawdź, czy **Workflow 3** zareagował – czy status w arkuszu się zmienił i czy otrzymałeś powiadomienie.
4.  Gdy upewnisz się, że wszystko działa, aktywuj każdy z workflow za pomocą przełącznika **"Active"** w lewym górnym rogu edytora.

**Gotowe! Twój system jest teraz w pełni operacyjny.** Będzie działał w tle, automatycznie znajdując dla Ciebie nowych klientów.
