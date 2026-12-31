<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/logo/logo-escuro.png">
  <img src="docs/logo/logo-claro.png" alt="Conectur" width="220">
</picture>

### Conectando pessoas, cultura e destinos.

Aplicativo para divulgar eventos turísticos de Caraguatatuba (SP), com agenda, mapa e recompensas para quem participa.

**Hackathon IFSP Caraguatatuba 2025**, em parceria com a Secretaria de Turismo do município

[**Abrir protótipo no Figma**](https://www.figma.com/proto/lBgRCEdsznovSE0M4tVgIO/conectur?node-id=10-1122&t=oEWMGwkIRRCeO06d-1) · [**Ler a documentação**](docs/documentacao.pdf)

<br>

<img src="docs/telas/01-inicio.png" alt="Tela de boas-vindas" width="24%">
<img src="docs/telas/04-home.png" alt="Tela inicial com os próximos eventos" width="24%">
<img src="docs/telas/07-evento.png" alt="Página do Festival da Tainha" width="24%">
<img src="docs/telas/08-conquistas.png" alt="Progresso de conquistas e missões" width="24%">

</div>

## O problema

Caraguatatuba promove eventos o ano todo, mas os canais oficiais nem sempre alcançam moradores e turistas. Na pesquisa da equipe sobre a Festa do Morango, **53,6% dos entrevistados não ficaram sabendo do evento** e 14,3% só descobriram ao passar em frente. Quando perguntados se gostariam de receber um prêmio por estar em um evento, 92,9% disseram que sim.

## A solução

- **Agenda e calendário:** eventos organizados por data, com opção de salvar e criar lembretes.
- **Mapa:** eventos próximos ao usuário, filtrados por distância.
- **Página do evento:** datas, endereço, fotos e localização.
- **Compartilhamento:** divulgação do evento por Instagram Stories e WhatsApp.
- **Gamificação:** visitar e divulgar eventos cumpre missões e rende moedas, que são trocadas por cupons e sorteios.

## Telas

Todas as telas abaixo são do protótipo navegável no Figma.

### Acesso

| Boas-vindas | Cadastro | Login |
|:---:|:---:|:---:|
| <img src="docs/telas/01-inicio.png" alt="Boas-vindas" width="240"> | <img src="docs/telas/02-cadastro.png" alt="Cadastro, com CNPJ para empresas" width="240"> | <img src="docs/telas/03-login.png" alt="Login" width="240"> |

### Descoberta de eventos

| Início | Calendário | Mapa |
|:---:|:---:|:---:|
| <img src="docs/telas/04-home.png" alt="Próximos eventos" width="240"> | <img src="docs/telas/05-calendario.png" alt="Calendário de eventos" width="240"> | <img src="docs/telas/06-mapa.png" alt="Mapa com eventos próximos" width="240"> |

### Evento

| Página do evento |
|:---:|
| <img src="docs/telas/07-evento.png" alt="Página do Festival da Tainha" width="240"> |

### Recompensas e perfil

| Conquistas | Loja | Perfil |
|:---:|:---:|:---:|
| <img src="docs/telas/08-conquistas.png" alt="Conquistas e missões" width="240"> | <img src="docs/telas/09-loja.png" alt="Loja com sorteios e cupons" width="240"> | <img src="docs/telas/10-perfil.png" alt="Perfil do usuário" width="240"> |

## Modelagem

<details>
<summary><b>Diagrama de casos de uso</b></summary>
<br>
<img src="docs/diagramas/casos-de-uso.png" alt="Diagrama de casos de uso">
</details>

<details>
<summary><b>Diagrama de classes</b></summary>
<br>
<img src="docs/diagramas/classes.png" alt="Diagrama de classes">
</details>

## Implementação

O protótipo no Figma é a versão mais completa do projeto. Durante o hackathon, a equipe também iniciou o código, que está em dois repositórios:

| Repositório | Tecnologias | Situação |
|---|---|---|
| [FrontConecTur](https://github.com/KauanLeonel/FrontConecTur) | HTML, CSS e JavaScript | Login integrado à API; a tela inicial usa dados fixos |
| [BackConecTur](https://github.com/KauanLeonel/BackConecTur) | Node.js, Express, Prisma e MySQL | API em desenvolvimento, com o banco modelado |

**Próximos passos previstos:** concluir a integração entre front e API, migrar a interface para React Native e integrar as APIs do Instagram e do Google Maps.

## Equipe Juqueriquerê

- [**Arthur de Morais Marques**](https://www.linkedin.com/in/arthur-de-morais-marques-222308306): frontend, apoio no banco de dados e documentação
- [Daniel Patrick de Morais](https://www.linkedin.com/in/daniel-patrick-de-morais)
- [Emilly Samara Vieira Santana](https://www.linkedin.com/in/emillysvsantana)
- [Kauan Edson Leonel Lira](https://br.linkedin.com/in/kauan-leonel-3212112bb)
