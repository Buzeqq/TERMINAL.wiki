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
      <td align="center" colspan="2"><img src="https://user-images.githubusercontent.com/46223928/229259166-1ce9f748-09c8-43f7-869c-b083d848f624.svg" alt="TERMINAL Logo" width="320" height="294"></td>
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
        <td>Umiejętność korzystania z przeglądarki i akruszów kalkulacyjnych</td>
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
            <li>Umożliwić uwierzytelnienie każdego członka laboratorium w systemie i w zależności od przydzilonej roli umożliwiać operacje na danych pomiarowych</li>
            <li>Intuicyjne i proste wprowadzanie/modyfikowanie/usuwanie danych pomiarowych</li>
          </ul>
        </td>
    </tr>
</table>

### Persona 2

<table>
    <tr>
        <th>Imię i nazwisko</th>
        <td></td>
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
            <li>Utrudniony dostęp offline - wymaga dodatkowego zarządania danymi</li>
            <li>Utrudnione filrtowanie i sotrowanie danych</li>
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
<!-- Opowieści w języku naturalnym o wykorzystaniu powstającego systemu w
docelowym kontekście przez użytkownika w celu rozwiązania jego problemów
- Opisuje pracę z systemem z punktu widzenia użytkownika
- Obejmuje wykorzystanie wielu funkcji systemu w logicznym ciągu dającym
realną wartość użytkownikowi – rozwiązującą jego problem
Dla czytelności w opisie scenariusza można wyróżnić:
- role użytkowników
- dane wejściowe i wyjściowe
- kroki scenariusza
- wykorzystywane usługi systemu
- Powstają poprzez wywiady z użytkownikami lub techniką „burzy mózgów”,
gdy użytkownik nie jest dostępny
- Powinny być zweryfikowane i zatwierdzone przez użytkownika
- Dla danego produktu może być wiele scenariuszy użycia
- Scenariusze stanowią podstawę identyfikacji cech produktu -->
<!-- opowieść w języku naturalnym o wykorzystaniu powstającego produktu w docelowym kontekście
przez użytkowników zamodelowanych przez persony w celu rozwiązania ich problemów, obejmuje
wykorzystanie wielu funkcji systemu/aplikacji w logicznym ciągu dającym realną wartość
użytkownikom, mogą być 2-3 scenariusze -->


## Backlog produktu

Dla skali priorytetów została zastosowana skala [MoSCoW](https://en.wikipedia.org/wiki/MoSCoW_method):
- `🌋 must have`: element jest niezbędny, bez niego produkt nie ma wartości biznesowe.
- `🏔 should have`: element zwiększa wartość biznesową, lecz nie jest niezbędny.
- `🏕 could have`: element nieznacznie zwiększa wartość biznesową, lecz nie musi być realizowany natychmiast, a stanowi raczej propozycję dla dalszych wydań.
- `🏝 won't have`: element nie zostanie zaimplementowany.

List elementów w backlogu produktu posortowana jest po priorytecie oraz pogrupowana po epikach.

<img width="364" alt="image" src="https://user-images.githubusercontent.com/72215548/230175890-08015654-b369-4524-befc-ce00193eaefa.png">

## Kryteria akceptacji

<img width="509" alt="image" src="https://user-images.githubusercontent.com/72215548/230176350-9ab971b1-dd04-4d86-9797-6a74d12cb561.png">
<img width="508" alt="image" src="https://user-images.githubusercontent.com/72215548/230176570-26ccedf4-572f-41f1-9a88-812e5921e2ca.png">
<img width="511" alt="image" src="https://user-images.githubusercontent.com/72215548/230176729-136ea75a-18dc-4bae-961b-41a90f07a72d.png">
<img width="509" alt="image" src="https://user-images.githubusercontent.com/72215548/230176820-66a01248-faab-4f4b-9e64-f1d1629b360c.png">

## Definicja ukończenia

Produkt uznajemy za gotowy, gdy:
 - [ ] Zostały zaimplementowane wszystkie funkcjonalności, które zostały zdefiniowane w backlogu produktu,
 - [ ] Produkt został przetestowany przez użytkowników i spełnia wszystkie wymagania,
 - [ ] Produkt został przetestowany przez zespół laboratoryjny i spełnia jego oczekiwania,
 - [ ] Istniejące dane zostały przeniesione do nowego systemu,
 - [ ] Promotor projektu zatwierdził projekt.
