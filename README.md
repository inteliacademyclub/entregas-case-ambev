# Entregas — Case Ambev × Inteli Academy

Repositório centralizado com as entregas do **Case Ambev (Occasion Intelligence: Pizza + Guaraná Antarctica)**, realizado em parceria entre o **Inteli Academy** e a **Ambev**. As entregas foram enviadas em **27 de novembro de 2026**.

## Sobre o projeto

O case propôs a construção de um **sistema orientado a dados que estima em quais contextos a ocasião Pizza + Guaraná Antarctica é mais provável** e transforma essa estimativa em recomendações estruturadas de ativação. Como não existe base pública que registre diretamente essa ocasião, cada participante montou e documentou a própria base em um **Data Card**, a partir de fontes abertas como a POF/IBGE, o SIDRA, o OpenStreetMap e dados de clima. O pipeline cobre features sem vazamento, um modelo que gera o **Occasion Score**, a explicação dos fatores, um **Decision Engine** com regras explícitas que escolhe a categoria de ativação e uma aplicação funcional (API e app). Cada entrega inclui um vídeo de até 5 minutos com as funcionalidades desenvolvidas.

## Estrutura do repositório

Cada pasta corresponde a um participante e segue a estrutura abaixo:

```text
<nome_do_aluno>/
└── projeto/           → Conteúdo do repositório entregue pelo participante
```

Os vídeos de até 5 minutos informados no formulário de entrega estão relacionados na tabela abaixo.

## Participantes

| Aluno | Pasta | Repositório original | Demonstração |
|---|---|---|---|
| Guilherme Nunes Fernandes e Silva | `guilherme_nunes_fernandes_e_silva/` | [GitHub](https://github.com/gnfes/ambev-occasion-intelligence) | [YouTube](https://youtu.be/GInTFuLZz4E) |
| Pedro Melo | `pedro_melo/` | [GitHub](https://github.com/PedroMelo1910/Case-Ambev) | [YouTube](https://youtu.be/OXuPWZmr52c) |
| Raphaela Rodrigues Luvizotto | `raphaela_rodrigues_luvizotto/` | [GitHub](https://github.com/raphaelaluvi/CaseAmbev) | [YouTube](https://youtu.be/r-D8Go8H9U0) |
| Tiago Gardin Durigon | `tiago_gardin_durigon/` | [GitHub](https://github.com/TiagoGardin/Case-Ambev) | [YouTube](https://youtu.be/TLOblUFbqn8) |
| Vinícius Tavares Castiglia | `vinicius_tavares_castiglia/` | [GitHub](https://github.com/viniciuscastiglia/occasion-intelligence) | [YouTube](https://youtu.be/VyT1pRDkfqs) |

## Como clonar

```bash
git clone https://github.com/inteliacademyclub/entregas-case-ambev.git
```

As instruções de instalação e execução de cada solução, quando fornecidas pelo participante, estão no README de sua respectiva pasta `projeto/`.

## Observações

- O README da entrega de `vinicius_tavares_castiglia/` está em inglês.
- A entrega de `guilherme_nunes_fernandes_e_silva/` reúne o repositório como estava em 8 de dezembro de 2026, com commits posteriores à data de entrega (front em React, personas e chat).
