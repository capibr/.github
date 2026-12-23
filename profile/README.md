# Capibr

Bibliotecas abertas e sem dependências para o que só existe no Brasil: **validar, formatar e
gerar** CPF, CNPJ alfanumérico, IE dos 27 estados, PIX, boleto, CEP e muito mais. A mesma API em
**TypeScript, PHP, Python e Java**, e todas as linguagens passam pelos mesmos casos de teste.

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
