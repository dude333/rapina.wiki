## O que é o rapina?

Rapina é um programa feito na linguagem [Go](https://golang.org/), pode 
ser compilado em uma série de processadores e sistemas operacionais, e tem como
objetivo coletar uma série de dados das empresas de capital aberto listados na
bolsa do Brasil, bem como de FIIs, dos sites da [B3](http://www.b3.com.br) e
da [CVM](http://dados.cvm.gov.br/). 

## Para que serve o rapina?

* Para conhecer a saúde financeira das empresas através de seus balanços anuais e trimestrais.
* Para comparar estes dados entre as empresas do mesmo setor.
* Para conferir a distribuição dos rendimentos e de seu [*yeld*](https://fiis.com.br/artigos/dividend-yield-fiis/) na *data com* de cada distribuição. `[em implementação]`

## Como usar o rapina

Uso básico para baixar o programa e criar um relatório de uma empresa:

1. Baixar o programa do último release: https://github.com/dude333/rapina/releases/latest

2. Mover o executável para uma pasta de trabalho (por exemplo, C:\rapina no Windows, ou ~/rapina no Linux ou macOS).

3. *Opcional:* renomear o executável para rapina.exe (no Windows) ou rapina (Linux e macOS), por exemplo:

       Windows:
       C:\rapina> ren rapina-v0.13.1-windows-4.0-amd64.exe rapina.exe

       Linux/macOS:
       C:\rapina> ren rapina-v0.13.1-linux-amd64 rapina

4. Atualizar o banco de dados (mandatório para a primeira vez que for usar o programa):

        rapina update

   * Nota: Chamar o programa usando o nome completo do executável. No linux é necessário incluir o `./` ao chamá-lo: `./rapina...`.

5. Gerar o relatório:

        rapina report ambev 

   * A planilha com os dados será criada na sub-pasta `reports`.

### FII

A implementação dos relatórios de FII está em andamento, mas já é possível mostrar os rendimentos, cotação no dia da distribuição e yeld (contudo, ainda não está disponível na área de releases).

Para mostrar o relatório, basta rodar o seguinte comando:

        rapina fii rendimentos -n 6 knpi11

onde `-n` = número de meses a serem mostrados, a partir do mais recente.