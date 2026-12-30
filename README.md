<p align="center">
  <img src="docs/baner.webp" alt="Dziennik: szybki dziennik elektroniczny napisany w Ruście, widok na komputerze i telefonie" width="100%">
</p>

<p align="center">
  <b>Alternatywa dla Librusa, która otwiera się od razu.</b><br>
  Oceny, frekwencja, plan, terminarz i wiadomości w jednym programie, bez reklam i bez śledzenia.
</p>

<p align="center">
  <a href="#co-potrafi">Co potrafi</a> ·
  <a href="#szybkość">Szybkość</a> ·
  <a href="#bezpieczeństwo">Bezpieczeństwo</a> ·
  <a href="#licencja">Licencja</a>
</p>

> [!IMPORTANT]
> **To repozytorium pokazuje projekt, ale nie zawiera kodu.** Kod źródłowy jest prywatny. Opis i grafiki są tylko do wglądu, a korzystanie z programu wymaga pisemnej zgody autora. Szczegóły są w pliku [LICENSE](LICENSE).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/pulpit-ciemny.webp">
  <img src="docs/pulpit.webp" alt="Pulpit ucznia z dzisiejszym planem i zaznaczoną bieżącą lekcją">
</picture>

## Co potrafi

| Uczeń i rodzic | Nauczyciel | Administrator |
| --- | --- | --- |
| Pulpit z bieżącą lekcją | Temat i obecność na jednym ekranie | Konta z jednorazowym hasłem startowym |
| Oceny, średnie ważone i kalkulator „a gdybym dostał(a)” | Dziennik ocen edytowany jak arkusz | Import uczniów i rodziców z Excela lub CSV |
| Frekwencja i usprawiedliwienia online | Oceny proponowane i klasyfikacyjne | Zastępstwa i odwołane lekcje |
| Plan ze sprawdzianami i zastępstwami | Terminarz klas, uwagi i pochwały | Klasy, przydziały i plan bez kolizji |
| Jedno konto dla kilkorga dzieci | Widok wychowawcy: średnie, obecność, zagrożenia | Ogłoszenia dla szkoły lub klasy |

Każdy ma też wiadomości z potwierdzeniem odczytu, jasny i ciemny wygląd oraz wersję na telefon.

### Oceny wpisuje się jak w arkuszu

Wpisujesz ocenę, wciskasz Enter i jesteś przy następnym uczniu. Zapis i nowa średnia pojawiają się od razu, a każda zmiana zostawia ślad w historii.

<img src="docs/oceny.webp" alt="Dziennik ocen klasy 2B z matematyki">

### Zastępstwa w jednym miejscu

Wybierasz dzień i nieobecnego nauczyciela, a przy każdej lekcji widać tylko osoby, które są wtedy wolne. Zmiana od razu trafia do planu uczniów i rodziców, a zastępca dostaje lekcję na swój pulpit.

<img src="docs/zastepstwa.webp" alt="Planowanie zastępstw za nieobecnego nauczyciela">

### Na telefonie nic nie znika

<img src="docs/telefon.webp" alt="Pulpit, oceny, plan lekcji i frekwencja na telefonie">

<details>
<summary><b>Więcej ekranów</b></summary>
<br>

**Terminarz**
<img src="docs/terminarz.webp" alt="Terminarz miesiąca ze sprawdzianami i kartkówkami">

**Plan lekcji**
<img src="docs/plan.webp" alt="Plan tygodnia z zastępstwami i odwołaną lekcją">

</details>

Osoby i dane na zrzutach są zmyślone.

## Szybkość

| Strona | Po sieci (gzip) | Czas odpowiedzi | Przepustowość |
| --- | ---: | ---: | ---: |
| Pulpit ucznia | 4,5 kB | ok. 3 ms | 1 300 żądań/s |
| Wszystkie oceny | 5,6 kB | ok. 3 ms | 2 300 żądań/s |
| Dziennik ocen klasy | 7,0 kB | ok. 3 ms | 2 800 żądań/s |

Cały CSS waży 9,1 kB, a JavaScript 3,2 kB. Po teście serwer zajmował 31 MB pamięci, a program to jeden plik o rozmiarze 7 MB.

<sub>Pomiar: 4 rdzenie, serwer i generator ruchu (autocannon, 16 połączeń) na tej samej maszynie, szkoła demo ze 141 kontami. Bez opóźnień internetu, więc u użytkownika dojdzie czas sieci.</sub>

Skąd to się bierze: gotowy HTML z serwera zamiast ciężkiej aplikacji w przeglądarce, baza w tym samym procesie i pobieranie strony, gdy tylko najedziesz na odnośnik.

## Bezpieczeństwo

- Hasła są przechowywane wyłącznie jako skróty Argon2id.
- Kolejne nieudane próby logowania są czasowo blokowane.
- Każde żądanie sprawdza, czy ta osoba ma prawo do tych danych. Pilnują tego automatyczne testy.
- Ochrona przed wstrzykiwaniem skryptów i zapisami z obcych stron.
- Żadnych zewnętrznych skryptów, czcionek ani statystyk.

> [!WARNING]
> To wczesna wersja. Przed użyciem z danymi prawdziwych uczniów potrzebne są niezależny audyt, kopie zapasowe i dokumentacja RODO.

## Czego jeszcze nie ma

- przejścia na nowy rok szkolny
- wydruku świadectw i eksportu do SIO
- powiadomień push i e-mail

## Licencja

Copyright © 2026 TheSmOLlix. Wszelkie prawa zastrzeżone. Zawartość tego repozytorium jest [tylko do wglądu](LICENSE).

Chcesz go użyć w szkole albo we własnym projekcie? [Otwórz zgłoszenie](https://github.com/TheSmOLlix/dziennik/issues) i opisz, do czego. Bez pisemnej zgody odpowiedź brzmi „nie”.

<sub>Projekt niezależny, niezwiązany z firmą Librus. „Librus” jest znakiem swojego właściciela i pojawia się tu wyłącznie dla porównania. Czcionka Atkinson Hyperlegible Next: [SIL Open Font License 1.1](licencje/FONT-LICENSE.txt). Ikony Material Symbols: [Apache License 2.0](licencje/ICONS-LICENSE.txt).</sub>
