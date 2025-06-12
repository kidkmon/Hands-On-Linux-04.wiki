Descreva a sua implementação.

1. Adicionar um novo loop para ler os próximos buffers do usb.

Descreva as dificuldades para tratar com o buffer e string em baixo nivel.

* Entendimento de como a leitura do buffer funciona.
  *  Nem todas as vezes o valor do buffer irá conseguir ler na primeira tentativa, pois podem existir certos ruídos durante o processo de comunicação com o driver.

* Converter o buffer em um array char.
* Filtrar o valor X do array e retornar o valor X na função `usb_read_serial`.


***
* Arthur Douglas: Ideação, código escrito.
* Kid Mendes : Ideação, documentação e código escrito
* Tarcisio Marinho : Ideação, código escrito.
* Matheus Fernandes: Ideação, código escrito.