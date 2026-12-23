<div align="center">

<a href="https://capibr.github.io"><img src="https://raw.githubusercontent.com/capibr/.github/main/assets/brand/logo.svg" width="140" alt="Capi, a capivara da Capibr"></a>

<h1>Capibr</h1>

<p><strong>Ferramentas abertas para o que só existe no Brasil.</strong></p>

<p>
Validar, formatar e gerar CPF, CNPJ alfanumérico, IE dos 27 estados, PIX, boleto, CEP e muito
mais. Bibliotecas sem dependências, com a mesma API em TypeScript e PHP, e Python e Java a caminho.
</p>

<p>
<a href="https://capibr.github.io"><img alt="Site" src="https://img.shields.io/badge/site-capibr.github.io-1F9D55?style=flat-square"></a>
<a href="https://capibr.github.io/ferramentas/"><img alt="Ferramentas online" src="https://img.shields.io/badge/ferramentas-online-FFCD2E?style=flat-square"></a>
<a href="https://www.npmjs.com/org/capibr"><img alt="npm @capibr" src="https://img.shields.io/badge/npm-%40capibr-B0733F?style=flat-square"></a>
<a href="https://opensource.org/license/mit"><img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-3A2216?style=flat-square"></a>
</p>

<p>
<a href="https://capibr.github.io/guia/comecar">Começar</a> ·
<a href="https://capibr.github.io/bibliotecas/">Bibliotecas</a> ·
<a href="https://capibr.github.io/ferramentas/">Ferramentas</a> ·
<a href="https://capibr.github.io/spec">Spec</a> ·
<a href="https://capibr.github.io/sobre">Sobre</a>
</p>

</div>

## Por que existe

Todo sistema brasileiro precisa conferir um CPF, montar uma chave PIX ou ler um boleto, e quase
sempre isso vira uma função copiada de fórum, sem teste e diferente em cada linguagem. A Capibr
junta essas regras num lugar só, com fonte oficial para cada uma, e entrega o mesmo comportamento em
todas as linguagens.

## Como é

```ts
import { isValid, format } from '@capibr/cpf';

isValid('529.982.247-25'); // true
format('52998224725'); // '529.982.247-25'
```

```php
use Capibr\Cpf\Cpf;

Cpf::isValidValue('529.982.247-25'); // true
Cpf::formatValue('52998224725');     // '529.982.247-25'
```

## Bibliotecas

| Família             | Prontas no código                                            | A caminho                                      |
| ------------------- | ------------------------------------------------------------ | ---------------------------------------------- |
| Cadastro e empresas | CPF, CNPJ (numérico e alfanumérico), IE dos 27 estados       |                                                |
| Documentos pessoais | Título de eleitor, certidão de nascimento, casamento e óbito | RG                                             |
| Veículos            | CNH, RENAVAM, placa (Mercosul e antiga)                      |                                                |
| Saúde e trabalho    | PIS/PASEP/NIT, CNS                                           |                                                |
| Pagamentos          | Chave PIX, cartão (Luhn e bandeira)                          | PIX copia e cola, boleto, bancos, conta        |
| Fiscal              |                                                              | Chave de acesso de NF-e e CT-e, NCM, CFOP      |
| Endereço e contato  | CEP                                                          | DDD, telefone, estados e municípios do IBGE    |
| Datas e números     |                                                              | Feriados, dias úteis, valor por extenso        |
| Para testes         |                                                              | Gerador de pessoas, empresas e veículos falsos |

Todas estão em pré-lançamento: o código está pronto e testado no
[capibr/br](https://github.com/capibr/br), e a primeira versão no npm e no Packagist sai quando o
conjunto estiver completo.

## O que vale para todas

- **Zero dependências de terceiros:** cada pacote usa só a base comum `@capibr/core` e, quando
  precisa, outro pacote `@capibr`.
- **Mesma API em toda linguagem:** `validate`, `isValid`, `format`, `strip` e `generate`, com os
  mesmos códigos de motivo.
- **Mesmos casos de teste:** toda linguagem roda os casos do [spec](https://github.com/capibr/spec)
  e precisa dar a mesma resposta.
- **Testado de verdade:** 100% de cobertura e teste de mutação no CI, nas duas linguagens.
- **Fonte oficial:** cada regra cita a lei, a resolução ou o manual de onde veio.

## Repositórios

| Repositório                                                        | O que tem                                                     |
| ------------------------------------------------------------------ | ------------------------------------------------------------- |
| [br](https://github.com/capibr/br)                                 | As bibliotecas `@capibr/*` em TypeScript e PHP                |
| [spec](https://github.com/capibr/spec)                             | Os casos de teste que toda linguagem precisa passar           |
| [capibr.github.io](https://github.com/capibr/capibr.github.io)     | O site, com a documentação e as ferramentas online            |
| [safeaccess-identum](https://github.com/capibr/safeaccess-identum) | A biblioteca de documentos que deu origem à Capibr, já no npm |

## Contribuir

Achou uma regra desatualizada, quer um documento novo ou outra linguagem? Abra uma issue no
repositório da biblioteca ou leia o
[guia de contribuição](https://github.com/capibr/br/blob/main/CONTRIBUTING.md). Falhas de segurança
vão por um canal privado: veja a
[política de segurança](https://github.com/capibr/br/blob/main/SECURITY.md).

<p align="center"><sub>Feito no Brasil, com a Capi de óculos escuros cuidando de tudo.</sub></p>
