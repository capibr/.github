<p align="center"><img src="https://raw.githubusercontent.com/capibr/.github/main/assets/brand/logo.svg" width="120" alt="Capibr"></p>

<h1 align="center">Capibr</h1>

<p align="center">
  <a href="https://www.npmjs.com/org/capibr"><img src="https://img.shields.io/badge/npm-%40capibr-CB3837?logo=npm&logoColor=white" alt="npm @capibr"></a>
  <a href="https://opensource.org/license/mit"><img src="https://img.shields.io/badge/licen%C3%A7a-MIT-1F9D55" alt="Licença MIT"></a>
  <a href="https://capibr.github.io"><img src="https://img.shields.io/badge/site-capibr.github.io-B0733F" alt="Site capibr.github.io"></a>
</p>

Bibliotecas abertas e sem dependências para o que só existe no Brasil: **validar, formatar e
gerar** CPF, CNPJ alfanumérico, IE dos 27 estados, PIX, boleto, CEP e muito mais. A mesma API em
**TypeScript, PHP, Python e Java**, e todas as linguagens passam pelos mesmos casos de teste.

Quem cuida de tudo é a **Capi**, nossa capivara: tranquila como toda capivara, mas só deixa passar o
que foi validado. A folhinha com o check na cabeça dela é o selo de "conferido".

| Família    | O que cobre                                                                    |
| ---------- | ------------------------------------------------------------------------------ |
| Documentos | CPF, CNPJ, RG, CNH, título de eleitor, PIS, CNS, RENAVAM, placa, certidão e IE |
| Pagamentos | Chave PIX e PIX copia e cola, boleto, conta bancária, bancos e cartão          |
| Fiscal     | Chave de acesso de NF-e e CT-e, NCM e CFOP                                     |
| Endereço   | CEP, estados e municípios do IBGE, DDD, telefone, feriados e dias úteis        |
| Gerador    | Pessoas, empresas, veículos e contas falsas e coerentes, para testes           |

- Hoje: [`safeaccess-identum`](https://github.com/capibr/safeaccess-identum), validação de
  documentos em TypeScript e PHP.
- Os casos que toda linguagem precisa passar ficam no [spec](https://github.com/capibr/spec).
- Falhas de segurança: veja o [SECURITY.md](https://github.com/capibr/.github/blob/main/SECURITY.md).
