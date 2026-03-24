# senior-assist# Senior Assist

## Descrição

Senior Assist é um aplicativo Android desenvolvido com o objetivo de auxiliar pessoas idosas na realização de tarefas cotidianas de forma simples, segura e independente.

O projeto tem como foco principal a acessibilidade, oferecendo uma interface intuitiva com navegação simplificada e recursos voltados para usuários com pouca familiaridade com tecnologia.

---

## Objetivo

Reduzir a dependência de terceiros em atividades básicas do dia a dia, proporcionando mais autonomia ao usuário.

---

## Funcionalidades

### Solicitação de Transporte

Integração com o aplicativo da Uber por meio de Deep Links, permitindo abrir o aplicativo com informações pré-configuradas.

### Assistente de Pagamento

Guia passo a passo para auxiliar o usuário na realização de pagamentos via PIX, sem integração direta com instituições bancárias.

### Lembretes

Sistema de notificações para gerenciamento de:

* Medicamentos
* Contas
* Compromissos

### Contato de Emergência

Acesso rápido a contatos previamente cadastrados para situações emergenciais.

---

## Tecnologias Utilizadas

* Android Studio
* Kotlin / Java
* XML para construção de interfaces
* Intents para integração com aplicativos externos

---

## Integração com Uber

A integração é realizada através de Deep Links:

```java
Uri uri = Uri.parse("uber://?action=setPickup&dropoff[formatted_address]=Destino");
Intent intent = new Intent(Intent.ACTION_VIEW, uri);
startActivity(intent);
```

---

## Observações

Este projeto encontra-se em estágio inicial (MVP) e prioriza simplicidade e segurança. Integrações diretas com serviços financeiros não foram implementadas nesta fase.

---

## Melhorias Futuras

* Implementação de comandos por voz
* Integração com APIs externas
* Modo de gerenciamento por familiares
* Aprimoramento da interface adaptativa

---

## Autor

Vinicius Garcia

---

## Status

Em desenvolvimento

