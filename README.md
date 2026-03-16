# 📱 Desafio POO - Modelagem do iPhone

Projeto desenvolvido como solução do desafio de Programação Orientada a Objetos da DIO na trilha Java Básico.

O objetivo é modelar as funcionalidades principais de um iPhone utilizando conceitos de POO como:

- Classes
- Interfaces
- Métodos
- Relacionamento entre objetos

## 📊 Diagrama UML

```mermaid
classDiagram
direction TB

class iPhone

class ReprodutorMusical {
    +tocar() void
    +pausar() void
    +selecionarMusica(String musica)
}

class AparelhoTelefonico {
    +ligar(String numero)
    +atender() void
    +iniciarCorreioVoz() void
}

class NavegadorInternet {
    +exibirPagina(String url)
    +adicionarNovaAba() void
    +atualizarPagina() void
}

iPhone ..|> ReprodutorMusical
iPhone ..|> AparelhoTelefonico
iPhone ..|> NavegadorInternet
