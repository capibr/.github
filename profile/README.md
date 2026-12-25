<div align="center">

<a href="https://capibr.github.io"><img src="https://raw.githubusercontent.com/capibr/.github/main/assets/brand/logo.svg" width="140" alt="Capi, a capivara da Capibr"></a>

<h1>Capibr</h1>

<p><strong>Ferramentas abertas para o que só existe no Brasil.</strong></p>

<p>
Validar, formatar e gerar CPF, CNPJ alfanumérico, IE dos 27 estados, PIX, boleto, CEP e muito
mais. Bibliotecas sem dependências, com a mesma API em TypeScript, PHP, Python e Java, além de uma
linha de comando e um plugin do Faker.
</p>

<p>
<a href="https://capibr.github.io"><img alt="Site" src="https://img.shields.io/badge/site-capibr.github.io-1F9D55?style=flat-square"></a>
<a href="https://capibr.github.io/ferramentas/"><img alt="Ferramentas online" src="https://img.shields.io/badge/ferramentas-online-15402A?style=flat-square"></a>
<a href="https://capibr.github.io/bibliotecas/"><img alt="Status: pré-lançamento" src="https://img.shields.io/badge/status-pr%C3%A9--lan%C3%A7amento-B0733F?style=flat-square"></a>
<a href="https://opensource.org/license/mit"><img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-0E2A1B?style=flat-square"></a>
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
import { format, isValid } from '@capibr/cpf';

isValid('529.982.247-25'); // true
format('52998224725'); // '529.982.247-25'
```

```php
use Capibr\Cpf\Cpf;

Cpf::isValidValue('529.982.247-25'); // true
Cpf::formatValue('52998224725');     // '529.982.247-25'
```

```python
from capibr import cpf

cpf.is_valid("529.982.247-25")  # True
cpf.format("52998224725")       # '529.982.247-25'
```

```java
import io.github.capibr.cpf.Cpf;

Cpf.isValid("529.982.247-25"); // true
Cpf.format("52998224725");     // "529.982.247-25"
```

```sh
capibr validar cpf 529.982.247-25   # 529.982.247-25: válido (UF ES-RJ)
```

## Bibliotecas

São 29 pacotes (a base `core` e 28 de documentos, tabelas e utilidades), cada um em TypeScript
(`@capibr/<nome>` no npm), PHP (`capibr/<nome>` no Packagist), Python (`capibr-<nome>` no PyPI) e
Java (`io.github.capibr:capibr-<nome>` no Maven Central):

| Família             | Prontas no código                                                                                             |
| ------------------- | ------------------------------------------------------------------------------------------------------------- |
| Cadastro e empresas | CPF, CNPJ (numérico e alfanumérico), IE dos 27 estados                                                        |
| Documentos pessoais | RG e CIN, título de eleitor, certidão de nascimento, casamento e óbito                                        |
| Veículos            | CNH, RENAVAM, placa (Mercosul e antiga)                                                                       |
| Saúde e trabalho    | PIS/PASEP/NIT, CNS                                                                                            |
| Pagamentos          | Chave PIX, Pix copia e cola, boleto, agência e conta, cartão (Luhn e bandeira), bancos (participantes do STR) |
| Fiscal              | Chave de acesso de NF-e, NFC-e, CT-e, MDF-e e outros, NCM, CFOP                                               |
| Endereço e contato  | CEP, telefone, DDD, estados e municípios do IBGE                                                              |
| Datas e números     | Feriados, dias úteis, valores por extenso                                                                     |
| Para testes         | Gerador de pessoas, empresas, veículos e cartões falsos e coerentes                                           |

E duas ferramentas em volta deles: a linha de comando
[`capibr`](https://capibr.github.io/bibliotecas/cli) (`@capibr/cli`, em JavaScript) e o
[plugin do Faker](https://capibr.github.io/bibliotecas/faker) (`@capibr/faker` e
`capibr/faker-provider`, em JavaScript e PHP).

Tudo está em pré-lançamento: o código está pronto e testado no
[capibr/br](https://github.com/capibr/br), e a primeira versão no npm, no Packagist, no PyPI e no
Maven Central sai quando o conjunto estiver completo. Enquanto isso, as
[ferramentas online](https://capibr.github.io/ferramentas/) rodam esse mesmo código no navegador.

## O que vale para todas

- **Zero dependências de terceiros:** cada pacote usa só a base comum `core` e, quando precisa,
  outro pacote Capibr.
- **Mesma API em toda linguagem:** `validate`, `isValid`, `format`, `strip` e `generate`, com os
  mesmos códigos de motivo (no Python, com os nomes em `snake_case`).
- **Mesmos casos de teste:** as quatro linguagens rodam os casos do
  [spec](https://capibr.github.io/spec) e precisam dar a mesma resposta.
- **Testado de verdade:** 100% de cobertura e teste de mutação no CI, nas quatro linguagens.
- **Fonte oficial:** cada regra cita a lei, a resolução ou o manual de onde veio.

## Repositórios

| Repositório                                                        | O que tem                                                                    |
| ------------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| [br](https://github.com/capibr/br)                                 | Os 29 pacotes em TypeScript, PHP, Python e Java, a CLI e o plugin do Faker   |
| [spec](https://github.com/capibr/spec)                             | Os casos de teste que toda linguagem precisa passar                          |
| [capibr.github.io](https://github.com/capibr/capibr.github.io)     | O site, com a documentação e as ferramentas online                           |
| [safeaccess-identum](https://github.com/capibr/safeaccess-identum) | A biblioteca de documentos que deu origem à Capibr, já no npm e no Packagist |

## Contribuir

Achou uma regra desatualizada ou quer um documento novo? Abra uma issue no repositório da
biblioteca ou leia o [guia de contribuição](https://github.com/capibr/br/blob/main/CONTRIBUTING.md).
Falhas de segurança vão por um canal privado: veja a
[política de segurança](https://github.com/capibr/br/blob/main/SECURITY.md).

<p align="center"><sub>Feito no Brasil, com a Capi de óculos escuros cuidando de tudo.</sub></p>
