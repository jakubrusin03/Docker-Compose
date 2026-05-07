# Docker Compose — WordPress + MySQL

## Stack
 Stack wordpress:latest
 - mysql:8.0.27
 - named volume + custom bridge network

## Uruchomienie
  Postawiłem stack dwóch kontenerów przez docker compose. Wordpress na porcie 8080 i MySQL na dane. Wszytskie zmienne zapisalem w pliku .env, oraz komunikacja za pomoca sieci backend. Dodalem healtcheck, zeby Wordpress czekał na DB  

## Czego się nauczyłem
 - Seperacja configu od kodu, hasla zapisalem w .env, a nie w docker-compose.yml.
 - depends_on wymaga zdefinowanego healthcheck na serwisie 
 - Kontenery moga ze soba gadac po naswie serwisu, dzieki temu ze Docker ma wbudowanego DNS
 - docker compose down usuwa kontenery dockera, bez wolumenow. Dane przezywaja restart 
 - docker compose down -v usuwa kontenery razem z wolumenami
 - Dzieki temu ze ustawilem siec recznie, daje to izolacje przez co baza z mojego laba jest widoczna tylko w sieci backend 

## Problemy które napotkałem
 - Znaki specjalne w .env wymadają "" 
 - Mialem problem na starcie z healthcheck:, uzywalem w zlym miejscu.
