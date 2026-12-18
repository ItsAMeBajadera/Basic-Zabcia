# Basic Zabcia · Schematy procesów

Schematy dotyczą pliku [Basic Zabcia.html](Basic%20Zabcia.html). Strzałka **→** oznacza kolejny krok.

## Co jest pierwsze — okno czy tag?

| Zakres | Tworzenie | Sprzątanie |
|---|---|---|
| Hosty i grupy | Walidacja → **utworzenie okna** → ID | Potwierdzenie → kontrola okna → **usunięcie okna** |
| Itemy | Sprawdzenie DT → **okno z filtrem DT** → ID → **dodanie DT do itemów** | Potwierdzenie zakresu → **usunięcie DT z itemów** → kontrola → **usunięcie okna** |

Ta sama kolejność obowiązuje dla okien jednorazowych i cyklicznych.

> **Przykład**  
> Wpisujesz `serwis-bazy-01` → Zabbix tworzy okno z filtrem `DT=serwis-bazy-01` → zwraca ID okna → aplikacja dopisuje `DT=serwis-bazy-01` do wybranych itemów.  
> Filtr określa, które zdarzenia obejmuje okno. Wcześniejsze problemy mogą pozostać aktywne.

## 1. Logowanie i sesja

| Proces | Kolejność |
|---|---|
| Logowanie | Login i hasło → sprawdzenie adresu API → zamknięcie poprzedniej sesji tego konta, jeśli zapisano token → `user.login` → zapis nowego tokena w przeglądarce → panel i licznik 10 minut |
| Brak potwierdzenia wylogowania | Wstrzymanie nowego logowania → ponowna próba zamknięcia poprzedniej sesji przy kolejnym logowaniu |
| Błąd zapisu nowego tokena | Próba zamknięcia nowej sesji → komunikat na ekranie logowania |
| Zmiana zakładki | Kliknięcie lub klawisze ← / → / Home / End → zapamiętanie formularza → przywrócenie wyborów w docelowej zakładce |
| Wylogowanie | „Wyloguj”, upływ 10 minut lub opuszczenie strony → powrót do logowania i wyczyszczenie formularzy → próba `user.logout` → po potwierdzeniu usunięcie tokena |
| Inna karta | Zmiana lub usunięcie używanego tokena w innej karcie → zamknięcie panelu → komunikat o zakończeniu sesji |

Plik obsługuje logowanie na istniejące konto Zabbixa. Nie zakłada ani nie usuwa kont. Po każdej próbie logowania aplikacja czyści pole hasła.

## 2. Hosty i grupy

**Walidacja**  
Wklej nazwy hostów, adresy IP lub nazwy grup → kliknij „Waliduj hosty” → aplikacja pobiera równolegle hosty i grupy z prawem edycji (`host.get` i `hostgroup.get`) → dopasowuje wpisy → łączy duplikaty.

- **Rozpoznane wpisy** → trafiają do „Wybranych hostów i grup” → można wybrać do 1000 obiektów.
- **Nieznane lub niejednoznaczne wpisy** → zostają w polu → popraw je i ponów walidację albo usuń. Pole musi być puste przed utworzeniem okna.
- **Kliknięcie × przy obiekcie** → wpis wraca do pola → można go poprawić lub usunąć z formularza.

**Okno jednorazowe**  
„Hosty i grupy” → nazwa, początek, koniec i opcjonalny opis → walidacja hostów i grup → „Utwórz okno serwisowe” → sprawdzenie dat i wyboru → `maintenance.create` → ID okna → wyczyszczenie bieżącego formularza. Tagi itemów pozostają bez zmian.

## 3. Itemy

**Wybór itemów**  
„Itemy” → pobranie hostów → wyszukanie po nazwie lub IP → zaznaczenie hostów → pobranie monitorowanych itemów z prawem edycji (`item.get`) → wyszukanie po hoście, nazwie lub kluczu → wybór od 1 do 1000 itemów.

- **„Pokaż więcej”** → kolejne 100 wyników. Itemy wykryte automatycznie przez LLD są tylko do odczytu.
- **Odznaczenie hosta** → jego itemy wypadają z wyboru. **× przy itemie** → usunięcie tego itemu z wyboru.
- **„Wyczyść wybór”** → odznaczenie hostów i itemów. **„Odśwież”** → ponowne pobranie list i sprawdzenie dostępności zaznaczonych obiektów.

**Okno jednorazowe na itemy**  
Nazwa, wartość DT, daty i wybrane itemy → „Utwórz okno dla itemów” → aplikacja wykonuje trzy etapy.

1. **Sprawdzenie** → wyszukuje podaną wartość DT na dostępnych itemach → jeśli wartość jest wolna, sprawdza wybrane itemy i ustala ich hosty.
2. **Utworzenie okna** → wysyła `maintenance.create` dla tych hostów z dokładnym filtrem `DT=wartość` → czeka na jedno poprawne ID okna.
3. **Dodanie tagów** → ponownie odczytuje itemy i ich aktualne tagi → zachowuje pozostałe tagi i dopisuje DT → wysyła `item.update` → sprawdza wszystkie ID itemów → czyści formularz i wyświetla ID okna oraz DT.

## 4. Okna cykliczne

**Ustawienie harmonogramu**  
„Obowiązuje od” i „Obowiązuje do” → rodzaj cyklu → dni i godziny → „Dni do przodu” → podgląd najbliższego wystąpienia.

| Cykl | Ustawienia |
|---|---|
| Codzienny | Co ile dni → godziny |
| Tygodniowy | Co ile tygodni → dni tygodnia → godziny |
| Miesięczny według daty | Miesiące → dzień miesiąca → godziny |
| Miesięczny według dnia tygodnia | Miesiące → pierwszy, drugi, trzeci, czwarty lub ostatni tydzień → dni tygodnia → godziny |

**Kontrola czasu**  
Kliknij cyfry i wpisz wartość albo rozwiń listę strzałką. Klawisz Tab przenosi z godzin do minut. Po wyjściu z pola pojedyncza cyfra dostaje zero z przodu, np. `7` → `07`.

Data → godzina (00–23) → minuta (00–59) → sprawdzenie dat i zmiany czasu → koniec po początku i w przyszłości → minimum 5 minut na wystąpienie → dla cyklu co najmniej jeden start w okresie obowiązywania. Dla cyklu 23:00–01:00 ustaw „Dni do przodu” na **1**.

Formularze, podgląd cyklu i lista okien pokazują czas komputera w formacie 24-godzinnym. [Zabbix uruchamia cykle według strefy serwera](https://www.zabbix.com/documentation/current/en/manual/events/maintenance). Aby godziny zgadzały się z podglądem, ustaw tę samą strefę na komputerze i serwerze.

**„Okna cykliczne” dla hostów i grup**  
Harmonogram → walidacja hostów i grup → opcjonalne zaznaczenie i potwierdzenie „Nie zbieraj danych” → utworzenie jednego okna z regułą powtarzania → ID okna.

**„Okna cykliczne na itemy”**  
Harmonogram → wybór itemów i wartości DT → sprawdzenie DT i itemów → jedno okno z harmonogramem i filtrem DT → ID → jednorazowe dodanie DT do itemów → po całym cyklu ręczne sprzątanie.

> **Koniec terminu nie uruchamia sprzątania.** Tag pozostaje na itemach między wystąpieniami. Usunięcie okna cyklicznego obejmuje cały cykl.

## 5. Sprzątanie

**Wyszukanie okna**  
„Sprzątanie” lub „Odśwież” → pobranie edytowalnych okien przez `maintenance.get` → kolejno zakończone, obowiązujące i zaplanowane → filtrowanie według rodzaju i statusu → wyszukiwanie po nazwie, ID, hoście, grupie lub DT.

Status wynika z dat obowiązywania całego okna. Dla cyklu „Obowiązujące” może oznaczać także przerwę między wystąpieniami. Można sprzątać okna we wszystkich trzech statusach.

**Hosty i grupy · okno bez filtra DT**  
„Sprzątaj” → potwierdzenie → ponowne sprawdzenie okna → `maintenance.delete` → potwierdzenie ID → usunięcie z listy. Hosty, grupy i itemy pozostają w Zabbixie.

**Itemy · okno z filtrem DT**

1. **Ustalenie zakresu** → „Sprzątaj” → sprawdzenie okna → ustalenie hostów, także z grup → wyszukanie dostępnych itemów z pasującym DT, również wyłączonych.
2. **Potwierdzenie** → pokazanie liczby itemów i ewentualnego ostrzeżenia o wspólnym DT → zgoda użytkownika → ponowny odczyt okna i tagów → porównanie listy itemów.
3. **Usunięcie tagów** → usunięcie tylko pasujących par `DT=wartość` → `item.update` → potwierdzenie ID itemów → ponowne wyszukanie DT w tym zakresie.
4. **Usunięcie okna** → gdy nie znaleziono już wskazanego DT, ponowna kontrola okna → `maintenance.delete` → potwierdzenie ID → usunięcie z listy.

> **Zakres sprzątania** zależy od aktualnych hostów i wartości DT. Jeśli ten sam tag trafił później na inny dostępny item w tym zakresie, sprzątanie obejmie także ten item.

## 6. Wyjątki i błędy

| Sytuacja | Dalszy przebieg |
|---|---|
| Wartość DT jest już używana | Tworzenie zatrzymuje się przed zapisem okna → podaj inną wartość DT |
| Brak potwierdzonego ID nowego okna | Brak zapisu tagów → sprawdź listę okien przed ponowną próbą |
| Okno powstało, ale zmian tagów nie wysłano lub Zabbix je odrzucił | Próba usunięcia właśnie utworzonego okna → komunikat z ID i wynikiem próby |
| Wysłano tagi, ale wynik zapisu jest niepewny | Bez automatycznego usuwania okna → sprawdź okno i itemy w Zabbixie |
| Filtr DT jest pusty lub używa „zawiera” | Przycisk „Sprzątaj” jest zablokowany |
| Na dostępnych itemach nie ma wskazanego DT | Pytanie o usunięcie samego okna → zgoda → ponowna kontrola → usunięcie okna, jeśli zakres się nie zmienił |
| Anulowanie, zmiana sprawdzanego zakresu lub pasujący item LLD | Przerwanie sprzątania przed usunięciem okna |
| Brak potwierdzenia usunięcia DT | Aplikacja nie wysyła polecenia usunięcia okna |
| Usunięto DT, ale brak potwierdzenia usunięcia okna | Komunikat z ID → sprawdź okno w Zabbixie. Aplikacja nie przywraca automatycznie tagów. |

<details>
<summary>Indeks funkcji JavaScript według procesu</summary>

| Proces | Funkcje w pliku HTML |
|---|---|
| Połączenie i obsługa operacji | `$`, `apiUrl`, `api`, `withLock`, `run`, `checkSession` |
| Logowanie i sesja | `tokenKey`, `savedToken`, `login`, `showSession`, `updateClock`, `disconnect`, `endSession` |
| Zakładki i formularze | `switchMode`, `restoreDraft`, `resetMaintenance`, `renderMode`, `updateButtons` |
| Walidacja hostów i grup | `hostName`, `normalize`, `splitTargets`, `matchTargets`, `addAlias`, `renderSelected` |
| Wybór hostów i itemów | `loadHosts`, `pruneHostSelection`, `loadItems`, `renderOptions`, `renderChosenItems`, `clearItemSelection` |
| Daty i czas komputera | `addTimeFields`, `setLocalDateTime`, `timeOfDay`, `wallTime`, `localInstants`, `timestamp`, `formatDate` |
| Harmonogram | `addChoices`, `mask`, `numberField`, `recurringRule`, `nextOccurrence`, `windowTiming`, `updateSchedule`, `show` |
| Kontrola ID i tagów | `validId`, `sameIds`, `validTags`, `itemTags` |
| Tworzenie okien | `readChosenItems`, `createWindow`, `createItemWindow` |
| Lista okien | `loadCleanup`, `cleanupRow`, `cleanupStatus`, `renderCleanup` |
| Sprzątanie | `verifyWindow`, `cleanupChanges`, `cleanWindow` |

</details>
