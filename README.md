# Magento 2 — Correção da fila de redimensionamento de imagem

Remove o nome de arquivo antigo da fila de redimensionamento do admin. Depois de salvar um produto no admin, o consumer de mídia deixa de falhar com:

```
Cannot resize image ".../pub/media/catalog/product/...jpg" - original image not found
```

| | |
| --- | --- |
| Pacote | `hex-ecommerce/module-fix-image-resize-queue` |
| Módulo | `HEX_FixImageResizeQueue` |
| Versão | 1.0.0 |
| Compatibilidade | Magento Open Source / Adobe Commerce 2.4.x |
| PHP | 8.1 ou superior |
| Licença | OSL-3.0 ou AFL-3.0 (dupla, à escolha de quem usa) |

## O problema

Com o redimensionamento assíncrono de imagem habilitado, o observer do admin `Magento\Catalog\Observer\ImageResizeAfterProductSave` agenda o job de resize com o nome que o arquivo tem naquele instante, dentro de `pub/media/tmp/...`. Logo depois o Magento move e renomeia o arquivo para `pub/media/catalog/product/...`. Quando o consumer executa, o caminho agendado não existe mais e o job falha.

A falha fica mais visível quando já existe um arquivo com o mesmo nome na pasta de destino, porque a renomeação acrescenta sufixo.

## O que o módulo faz

- Adiciona um plugin `around` no observer do admin `ImageResizeAfterProductSave`.
- Recarrega o produto persistido e lê da base os nomes de arquivo da galeria de mídia, que são os finais, depois da movimentação.
- Compara a lista persistida com os dados da galeria antes do save e agenda o resize apenas dos arquivos novos.
- Mantém o comportamento do core para mídia entregue por servidor web ou CDN: quando `CatalogMediaConfig::getMediaUrlFormat()` devolve `IMAGE_OPTIMIZATION_PARAMETERS`, nada é agendado, exatamente como no core.
- Recorre ao observer original quando não há produto ou não há id de produto.

O plugin é registrado apenas em `adminhtml`, porque o problema é específico do fluxo de save do admin.

## Requisitos

- Magento Open Source ou Adobe Commerce 2.4.x
- PHP 8.1, 8.2 ou 8.3
- Redimensionamento assíncrono de imagem habilitado (fila `media.image.resize` em uso)

## Instalação

```
composer require hex-ecommerce/module-fix-image-resize-queue
php bin/magento module:enable HEX_FixImageResizeQueue
php bin/magento setup:upgrade
php bin/magento setup:di:compile
php bin/magento cache:flush
```

Instalação manual: copiar o conteúdo do pacote para `app/code/HEX/FixImageResizeQueue/` e rodar os mesmos comandos, sem a linha do `composer require`.

## Depois de instalar

Salvar no admin um produto com imagem nova e conferir o log do consumer `media.storage.catalog.image.resize`. O job é criado com o caminho final do arquivo e o redimensionamento conclui.

## Configuração

Nenhuma. O módulo não tem configuração no admin.

## Desinstalação

```
php bin/magento module:disable HEX_FixImageResizeQueue
composer remove hex-ecommerce/module-fix-image-resize-queue
```

## Licença

Licença dupla, OSL-3.0 ou AFL-3.0, à escolha de quem usa. Ver `LICENSE.txt`.

## Suporte

Problemas: https://github.com/HEX-Ecommerce-Solutions/HEX_FixImageResizeQueue/issues
