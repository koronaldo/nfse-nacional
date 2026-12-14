# NFSe Padrão Nacional

Pacote para geração de NFSe Padrão Nacional (https://www.nfse.gov.br/) usando componentes NFePHP (https://github.com/nfephp-org).

Este pacote foi desenvolvido para atender algumas das minhas necessidades, implementei o que utilizei e a toque de caixa. Se quiser colaborar envie seu PR.

**Em desenvolvimento. Use por sua conta e risco.**

## Install

**Este pacote é desenvolvido para uso do [Composer](https://getcomposer.org/), então não terá nenhuma explicação de instalação alternativa.**

```bash
composer require hadder/nfse-nacional
```


### Serviços implementados
- consultarNfseChave
- consultarDpsChave
- consultarNfseEventos
- consultarDanfse
- enviaDps
- cancelaNfse

### IBS/CBS (Reforma Tributária)
A DPS suporta o grupo `IBSCBS` do leiaute v1.01 (NT SE/CGNFS-e nº 004/2025 e 007/2026), conforme os esquemas
XSD oficiais `esquemas-xsd-v1.01-20260209` em `storage/schemes`: `finNFSe`, `indFinal`, `cIndOp`, `tpOper`, `gRefNFSe`,
`tpEnteGov`, `indDest`, `dest`, `imovel`, `valores/gReeRepRes` e `valores/trib/gIBSCBS` (`CST`, `cClassTrib`,
`cCredPres`, `gTribRegular`, `gDif`). Veja o exemplo em `exemples/MakeDps.php`.

O leiaute v1.02 (NT 009, endpoint `/v2`) ainda não é suportado.

## Requerimentos
- PHP 7.3+ (branch `php7`) ou PHP 8.2+
- ext-zlib
- ext-openssl
- ext-dom
- ext-curl

## FAQ - E999 - Erro não catalogado
Podem existir diversos motivos para esse erro ocorrer, já que ele se refere a uma falha não catalogada pela própria Receita, incluindo erros de servidor (500) e outros problemas aleatórios.

Vale mencionar que, no ambiente de **homologação**, esses erros costumam aparecer sem motivo algum, enquanto no ambiente de **produção** a nota normalmente é emitida sem problemas.

Como a Receita só atualiza suas APIs quando está inspirada, listamos abaixo as causas mais comuns com base nos relatos que já recebemos:

- CPF/CNPJ do **prestador** não existente/cadastrado/habilitado na NFSe Nacional/Prefeitura;
