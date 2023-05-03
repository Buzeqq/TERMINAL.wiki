<div align="center">

# Realizacja Projektu Informatycznego 2022/2023

## Organizacja i infrastruktura projektu

<table>
  <thead>
    <tr>
      <th align="center" colspan="2">Wielofunkcyjna baza danych do gromadzenia informacji w laboratorium naukowo-badawczym</th>
    </tr>
    <tr>
      <td align="center" colspan="2">
        <i>mul<b>T</b>ifunctional databas<b>E</b> fo<b>R</b> infor<b>M</b>ation gather<b>I</b>ng i<b>N</b> <b>A</b> scientific research <b>L</b>aboratory</i>
      </td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" colspan="2">
      <picture>
      <source srcset="https://user-images.githubusercontent.com/46223928/229259166-1ce9f748-09c8-43f7-869c-b083d848f624.svg" media="(prefers-color-scheme: dark)" width="320" height="294">
      <img src="https://user-images.githubusercontent.com/72215548/230177570-41761d01-35ab-4381-8016-c0a3667b6d59.svg" width="320" height="294">
      </picture>
      </td>
    </tr>
    <tr>
      <td>
        Realizatorzy
      </td>
      <td align="right">
        Anton Delinac <br> 
        Jakub Dajczak <br> 
        Miłosz Chojnacki
      </td>
    </tr>
  </tbody>
</table>

</div>


## Spis treści
1. [Cel dokumentu i jego zakres](#cel-dokumentu-i-jego-zakres)
2. [Opis projektu i produktu](#opis-projektu-i-produktu)
3. [Interesariusze i produkty](#interesariusze-i-użytkownicy)
    - [Promotor — dr hab. inż. Robert Bogdanowicz](#promotor--dr-hab-inż-robert-bogdanowicz)
    - [Konsultant — dr hab. inż. Agnieszka Landowska](#konsultant--dr-hab-inż-agnieszka-landowska)
    - [Prowadzący przedmiot RPI — dr inż. Jakub Miler](#prowadzący-przedmiot-rpi--dr-inż-jakub-miler)
    - [Zespół badawczy korzystający z laboratorium](#zespół-badawczy-korzystający-z-laboratorium)
4. [Zespół](#zespół)
5. [Komunikacja w zespole i z interesariuszami](#komunikacja-w-zespole-i-z-interesariuszami)
6. [Współdzielenie dokumentów i kodu](#współdzielenie-dokumentów-i-kodu)
7. [Narzędzia](#narzędzia)

## Cel dokumentu i jego zakres

Celem dokumentu jest przedstawienie organizacji i infrastruktury projektu. Infrastruktura projektu obejmuje organizację pracy zespołu, komunikację, spotkania, wymianę dokumentów i kodu ze szczególnym uwzględnieniem narzędzi wspomagających.

## Opis projektu i produktu

Wielofunkcyjna baza danych do gromadzenia informacji w laboratorium naukowo-badawczym ma rozwiązać problemy naukowców związanych z rynkiem elektroniki. Ma służyć jako bezpieczne środowisko do przechowywania, przeglądania i zarządzania historycznymi danymi oraz udostępniać przyjazny dla użytkownika interfejs. Produkt docelowy ma również udostępniać możliwość eksportowania danych do plików w formacie csv i xlsx.
Interesariuszami projektu i produktu są promotor, konsultant oraz prowadzący przedmiot RPI, a przede wszystkim badacze, którzy będą na co dzień korzystać z tej bazy danych. Jedynym ograniczeniem realizacji projektu jest liczebność zespołu - 3 osoby, gdyż interesariusze wykazują sporą elastyczność w związku z wyborem technologii.
Ostateczny termin oddania produktu to czas składania prac inżynierskich na Politechnice Gdańskiej, w tym roku to: 16.01. W celu płynnego przepływu realizacji projektu podzielono go na główne etapy:
- Projekt i implementacja bazy danych pomiarowych
- Projekt i implementacja REST API dostępu do danych wraz z podziałem na role użytkowników
- Projekt i implementacja usługi front-end
- Testy

## Interesariusze i użytkownicy
### Promotor — dr hab. inż. Robert Bogdanowicz
Zleceniodawca projektu, osoba nadzorująca zespołem badawczym. Promotor oczekuje, że po zakończeniu projektu, produkt będzie mógł być utrzymywany przez osobę niezwiązaną w realizację projektu.

### Konsultant — dr hab. inż. Agnieszka Landowska
Konsultant, wsparcie projektu od strony informatycznej. Stanowi wspólne medium komunikacyjne pomiędzy grupą informatyków realizujących projekt a promotorem i zespołem badawczym.

### Prowadzący przedmiot RPI — dr inż. Jakub Miler
Wymaga prowadzenia dokumentacji projektu zgodnej z wymaganiami przedmiotu RPI oraz stosowania metodyk prezentowanych na tym przedmiocie.

### Zespół badawczy korzystający z laboratorium
Zespół badawczy korzystających z wielofunkcyjnej bazy danych. Liczebność około 15 osób. Badaczom przypisane zostaną poszczególne uprawnienia względem pełnionych ról. Oczekują od produktu takich możliwości jak:
- import nowych pomiarów do bazy danych,
- przeglądanie historycznych pomiarów z opcjami filtrowania i sortowania na podstawie ich atrybutów,
- export danych do plików z rozszerzeniem csv lub xlsx.

### Zespół korzystający z danych
Poprawność danych, wiarygodność

## Zespół

<table>
  <tbody>
    <tr>
      <th>Osoba</th>
      <td>Anton Delinac</td>
      <td>Jakub Dajczak</td>
      <td>Miłosz Chojnacki</td>
    </tr>
    <tr>
      <th>Nr indeksu</th>
      <td>184673</td>
      <td>184347</td>
      <td>184934</td>
    </tr>
    <tr>
      <th>E-mail</th>
      <td>s184673@student.pg.edu.pl</td>
      <td>s184347@student.pg.edu.pl</td>
      <td>s184934@student.pg.edu.pl</td>
    </tr>
    <tr>
      <th>Umiejętności</th>
      <td>Programowanie C++, Python. Znajomość architektury mikro serwisowej, interfejsu REST API. Doświadczenie w projektowaniu baz danych.</td>
      <td>Programowanie C++, Python, Java, Ruby on Rails, znajomość interfejsów REST API oraz GraphQL. Doświadczenie w projektowaniu baz danych.</td>
      <td>Programowanie Java, Spring, C#, ASP.NET, Typescript, Angular. Znajomość systemu linux, REST API, baz danych SQL. DevOps, CI/CD, Docker.</td>
    </tr>
    <tr>
      <th>Odpowiedzialność</th>
      <td>Projektowanie architektury systemu, rozwój oprogramowania, testy.</td>
      <td>Kontakt z promotorem oraz konsultantem projektu, projektowanie jednolitego interfejsu komunikacyjnego.</td>
      <td>Projektowanie architektury systemu, rozwój oprogramowania, testy.</td>
    </tr>
  </tbody>
</table>

## Komunikacja w zespole i z interesariuszami
- Spotkania zdalne z promotorem co dwa tygodnie realizowane przez aplikację Discord, na przeznaczonym do tego kanale utworzonym przez promotora projektu. 
- Regularna komunikacja tekstowa na kanale Discord z zespołem badawczym oraz promotorem. 
- Ustalanie zadań odbywa się na podczas spotkań i zapisywane są one z wykorzystaniem GitHub Projects. 
- Bezpośrednia komunikacja pomiędzy zespołem deweloperskim odbywa się przez chat w aplikacji Discord.
- Spotkania z prowadzącym projekt z Realizacji Projektu Informatycznego co 2 tygodnie, na uczelni w wyznaczonych godzinach na zajęcia projektowe (czwartki 11:45)

## Współdzielenie dokumentów i kodu
Narzędzie do wersjonowania i współdzielenia kodu: GitHub
- Administrator: Miłosz Chojnacki
- Dostęp przez konsolę użytkownika, przeglądarkę lub aplikację GitHub Desktop
Zarządzanie pracą i zadaniami: GitHub Projects
- Administrator: Miłosz Chojnacki
- Dostęp z poziomu repozytorium GitHub
- Dostęp tylko dla uprawnionych użytkowników 
Współdzielenie dokumentów: GitHub Wiki
- Administrator: Miłosz Chojnacki
- Dostęp tylko dla uprawnionych użytkowników 
- Dostęp z poziomu repozytorium GitHub
- Wersjonowanie dokumentacji automatyczne

[Github](https://github.com/Buzeqq/TERMINAL)

## Narzędzia
- GitHub
- GitHub Projects
- GitHub Wiki
- GitHub Actions
- Google Drive
- Discord
- Visual Studio Code
- GitHub Desktop
- DataGrip


