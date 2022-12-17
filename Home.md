# Biblioteca para ataques de sql injection

## 1. Introdução

O objetivo deste projeto é ser uma ferramenta fácil, para fazer testes simples de sql injection de forma simples e com custos zero, para desenvolvedores preocupados em não criar códigos vulneráveis.

## 2. Como usar 

- Primeiro defina a rota da sua API no arquivo [urls-routes.php](https://github.com/CassioVenancio/infector/blob/main/urls-routes.php), deve ficar dentro da chave de array `url`.
- Segundo defina os parâmetros que precisam ser passados na sua rota no mesmo arquivo que vc definiu sua rota, deve estar dentro de `params`, siga o exemplo no próprio código.
- Terceiro defina o tipo de requisição HTTP que será realizada na sua rota, no mesmo arquivo que você está configurando, na chave de array `method`.
- Quarto, tenha docker compose instalado em sua maquina. Suba os containers com o `docker compose up` e entre dentro do container que você subiu, instale as dependências com `composer install`. Depois de instaladas as dependências, pode derrubar os containers.
- Quinto, utilize `php ./start-scan.php` **(precisa ter php instalado na sua maquina)** para começar a exploração de vulnerabilidade.

## 3. Relatório de melhorias que precisam ser feitas em versões futuras.

### 3.1. Melhorar a automatização do código

- Precisa definir uma lógica para conseguir realizar a troca de parâmetros de forma automática, atualmente está sendo feito de forma manual. [Veja](https://github.com/CassioVenancio/infector/blob/main/src/Scripts/SearchUrl.php#L33).
- Precisa adicionar mais código malicioso no arquivo de [payload](https://github.com/CassioVenancio/infector/blob/main/payloads.php#L3)
