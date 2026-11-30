# Calculadora CBS e IBS

Simulador simples e gratuito dos tributos da **Reforma Tributária do Consumo** (CBS e IBS, LC 214/2025). Roda direto no navegador, em um único arquivo, sem instalar nada e sem enviar dados para lugar nenhum.

**[Abrir a calculadora online](https://brunogladjorge-lang.github.io/calculadora-cbs-ibs/)**

## O que faz

- **Regime Regular**: informe a base de cálculo, a redução (%) e as alíquotas de CBS e IBS (estadual e municipal). A calculadora mostra os valores de cada item e o total.
- **Simples Nacional**: informe a base de cálculo e as alíquotas efetivas de CBS e IBS.
- Vários itens por operação, com opção de adicionar e remover.
- Botão de exemplo para ver tudo funcionando em um clique.
- Funciona offline, é responsivo (celular e computador) e muda para o modo escuro automaticamente.

## Como usar

**Online:** acesse o link acima.

**No seu computador:**
1. Baixe o arquivo `index.html`.
2. Dê dois cliques nele. Ele abre no navegador.

## Exemplo

Serviço de educação de R$ 1.200,00 com 60% de redução, CBS de 8,8% e IBS de 0,05% (estadual) + 0,05% (municipal):

| Tributo | Valor |
|---|---|
| CBS | R$ 42,24 |
| IBS | R$ 0,48 |
| **Total** | **R$ 42,72** |

## Como o cálculo funciona

Para cada item:

```
tributo = base de cálculo × alíquota × (1 − redução)
```

Cada tributo é arredondado para centavos. No Simples Nacional, a redução não se aplica e usa-se a alíquota efetiva informada.

## Limitações

Esta é uma **simulação simplificada**. Ela não:

- consulta as tabelas oficiais (NCM, NBS, classificação tributária);
- calcula o Imposto Seletivo;
- valida regras de cada tipo de operação;
- gera XML ou DANFSe.

Para o cálculo oficial, use as APIs da Receita Federal:
[Regime Regular](https://github.com/ReceitaFederal/calculadora-rtc-regime-regular) e
[Simples Nacional](https://github.com/ReceitaFederal/calculadora-rtc-simples-nacional).

> Ferramenta de apoio, sem vínculo com a Receita Federal ou com o SERPRO. Não substitui a orientação de um contador nem a legislação vigente.

## Tecnologias

HTML, CSS e JavaScript puros, tudo em um arquivo. Sem dependências.

## Contribuindo

Sugestões e correções são bem-vindas. Abra uma *issue* ou envie um *pull request*.

## Licença

[MIT](LICENSE)
