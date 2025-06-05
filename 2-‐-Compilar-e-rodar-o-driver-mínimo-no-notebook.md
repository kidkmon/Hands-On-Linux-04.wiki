Descreva quais comandos de terminal você usou para descarregar o driver padrão do esp32

1. `make`
2. `sudo insmod probe.ko`

* Foi alterado o `Makefile` para compilar o `probe.c`.

Descreva brevemente quais comandos de terminal foram necessários para encontrar os ids do smartlamp
1. `lsusb`

* Ao executar o comando é possível encontrar o VendorID e ProductID com essa formatação: `vendorID:productID`
* Foram alteradas as variáveis `VENDOR_ID` e `PRODUCT_ID` no `probe.c`.

Obs: Foi necessário adicionar `0x` no início de ambas IDs, transformando em hex value. 

### Responsáveis
* Arthur Douglas: Ideação, código escrito e transformação do `VENDOR_ID` e `PRODUCT_ID` em Hex value.
* Kid Mendes : Ideação, documentação e código escrito
* Tarcisio Marinho : Ideação, código escrito e commit.
