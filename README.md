# WKS Ice Cream Shop — Sistema web

Sistema para uma sorveteria: lista de sabores, cadastro, busca e alteração de **clientes premium**, com os dados salvos em banco de dados MySQL.

![Prévia do projeto](preview.webp)

## O que tem no projeto

- Página com os **tipos de sorvete**
- **Cadastro de clientes premium**
- **Busca** e **alteração** de clientes
- Organização em camadas: modelo, DAO, controle e utilitários

## Tecnologias

PHP · MySQL (PDO) · Bootstrap 4 · Composer

## Estrutura

```
php/      → páginas (index, cadastro, busca, alteração, tipos de sorvete)
modelo/   → classe Sorvete
dao/      → conexão e acesso ao banco
controle/ → controle das ações
util/     → padronização dos dados
```

## Como rodar

1. Use um servidor local com PHP e MySQL (por exemplo, **XAMPP**).
2. Crie o banco `sorveteria` no MySQL e ajuste usuário e senha em `dao/conexaobanco.class.php`.
3. Coloque a pasta do projeto em `htdocs` e acesse `php/index.php` no navegador.

> Este projeto precisa de servidor PHP e banco de dados, por isso não tem versão publicada no GitHub Pages.

---
Feito por **Vinicius Lima** · [Portfólio](https://viniciuslimadev.netlify.app) · [LinkedIn](https://www.linkedin.com/in/viniciuslima25/)
