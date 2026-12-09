# Czuła Położna

Strona jest generowana przez `python build.py` do katalogu `_site/`.
Treści podstron usług edytuje się w `data/site.json` w polu `service_pages`.
Wspólny szablon znajduje się w `templates/service.html`.

- `card_link_label` określa tekst linku widocznego po rozwinięciu kafelka.
- `related_services` zawiera identyfikatory usług, do których prowadzą linki z podstrony.
- `illustration` wskazuje grafikę podstrony w katalogu `assets/` w formacie 4:3.
  `illustration_alt` zawiera jej opis alternatywny.
- `price_name` i `package_names` wskazują pozycje wspólnego cennika `prices`.
  Podstrona bez pola `price_name` wyświetla się bez panelu z ceną.
  Pola `price_duration` i `price_travel` pozwalają dostosować informacje o czasie i dojeździe do danej usługi.
  `settings.show_prices` steruje widocznością cen na stronie głównej i podstronach oraz w ich danych strukturalnych.
