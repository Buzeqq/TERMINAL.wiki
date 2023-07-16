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

## Domena

### Pomiary

- Każdy ``Pomiar`` składa się z jednego lub więcej ``Etapów``, z jednego lub więcej ``Projektu``, z jednego lub więcej ``Tagów``, ``Czasu Stworzenia`` oraz ``Komentarza``.
- Nowe ``Pomiary`` mogą być tworzone przez ``Użytkowników`` z ``Pozwoleniem`` na tworzenie nowych ``Pomiarów``.
- Możliwość edytownia ``Pomiarów`` ma tylko ``Administrator``.
- Dla każdego z ``Etapu`` istnieje zbiór ``Parametrów``, który może zostać ręcznie wprowadzony, lub wybrany z pre-definiowanych ``Przepisów``.
- Każdy ``Przepis`` składa się z ``Nazwy`` oraz ``Etapów`` dla których pre-definiuje ``Parametry``.

### Projekty

- Każdy ``Projekt`` zawiera zbiór ``Pomiarów``.
- Nowe ``Projekty`` może tworzyć tylko ``Administrator``.
- ``Projekt`` może zostać zamknięty przez ``Administratora``. Do zamkniętego ``Projektu`` nie można dodawać nowych pomiarów.

### Parametry

- ``Parametr`` może być ``Parametrem Liczbowym`` albo ``Parametrem Tekstowym``.
- Każdy ``Parametr Tekstowy`` posiada listę dozwolonych wartości, którą można edytować.
- ``Parametry Liczbowe`` posiadają ``Jednostkę``, ``Główne wartości`` oraz ``Skok Wartości``. ``Skok Wartości`` określa różnicę pomiędzy kolejnymi prawidłowymi wartościami ``Parametru Liczbowego``.
- Jeżeli to możliwe każdy ``Parametr`` powinien posiadać sposób walidacji.

### Synchronizacja

- ``Użytkownicy`` pracujący z aplikacją offline tworzą ``Zmiany``, które nie są synchronizowane z wspólnym źródłem danych. ``Zmiany`` dokonywane są tylko na ``Pomiarach``, czyli tworzenie, usuwanie, aktualizowanie.
- ``Zmiana`` posiada trzy etapy: ``Niezsynchronizowana``, ``Konfiktująca`` oraz ``Zsynchronizowana``. ``Zmiana Niezsynchronizowana`` to ``Zmiana``, która nie jest wprowadzona do wspólnego źródła danych. ``Zmiana Konfliktująca`` to ``Zmiana``, która została wprowadzona dla istniejącego już ``Pomiaru``, którego stan w momencie aktualizowania nie był aktualny. ``Zmiana Zsynchronizowana`` to zmiana, która został wprowadzona do głównego źródła danych.
- ``Zmiany Konfliktujące``, powinny zostać rozwiązane, czyli wybranie wspólnej wersji aktulnego stanu ``Pomiaru`` przez ``Administratora``.

### Administracja

- ``Administrator`` może tworzyć nowe ``Projekty``.
- ``Administrator`` może rozwiązywać powstałe ``Zmiany Konfliktujące``.
- ``Administrator`` może zatwierdzać ``Rejestrację`` nowych ``Użytkowników`` oraz nadawć im ``Role``.

### Uwierzytelnienie i Autoryzacja

- Każdy ``Administrator`` i ``Badacz`` jest ``Użytkownikiem``.
- Każdemu użytkownikowi przypisana jest jedna lub więcej ``Rola Użytkownika``.
- Każda ``Rola Użytkownika`` zawiera zbiór ``Pozwoleń``. ``Pozwolenie`` określa czy ``Użytkownik`` ma pozwolenie do wykonanie danej akcji.
- Aby zostać ``Użytkownikiem`` wymagana jest wcześniejsza ``Rejetracja``, którą zatwierdza ``Administrator``.

## Architektura
