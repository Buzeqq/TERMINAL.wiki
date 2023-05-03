<div align="center">

# Realizacja Projektu Informatycznego 2022/2023

## Scrum: Backlog produktu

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

<!-- https://user-images.githubusercontent.com/72215548/230177570-41761d01-35ab-4381-8016-c0a3667b6d59.svg -->

</div>

## Spis treści

1. [O projekcie i produkcie](#o-projekcie-i-produkcie)
2. [Persony użytkowników](#persony-użytkowników)
3. [Scenariusz użycia produktu](#scenariusz-użycia-produktu)
4. [Backlog produktu](#backlog-produktu)
5. [Kryteria akceptacji](#kryteria-akceptacji)
6. [Definicja ukończenia](#definicja-ukończenia)

## O projekcie i produkcie

Wielofunkcyjna baza danych do gromadzenia informacji w laboratorium naukowo-badawczym ma rozwiązać problemy naukowców związanych z rynkiem elektroniki. Ma służyć jako bezpieczne środowisko do przechowywania, przeglądania i zarządzania historycznymi danymi oraz udostępniać przyjazny dla użytkownika interfejs. Produkt docelowy ma również udostępniać możliwość eksportowania danych do plików w formacie csv i xlsx.

## Persony użytkowników

### Persona 1

<table>
    <tr>
        <th>Imię i nazwisko</th>
        <td>dr hab. inż. Robert Bogdanowicz</td>
    </tr>
    <tr>
        <th>Rola</th>
        <td>Kierownik laboratorium</td>
    </tr>
    <tr>
        <th>Zaawansowanie w korzystaniu z IT</th>
        <td>Umiejętność korzystania z przeglądarki i arkuszów kalkulacyjnych</td>
    </tr>
    <tr>
        <th>Korzysta z</th>
        <td>Windows, Android, Chrome, Excel
        </td>
    </tr>
    <tr>
        <th>Problemy</th>
        <td>
          <ul>
            <li>Poufne dane pomiarowe przechowywane są na zewnętrznym serwerze</li>
            <li>Brak uwierzytelniania i autoryzacji podczas wprowadzania nowych pomiarów i modyfikowania/usuwania starych pomiarów</li>
          </ul>
        </td>
    </tr>
    <tr>
        <th>Potrzeby</th>
        <td>
          <ul>
            <li>Interfejs w języku angielskim</li>
            <li>Umożliwić uwierzytelnienie każdego członka laboratorium w systemie i w zależności od przydzielonej roli umożliwiać operacje na danych pomiarowych</li>
            <li>Intuicyjne i proste wprowadzanie/modyfikowanie/usuwanie danych pomiarowych</li>
          </ul>
        </td>
    </tr>
</table>

### Persona 2

<table>
    <tr>
        <th>Imię i nazwisko</th>
        <td>Paweł</td>
    </tr>
    <tr>
        <th>Rola</th>
        <td>Członek laboratorium</td>
    </tr>
    <tr>
        <th>Zaawansowanie w korzystaniu z IT</th>
        <td>Umiejętność korzystania z przeglądarki i arkuszów kalkulacyjnych</td>
    </tr>
    <tr>
        <th>Korzysta z</th>
        <td>Windows, iOS, Android, Chrome, Mozilla Firefox, Excel
        </td>
    </tr>
    <tr>
        <th>Problemy</th>
        <td>
          <ul>
            <li>Brak dostępu do poprzednich ustawień urządzeń pomiarowych</li>
            <li>Problematyczne oznaczenia próbek laboratoryjnych</li>
            <li>Utrudniony dostęp offline — wymaga dodatkowego zarządzania danymi</li>
            <li>Utrudnione filtrowanie i sortowanie danych</li>
          </ul>
        </td>
    </tr>
    <tr>
        <th>Potrzeby</th>
        <td>
          <ul>
            <li>Zapisywanie parametrów urządzeń pomiarowych</li>
            <li>Przeglądanie, filtrowanie i sortowanie danych</li>
            <li>Organizacja próbek laboratoryjnych</li>
            <li>Przeglądanie i praca na danych w trybie offline</li>
          </ul>
        </td>
    </tr>
</table>

## Scenariusz użycia produktu

<p>Paweł pracuje w Katedrze Metrologii i Optoelektroniki na Politechnice Gdańskiej i zajmuje się wykonywaniem pomiarów służących diagnostyce obiektów technicznych za pomocą metod elektrycznych i fotonicznych.</p>
<p>Paweł do wprowadzania nowo wykonanych pomiarów zawsze wykorzystywał formularze Google'a. Dane z formularza konwertował następnie do arkusza Excel, gdzie mógł analizować dane za pomocą dostępnych w tym programie funkcji. Dodatkowo, jeśli chciał się wymienić pomiarami ze współpracownikami, wszystkie pliki wysyłał drogą mail'ową.</p>
<p> W celu usprawnienia pracy, Paweł otrzymał od przełożonego dostęp do wielofunkcyjnej bazy danych TERMINAL. Ucieszony z nowego oprogramowania wpisał w pasek URL przeglądarki Chrome adres podany przez szefa. Następnie zalogował się otrzymanym loginem i hasłem, a jego oczom okazał się główny interfejs graficzny aplikacji. Szybko znalazł opcję wprowadzenia nowych pomiarów do systemu. Po wybraniu tej opcji aplikacja zażądała od niego wyboru jednego z projektów, do których miał dostęp. Paweł wybrał więc interesujący go projekt, po czym wprowadził swoje pomiary do wyświetlonej listy parametrów. Ku jego zdziwieniu, kiedy chciał zaakceptować wpisane dane, przy jednym z pól pomiarowych pojawił się komunikat o złej wartości podanej liczby. Stwierdził, że faktycznie źle przepisał pomiar jednego z czynników, który przyjmuje tylko wartości od 0 do 1. Poprawił więc wartość i zaakceptował dane.</p>
<p>Po krótkiej przerwie na kawę, Paweł usiadł do analizy projektu, nad którym pracuje. Kliknął więc w TERMINAL-u opcję analizy, wybrał projekt, a system wyświetlił mu listę pomiarów, gdzie każdy pomiar oprócz swoich podstawowych parametrów zawierał takie informacje jak imię i nazwisko badacza, data wykonania oraz krótki opis od autora. Paweł spędził około godziny na analizowaniu danych, wykorzystując wachlarz możliwości udostępniany przez system, a mianowicie wszelakie funkcje agregujące, grupowanie, sortowanie oraz wizualizacje za pomocą wykresów. Następnie Paweł sporządził raport z wyciągniętymi wnioskami i wysłał go przełożonemu.</p>
<p>Zadowolony z owocnej pracy stwierdził, że korzystając ze starego sposobu, tę samą pracę wykonałby w co najmniej półtorej godziny. Ponadto korzystanie z wielofunkcyjnej bazy danych TERMINAL okazało się o wiele wygodniejsze niż w przypadku złączenia formularzy Googla, Excela oraz maila.</p>

## Backlog produktu

Dla skali priorytetów została zastosowana skala [MoSCoW](https://en.wikipedia.org/wiki/MoSCoW_method):
- `🌋 must have`: element jest niezbędny, bez niego produkt nie ma wartości biznesowe.
- `🏔 should have`: element zwiększa wartość biznesową, lecz nie jest niezbędny.
- `🏕 could have`: element nieznacznie zwiększa wartość biznesową, lecz nie musi być realizowany natychmiast, a stanowi raczej propozycję dla dalszych wydań.
- `🏝 won't have`: element nie zostanie zaimplementowany.

List elementów w backlogu produktu posortowana jest po priorytecie oraz pogrupowana po epikach.

<img width="364" alt="image" src="https://user-images.githubusercontent.com/72215548/230175890-08015654-b369-4524-befc-ce00193eaefa.png">

## Kryteria akceptacji

<img width="510" alt="image" src="https://user-images.githubusercontent.com/72215548/230176350-9ab971b1-dd04-4d86-9797-6a74d12cb561.png">

<img width="510" alt="image" src="https://user-images.githubusercontent.com/72215548/230176570-26ccedf4-572f-41f1-9a88-812e5921e2ca.png">

<img width="510" alt="image" src="https://user-images.githubusercontent.com/72215548/230176729-136ea75a-18dc-4bae-961b-41a90f07a72d.png">

<img width="510" alt="image" src="https://user-images.githubusercontent.com/72215548/230176820-66a01248-faab-4f4b-9e64-f1d1629b360c.png">

Element backlogu uznajemy za gotowy, gdy:
- Napisano kod,
- Napisano testy,
- Kod przetestowano i poprawiono błędy,
- Wykonano testy integracyjne z Przyrostem,
- Kod i testy umieszczono w repozytorium,
- Wszystkie zmiany w kodzie zostały rozpatrzone w code review,
- Zaktualizowano backlog produktu.

## Definicja ukończenia

Produkt uznajemy za gotowy, gdy:
 - [ ] Zostały zaimplementowane najważniejsze funkcjonalności, które zostały zdefiniowane w backlogu produktu,
 - [ ] Produkt został przetestowany przez użytkowników i spełnia wszystkie wymagania,
 - [ ] Produkt został przetestowany przez zespół laboratoryjny i spełnia jego oczekiwania,
 - [ ] Istniejące dane zostały przeniesione do nowego systemu,
 - [ ] Promotor projektu zatwierdził projekt.
