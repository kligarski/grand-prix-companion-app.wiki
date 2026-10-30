## Wireframes

<img alt="grand_prix_companion_app_wireframes" src="https://github.com/user-attachments/assets/2d4d6b07-8c7b-46c8-9472-d76e46bbb906" />

## Design

### Onboarding

Przy pierwszym uruchomieniu aplikacji, użytkownik jest pytany o wyróżnionego kierowcę.

| iOS | Android |
|---|---|
| <img width="auto" height="800" alt="obraz" src="https://github.com/user-attachments/assets/16db584c-2211-4630-9553-25defbe75299" /> | <img width="auto" height="800" alt="obraz" src="https://github.com/user-attachments/assets/9d54a62f-4e9b-4a20-b019-eb3b8a8c8da9" /> |

### Główny ekran

Widok pokazuje informacje o aktualnym sezonie: harmonogram najbliższych zawodów, statystyki kierowców i zespołów, z zaznaczonym wybranym kierowcą. Opcja "Spoiler" pozwala schować wyniki, jeśli użytkownik jeszcze nie widział transmisji.

| iOS | iOS (jasny) | Android | Android (jasny) |
| --- | --- | --- | --- |
| <img width="300" height="auto" alt="obraz" src="https://github.com/user-attachments/assets/7f7c8099-d25e-44d7-8f36-10c0c371d15a" /> | <img width="300" height="auto" alt="obraz" src="https://github.com/user-attachments/assets/2c60b754-25e9-4047-b1e8-3c24c966c121" /> | <img width="300" height="auto" alt="obraz" src="https://github.com/user-attachments/assets/35556784-8899-421a-9358-3449aee2da55" /> | <img width="300" height="auto" alt="obraz" src="https://github.com/user-attachments/assets/f83c93ab-cb0a-4c44-a156-88423401dca4" /> |

### Widok wyścigu

Widok pokazuje aktualny stan wyścigu. Sekcja pod nagłówkiem składa się z widgetów które wyświetlają najważeniejsze tymczasowe informacje do podglądu: żółte flagi, okrążenie, race control. Akcje w nagłówku pozwalają na sychronizowanie się z transmisją na żywo.

Na środku ekranu wyświetlana jest miniaturka toru. Pokazuje aktualne pozycje kierowców na torze. Klinięcie w nią rozszerza widok i pozwala obrócić, powiększyć za pomocą gestów.

Sekcja na dole jest rozszerzalna. Wyświetla statystyki kierowców, czasy sekcji i odległość od lidera. Kliknięcie na kierowcę wyświetla więcej detali. Sekcję można rozwinąć aby zobaczyć informacje o wszystkich kierowcach (scroll).

Do stopki przypięty jest widok z wyróżnionym kierowcą, ciągle widoczny.

| iOS | iOS (jasny) | Android | Android (jasny) |
| --- | --- | --- | --- |
| <img width="300" height="auto" alt="obraz" src="https://github.com/user-attachments/assets/cac53382-3ac4-493b-a60f-3af8cb39cd96" /> | <img width="300" height="auto" alt="obraz" src="https://github.com/user-attachments/assets/dd438613-0000-4db6-abdb-ddb051dd05be" /> | <img width="300" height="auto" alt="obraz" src="https://github.com/user-attachments/assets/b3b03fcb-94f2-4592-9924-08ca399481a7" /> | <img width="300" height="auto" alt="obraz" src="https://github.com/user-attachments/assets/4fcdd2eb-7ebd-4889-b315-3cbc2bacd35e" /> |

### Race Control

Ekran modalny wyświetlany po kliknięciu widgetu Race control. Listuje wszystkie komunikaty które pojawiły się w wyścigu.

| iOS | Android |
|---|---|
| <img width="auto" height="1000" alt="obraz" src="https://github.com/user-attachments/assets/c1108adc-d30f-47de-81a5-9dd02eb00dfe" /> | <img width="auto" height="1000" alt="obraz" src="https://github.com/user-attachments/assets/3490813a-2067-4197-8a90-92f0cd8970d1" /> |

### Synchronizacja

Ekran modalny wyświetlany po kliknięciu przycisku w nagłówku. Pozwala na cofnięcie się w czasie transmisji i ponowne zsynchronizowanie.

| iOS | Android |
| --- | --- |
| <img width="auto" height="1000" alt="obraz" src="https://github.com/user-attachments/assets/5b8c44ae-3180-40c2-ab0f-b144ff9ca858" /> | <img width="auto" height="1000" alt="obraz" src="https://github.com/user-attachments/assets/43af51a0-6813-4e28-bdab-39d3c623d85c" /> |

### Sektory

Ekran modalny wyświetlany po kliknięciu w sektor na mapie. Pokazuje informacje o sektorze: aktualne najlepsze czasy, którzy kierowcy się w nim znajdują, flagi.

| iOS | Android |
| --- | --- |
| <img width="auto" height="1000" alt="obraz" src="https://github.com/user-attachments/assets/e4618f3c-594a-4d0b-9ccd-4f7da67715af" /> | <img width="auto" height="1000" alt="obraz" src="https://github.com/user-attachments/assets/ac2f6ce6-cb6f-4469-80a7-8b9bd1ccfa47" /> |

### Asystent AI

Panel asystenta, wyświetlany po kliknięciu przycisku w nagłówku. Asystent jest modelem on-device, który jest w stanie odpowiadać na pytania dotyczące aktualnego wyścigu, np: "Kiedy kierowca X ostatni raz zjechał do pit stopu?".

| iOS | Android |
| --- | --- |
| <img width="auto" height="1000" alt="obraz" src="https://github.com/user-attachments/assets/0a5277a0-153a-44d5-ad8c-d6b6b29afd37" /> | <img width="auto" height="1000" alt="obraz" src="https://github.com/user-attachments/assets/d2a85009-2620-426e-9df9-010d46253f4e" /> |

### Ustawienia

Ekran ustawień jest wyświetlany po kliknięciu przycisku z zębatką na Ekranie głównym.

| iOS | Android |
| --- | --- |
| <img width="400" height="auto" alt="obraz" src="https://github.com/user-attachments/assets/146153b5-9970-43f8-aa3a-adadf7e6c893" /> | <img width="400" height="auto" alt="obraz" src="https://github.com/user-attachments/assets/2a8d4e48-14f6-4092-bb23-cf021e7c6166" /> |

### iOS Live Updates

Podstawowe informacje wyświetlane są w ramach Dynamic Island oraz na ekranie blokady.

<img width="2245" height="1325" alt="obraz" src="https://github.com/user-attachments/assets/2b5784dd-6614-4a8b-86d6-e8c86c06d051" />

### Android Live Updates

Podstawowe informacje wyświetlane są w górnym pasku oraz na ekranie blokady.

<img width="1765" height="1285" alt="obraz" src="https://github.com/user-attachments/assets/da98ddb0-cd65-4501-8495-c38fa5799b04" />
